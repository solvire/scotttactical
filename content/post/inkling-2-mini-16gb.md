---
date: 2026-12-15T10:00:00-07:00
draft: false
title: "From 5 to 42 tok/s: Deploying Inkling-2-Mini on a 16 GB Workstation Card"
url: /inkling-2-mini-16gb/
description: "Field notes on running Thinking Machines' 26B looped-MoE multimodal model on a 16 GB RTX 2000 Ada: why the native checkpoint cannot run, the GGUF path, and the tuning session that went from 5 to 42 tokens per second."
image: images/inkling-2-mini-16gb/rtx2000-ada.jpg
categories:
  - Hardware
tags: [ ai, llm, self-hosting, homelab, engineering, technology ]
comments: false
---

{{< figure src="/images/inkling-2-mini-16gb/wormhole.png" caption="Wormhole, the workstation this ran on. The box is named after the picture." >}}

Thinking Machines released Inkling-2-Mini in November: a 26-billion-parameter
multimodal model that ships quantized natively, reads images, and claims a
million-token context. Their hardware guidance says 32 GB of memory. I have a
16 GB card. I ran it anyway, and after a tuning session it holds 42 tokens per
second in steady state - fast enough to code against.

The first honest attempt managed about five.

The model was never the interesting part. The deployment was: a spec sheet
that was wrong about the hardware, a native format that cannot run on the
card it was being asked to run on, and a tuning path where the biggest wins
came from where the weights sit, not what they are.

## TL;DR

- Inkling-2-Mini runs on a 16 GB RTX 2000 Ada via llama.cpp and a GGUF quant,
  at 42 tok/s generation (UD-IQ3_XXS, fully GPU-resident, flash attention,
  32K context). The quality-leaning config holds 34 tok/s.
- The native NVFP4/MXFP8 checkpoint does not run on Ada at all - FP4 tensor
  cores are Blackwell-only - and the transformers fallback degrades it into a
  ~53 GB BF16 CPU model at 0.9 tok/s.
- Tuning took one session and roughly 8x: newer llama.cpp build, flash
  attention, and a smarter GPU/CPU split did most of it. Quant size mattered
  less than residency.
- Speculative decoding (DSpark/DFlash) is a net loss on 16 GB: the drafter
  wants VRAM the card does not have.
- All numbers below were measured on 2026-12-15 on the box pictured above.
  Every speed figure is from llama-cli with a fixed prompt and `-n 128`
  unless marked llama-bench.

## What Inkling-2-Mini is

{{< figure src="/images/inkling-2-mini-16gb/thinking-machines-logo.webp" caption="Thinking Machines Lab." >}}

Thinking Machines is Mira Murati's shop, and Inkling-2-Mini is their small
open-weights model: Apache 2.0, not gated, released November 20, 2026. The
architecture is the unusual part. It is a looped Mixture-of-Experts
transformer:

- 24 decoder layers, but the middle twelve (layers 6-17) run three passes
  per token with shared weights. That is 48 layer visits per token from 24
  layers of weights.
- 26.4B physical parameters, 3.4B active per token, 5.4B effective once the
  loop is counted.
- 128 routed experts per layer, top-8 routing.
- Attention is hybrid: 20 sliding-window layers (window 1024) and 4
  full-attention layers. Context up to 1,048,576 tokens.
- Native multimodal: a 23-layer ViT, text and image in, text out.

The storage format matters for the rest of this story. The model was
*trained* in a mixed precision - the expert weights in the first 20 layers
are NVFP4 (4-bit floating point), the last 4 layers' experts are MXFP8, and
everything else is BF16. There is no higher-precision original. I verified
this by parsing the safetensors header of the 19.5 GB shard rather than
trusting the model card, which is a habit this project rewarded twice.

