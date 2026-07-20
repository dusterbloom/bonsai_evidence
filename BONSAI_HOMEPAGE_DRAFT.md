# BonsaiMeetsHiggs — Homepage Draft (1-page)

Use this as-is for a landing page or CMS content block.

---

## BonsaiMeetsHiggs
### Bonsai on Apple Silicon, built for speed and correctness

#### Fast, stable, and transparent inference for Bonsai on Apple Silicon
From 1-bit quantized kernels to speculative decoding controls, BonsaiMeetsHiggs is the result of engineering work to make Bonsai efficient and reliable.

**Audience options on the page:**
- **If you are a user:** You want speed and dependable results.
- **If you are an engineer:** You want implementation details, controls, and proof.

---

### Why BonsaiMeetsHiggs?

#### For users
BonsaiMeetsHiggs is designed for practical local AI use on Apple devices:
- Higher throughput in real prompts
- Better behavior under load
- Fewer quality surprises when latency changes

#### For engineers
A full-stack optimization approach: quantization pathing, layout transforms, speculative decode policy, cache discipline, and benchmark-driven defaults are optimized together.

---

## What we improved

### 1) Native Bonsai support at 1-bit and low-bit
We implemented 1-bit Bonsai execution support with grouped affine paths, plus runtime JIT Metal kernels for packed matrix operations needed by this quantization regime.

### 2) Tight execution kernels for Bonsai-Q1
For Bonsai-Q1 targets:
- Packed decoding stays on by default for hot paths.
- Verifier and multi-token schedules are shaped for Bonsai structure.
- Exactness and fallback controls are explicit, not accidental.

### 3) Memory and layout optimization
We promote eligible MLP projections into an optimized threadgroup layout where it is safe, and keep conservative paths for unsupported/unsafe tensors.

### 4) DFlash (`dSpark`) support for Bonsai-27B
We implemented paired target/drafter handling with integrity checks and controlled verifier schedules so speculative decoding can be fast when conditions are right and safe when they are not.

### 5) Speculative decoding where it helps, not hurts
BonsaiMeetsHiggs supports both `MTP` and `DFlash` modes with operational guardrails:
- request-level controls
- conservative defaults
- quality-focused fallback behavior

### 6) Prefill and cache safety first
- Experimental compressive prefill path for selected workloads (PFlash)
- Transactional cache updates to avoid stale cache commit issues
- startup/runtime validation for safer production behavior

---

## Results

### Benchmark methodology
- Hardware: **Apple M4 Base 32GB**, memory bandwidth **120 GB/s**
- Last updated: **July 20, 2026**.
- Power: AC-connected is the publication baseline. Off-AC battery measurements are
  diagnostic only and intentionally conservative.
- Temperature: `0`
- Warmup excluded
- Full methodology: `docs/benchmarking.md`
- Keep runs apples-to-apples with mlx-lm: same prompt set, token budget, model, and generation settings.

### Freshness policy
Numbers are valid as long as the same constraints hold; if your machine deviates
from M4 Base 32GB / 120 GB/s memory bandwidth, rerun the same script and publish
fresh values under this policy.

### Selected outcomes
- Decode throughput (higgs vs `mlx_lm`, apples-to-apples): **Qwen3-1.7B-4bit** — `305 tok/s` in `higgs` vs `293 tok/s` (`mlx_lm`)
- MoE prefill (TTFT) improvement: **DeepSeek-V2-Lite-4bit** 59 tokens, from `472ms` to `227ms` (**2.1x**)
- Concurrency: **Llama-1B** at 8 concurrent requests reached `755 tok/s`
- Bonsai-27B TG-LUT sample: up to **1.435x** decode speedup with unchanged acceptance markers in an off-AC diagnostic run (`OFF--ON--OFF` profile). This is not a powered headline claim.

### Performance honesty statement
Results are real but context-sensitive:
- off-AC battery figures are conservative and are never treated as AC-promotable
  headline claims
- diagnostic runs are labeled clearly when needed
- AC reruns are required before any result is promoted to a stable headline
- all numbers are reproducible via the documented benchmark harnesses

### Ternary (2-bit / Q2) status
Q2 is working and already materially faster in verifier shapes, but it is not yet at the same integration level as Q1.

Evidence freshness check (as of July 20, 2026):
- Working areas are validated from source comments and tests; no broad quality regression reports are present.
- Power-state promotion remains missing: no AC-only rerun for full AC-promotable rollout.

- What is in place:
  - Bit-exact CPU oracle in `crates/higgs-models/src/bonsai_q2.rs`
  - Quantized matvec/matmul kernels for M=1..5 (QMV/QMM) validated on the CPU/oracle path
  - Row2 contract kernel for M=5 verifier batches with matching tests and microbench scaffolding
  - Q2 verifier default path is enabled for the target in dFlash (`BatchedTape`) where domain checks pass

- Missing/obvious blockers for completion:
  - The fast Q2 matmul path is not fully wired in the default `quantized_forward`: direct-path `affine_q2_forward` remains
    available but not active in the main dispatch.
  - Q2 still falls back to MLX `quantized_matmul` for wider inputs (`wide_qmm` phase is explicitly marked as a future step).
  - There is no dedicated Q2 loader branch equivalent to the Q1 packed model path; 2-bit arrives through the generic
    `Qwen3Next` loader path.
  - Power-stable (`AC`) benchmark set is the missing validation step before broad
    "wins" framing can be claimed for all quality/latency targets.
  - Ternary-specific evidence should be updated together with any post-processor/row-schedule changes before shipping a new headline.

---

## Build trust (what we validate)
- Endpoint and model integrity checks at boot/load
- `/health`, `/metrics`, and request-path telemetry
- parity and acceptance checks for speculative paths
- benchmark-driven defaults that bias toward stable behavior when uncertainty rises

---

## How to try it
- Start with optimized config defaults based on benchmark-driven behavior
- Choose strictness by use case (throughput vs latency)
- Enable/disable speculative modes per workload and monitor acceptance/quality

**Get started**
- `higgs` CLI and API paths for OpenAI-compatible and Anthropic-compatible usage are documented in the project docs and tuned for stable local inference.

---

## Technical appendix
- `docs/BONSAI_Q1.md`
- `docs/benchmarking.md`
- `.planning/DESIGN-pflash-higgs.md`
- `docs/DSPARK_MLX_DESIGN.md`

---

## SEO metadata
- **Title:** `BonsaiMeetsHiggs | Bonsai Performance on Apple Silicon`
- **Description:** `BonsaiMeetsHiggs documents the systems engineering behind Bonsai on Apple Silicon: 1-bit kernels, speculative decoding, cache safety, and benchmark-driven defaults.`
- **Keywords:** `BonsaiMeetsHiggs, Bonsai, Apple Silicon, MLX, dFlash, MTP, speculative decoding, AI inference`