The announcement: [Inkling 2 Mini on Thinking Machines'
blog](https://thinkingmachines.ai/news/inkling-2-mini/).

## The box (and why the spec sheet lied)

The task brief said this would run on "EPYC 7702P, 256 GB DDR4-3200". That
build was retired and returned months ago. The actual box is wormhole, a
Lenovo ThinkStation P340 tower:

- CPU: Intel i9-10900K, 10 cores / 20 threads, Comet Lake. No AVX-512.
- RAM: 123 GiB DDR4-2933.
- GPU: NVIDIA RTX 2000 Ada Generation, 16 GB GDDR6, compute capability 8.9.
- PCIe Gen3 x8 to the GPU. 1.8 TB NVMe.

{{< figure src="/images/inkling-2-mini-16gb/rtx2000-ada.jpg" caption="The NVIDIA RTX 2000 Ada: 70 W, dual-slot, 16 GB. Image: NVIDIA." >}}

{{< figure src="/images/inkling-2-mini-16gb/thinkstation-p340.jpg" caption="ThinkStation P340 Tower. Image: Lenovo." >}}

Verify the box before trusting the brief. That is rule zero now.

The RTX 2000 Ada is the entry rung of NVIDIA's workstation line: 16 GB with
ECC, 70 W, no external power connector. It has Ada-family tensor cores but
*not* the FP4 hardware that arrived with Blackwell. Remember that; it is the
whole reason the native checkpoint would not run.

## The first wall: the native checkpoint will not run on Ada

The plan was simple: load the official weights with transformers, measure,
then optimize. The plan survived about ten minutes.

Two problems, and they compound:

1. NVFP4 and MXFP8 need Hopper- or Blackwell-class tensor cores to run
   natively. This card is SM 8.9 (Ada). No FP4 kernels, period.
2. transformers 5.27.1 does not know what to do with `quant_method:
   "modelopt"` on a pre-quantized checkpoint. Its loader warns "Unknown
   quantization type" and skips the quantization config - which means it
   dequantizes every packed expert to BF16 in RAM.

The result of (2) is a 26.4B-parameter BF16 model: about 53 GB resident. On
CPU it runs - I watched it produce coherent text at 0.9 tok/s, which is not
a runtime, it is a screensaver. On GPU it OOMs during load-time conversion,
because 16 GB cannot hold the BF16 intermediate.

So the "official path" from the HF blog is really a path for 32 GB+
machines, exactly as the hardware guidance says. On 16 GB you need a
different format.

## The GGUF path

llama.cpp gained support for the `inkling2_loop` architecture in November
(PR [#32694](https://github.com/ggml-org/llama.cpp/pull/32694), loop-slot fix
[#32704](https://github.com/ggml-org/llama.cpp/pull/32704) the next day). The
GGUF route requantizes the experts into a format Ada does have kernels for,
and shrinks them enough to fit.

{{< figure src="/images/inkling-2-mini-16gb/unsloth-logo.png" caption="Unsloth." >}}

Unsloth publishes a ladder of "dynamic" GGUF quants for the model. The
relevant slice of it:

| Quant | Size | Note |
|---|---|---|
| UD-Q4_K_M | 16.61 GB | does not fit usable VRAM |
| UD-IQ4_XS | 15.73 GB | does not fit usable VRAM |
| UD-Q3_K_XL | 13.63 GB | best quality that fits |
| UD-IQ3_XXS | 11.66 GB | fits entirely, with room for KV |

"Usable" is doing work in that table. The card is 16 GB nominal, about 15.6
GB usable, and roughly 12.9 GB free with a desktop environment running. Q4
does not fit no matter how you slice it. It is a 3-bit model on this card,
and the honest question becomes: how bad is 3-bit?

One more artifact check before running anything: the GGUF header parses as
mainline `inkling2_loop` - 24 blocks, loop start 6 / end 18 / count 3, 744
tensors - so it loads in mainline llama.cpp with no renaming. (Older repo
notes say the root files need Unsloth's own layout; not true for this
file.) The vision projector `mmproj-F16.gguf` verifies as a CLIP-style
encoder with the `inkling2v` projector. Checking the artifact before
trusting the stash notes is the other habit that paid.

## The tuning journey

First working config, chosen the naive way: offload as many layers as fit.

```text
llama-cli -m Inkling-2-Mini-UD-Q3_K_XL.gguf -ngl 22 -c 8192
```

About five tokens per second. Coherent, but unusable. Then ten sweeps, each
one flagged and measured, in order of what actually mattered:

| # | Change | Result |
|---|---|---|
| 1 | Newer llama.cpp (b12977 vs b12627) | same config: 24 -> 34 tok/s |
| 2 | `-fa on` (flash attention) | faster decode, smaller KV; 32K context went from OOM to fitting |
| 3 | `-ngl 99` + `-ncmoe N` instead of blanket offload | keep attention on GPU, spill only expert weights to CPU |
| 4 | Smaller quant, fully resident (UD-IQ3_XXS) | 42 tok/s, no CPU spill at all |
| 5 | Speculative decoding (DSpark/DFlash) | 14-17 tok/s - a net loss |
| 6 | `-t 20` thread oversubscription | 0.5 tok/s. Just don't. |

The full table, so you can see the shape of the curve:

| Config | build | gen t/s | prompt t/s | peak VRAM |
|---|---|---|---|---|
| Q3 -ngl 22 (naive first working) | b12627 | 4.4 | 13.8 | 12.0 GB |
| Q3 -t 20 (bad) | b12627 | 0.5 | 1.1 | - |
| Q3 -ngl 99 -ncmoe 8 | b12627 | 15.1 | 33.1 | 15.0 GB |
| IQ3 -ngl 99 (fully resident) | b12627 | 20-24 | 50-58 | 15.6 GB |
| Q3 -ngl 99 -ncmoe 4 | b12977 | 34.4 | 68.9 | 15.4 GB |
| Q3 -ngl 99 -ncmoe 3 | b12977 | 35.6 | 73.4 | 15.8 GB |
| IQ3 -ngl 99 -fa on | b12977 | 42.2 | 87 | 15.0 GB |
| IQ3 -ngl 99 -fa on -c 32768 | b12977 | 41.9 | 89 | 15.8 GB |
| Q3 -ncmoe 6 -fa on -c 32768 | b12977 | 31.8 | 64 | 15.6 GB |
| Q3 -ncmoe 8 + dflash (speculative) | b12977 | 14-17 | - | 15.8 GB |

Canonical llama-bench numbers for the two configs worth running:

| Config | pp512 | tg128 |
|---|---|---|
| IQ3_XXS fully resident, -fa on | 855 t/s | 39.0 t/s |
| Q3_K_XL -ncmoe 4, -fa on | 605 t/s | 34.0 t/s |

{{< mermaid >}}
flowchart TD
    A[Native NVFP4/MXFP8 checkpoint] -->|Ada has no FP4 kernels| B[transformers fallback]
    B -->|dequantizes to 53 GB BF16| C[CPU-only, 0.9 tok/s - dead end]
    A --> D[GGUF quant path]
    D --> E[llama.cpp b12627 -ngl 22<br/>~5 tok/s: CPU attention]
    E --> F{-ngl 99 + -ncmoe N}
    F -->|attention on GPU,<br/>experts on CPU| G[15 tok/s]
    G --> H[build b12977]
    H --> I[34 tok/s]
    I --> J[-fa on]
    J --> K[fully resident IQ3_XXS<br/>42 tok/s, 32K ctx]
    J --> L[speculative decoding<br/>14-17 tok/s: rejected]
{{< /mermaid >}}

The lesson order surprised me. I expected the quant level to be the main
lever. It was the *placement*. The looped-MoE structure splits each layer
into attention (dense, latency-sensitive, tiny) and experts (sparse, bulky).
`-ncmoe` exploits that split: `-ngl 99` pins all attention and norms on the
GPU, and `-ncmoe N` keeps only the first N layers' expert weights on the
CPU. The routed experts are sparse - each token touches 8 of 128 - so CPU
expert work is cheap. CPU attention is what killed the naive config: with a
blanket offload, every looped visit to an attention layer crossed PCIe Gen3
x8, three times per token, twelve layers deep.

And once the whole model fits on the GPU, nothing crosses the bus at all. A
3-bit quant fully resident beats a 3.5-bit quant half offloaded. Residency
beats bits.

Flash attention earns its keep twice here: it is faster, and it shrinks the
KV cache. The KV math for this architecture is odd because the loop means
the four full-attention layers are visited eight times per token (layer 5
once, layers 11 and 17 three times each, layer 23 once), each visit keeping
its own cache: 32 KiB per token in BF16. Sliding-window layers are bounded
at 1024 tokens each and cost a fixed ~80 MiB. So ~1.0 GiB of KV at 32K
context - and ~33.5 GiB at the full 1M, which is why the 1M claim needs a
datacenter to be honest about. Without flash attention, b12627 OOM'd
allocating KV at just 16K context; with it, 32K fits with the IQ3 model at
15.0 GB peak.

One dead end worth recording: the model ships with a DSpark multi-token
drafter for speculative decoding. It is a neat idea - the drafter guesses
several tokens ahead and the big model verifies in one pass. On this card
it is strictly worse: the drafter's weights want VRAM that is already
spent, so every speculative config landed at 14-17 tok/s against 31.8 for
the same config without it. Speculative decoding is not free; it is a trade
of memory for latency, and 16 GB is where that trade goes negative.

## How bad is 3-bit, actually

Honest answer: I do not fully know, and neither of us should pretend
otherwise.

What I measured: perplexity on a 153 KB prose corpus, both Q3 quants,
llama.cpp b12977. Q3_K_XL: 1.3247. IQ3_XXS: 1.3271. Near-identical - but the
corpus includes the model's own documentation, so the absolute numbers are
contaminated and only the *relative* comparison means anything. On relative
terms, the two quants are the same model at different sizes.

No task benchmark was run. No MMLU, no HumanEval, no clean-corpus
perplexity, no KLD. If you need a defensible quality number, generate one
yourself on your own workload; do not quote this post for one.

{{< figure src="/images/inkling-2-mini-16gb/unsloth-size-vs-kld.png" caption="Unsloth's KLD-vs-size plot for the Inkling-2-Mini quant ladder. Image: Unsloth." >}}

What exists externally: Unsloth publishes KLD and top-1 agreement plots for
the whole quant ladder (above). On their numbers, UD-Q3_K_XL agrees with
the 8-bit reference on 96.3% of tokens and UD-IQ3_XXS on 94.7% - and this
model *shipped* quantized, so the reference is an 8-bit requant of an
already-4-bit model, not the "true" weights. There is no BF16 original to
be worse than. A community AWQ build measured wikitext-2 perplexity of 7.44
for the native checkpoint against 7.50 for an INT4 requant: +0.75%.
Everything about this model's quality conversation happens in that narrow
band.

My spot-checks during tuning - arithmetic, "why is the sky blue",
describing an image - were all coherent on every config, including the 0.5
tok/s disaster config. Coherence at 3 bits was never the problem. Speed
was.

## The vision test

The multimodal path works through `mmproj-F16.gguf`. The test image: a
generated PNG with a large blue circle and the word "HELLO" at the top.

{{< figure src="/images/inkling-2-mini-16gb/test-image.png" caption="The vision test image: a blue circle with HELLO." >}}

The model's answer: "The large object is a blue circle, and the word written
at the top is HELLO." Correct, on the first try. On the newer build, prompt
processing with the image attached ran at 128 tok/s. Vision is not a demo
checkbox here; it is usable.

## Wiring it into an IDE

llama-server speaks the OpenAI API, so the editor treats it like any other
backend:

```bash
# max speed: fully resident, 32K context
llama-server -m Inkling-2-Mini-UD-IQ3_XXS.gguf -ngl 99 -fa on -c 32768 \
  --host 127.0.0.1 --port 8080 --jinja --reasoning-format deepseek

# max quality: Q3_K_XL, experts split, 8K context
llama-server -m Inkling-2-Mini-UD-Q3_K_XL.gguf -ngl 99 -ncmoe 4 -fa on -c 8192 \
  --host 127.0.0.1 --port 8080 --jinja --reasoning-format deepseek

# vision: add --mmproj mmproj-F16.gguf (use -ncmoe 8 with Q3 to make room)
```

`--jinja` enables the model's tool-calling template; `--reasoning-format
deepseek` separates the reasoning stream from the answer. Practical context
on this card is 32K with flash attention on - the 1M figure belongs to
other people's hardware.

In VS Code with Kilo, a custom provider points at it:

```json
{
  "providers": [
    {
      "name": "wormhole-local",
      "baseURL": "http://127.0.0.1:8080/v1",
      "models": ["inkling-2-mini"]
    }
  ]
}
```

An agent loop against a 42 tok/s local model is exactly what it sounds
like: not frontier speed, but no meter running. The failure mode to watch
is agentic reliability - the model card itself warns that Mini is less
reliable at following detailed instructions than its bigger siblings, and I
saw nothing to contradict that. Keep the destructive actions sandboxed.

## What I would do differently, and what to copy

Copy:

- Verify the box and the artifact before trusting any brief. The hardware
  spec was stale and the "bf16 shard" claim was wrong; both were caught by
  reading actual headers, not documentation.
- For a looped MoE on a small GPU, tune placement before quant: attention
  dense on GPU, sparse experts wherever they fit. `-ngl 99 -ncmoe N` is the
  knob.
- Residency beats bits. A smaller quant fully on the GPU beats a larger one
  half offloaded.
- Flash attention is not optional on this architecture; it is what makes
  real context lengths fit.
- Distrust speculative decoding on VRAM-bound cards.

Would do differently:

- Start from the newest llama.cpp build. I began on b12627 because it was
  the verified-good commit in the notes; b12977 was worth 40% on the same
  config. Check the changelog first next time.
- Run a real quality benchmark before writing this up, not after. The gap
  is flagged honestly above, but it would have been better closed.

## Sources and repo

The full project log, eval, and bench drivers live in my project repo:
`docs/research/inkling-2-mini-eval.md` (the eval),
`docs/research/inkling-2-mini-project-log.md` (the end-to-end log), and
`tmp/inkling-gguf-run/` (the ten bench drivers, one per sweep). Speed
numbers: llama-cli, fixed prompt, warmup on, `-n 128`, measured 2026-12-15.

- Model: [thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini)
  and the [HF blog post](https://huggingface.co/blog/inkling2mini)
- Quants: [unsloth/Inkling-2-Mini-GGUF](https://huggingface.co/unsloth/Inkling-2-Mini-GGUF)
  and [ggml-org/Inkling-2-Mini-GGUF](https://huggingface.co/ggml-org/Inkling-2-Mini-GGUF)
- llama.cpp: [PR #32694](https://github.com/ggml-org/llama.cpp/pull/32694)
  (architecture) and
  [#32704](https://github.com/ggml-org/llama.cpp/pull/32704) (loop-slot fix)

The native NVFP4 checkpoint stays archived on the NAS. It is the quality
baseline and the reason to want a Blackwell card someday; it cannot run on
this one, and now neither of us has to find that out the slow way.
