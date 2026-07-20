# BonsaiMeetsHiggs Website Basis

## Brand and positioning
- Site: `BonsaiMeetsHiggs`
- Audience: engineers and users
- Content voice: technical-first for developers, narrative for users
- Primary message: `BonsaiMeetsHiggs` documents the complete Apple Silicon engineering work that makes Bonsai fast, stable, and practical.
- Tagline: `Bonsai.Meets.Higgs: fast results, strict correctness, and verified performance.`

## Hero section (single source of truth)
**H1:** `Bonsai on Apple Silicon, built for speed and correctness`

**Subhead:** `From 1-bit quantized kernels to speculative decoding controls, this is the runtime engineering behind faster Bonsai inference.`

### Split by audience
- Engineers: `Every optimization is systems-level: kernels, layout transforms, caching, and scheduling are designed as one system.`
- Users: `Faster responses and stable quality, with safeguards that prevent guessy behavior.`

## Website architecture
1. Home / Why BonsaiMeetsHiggs exists
2. What we changed (technical)
3. Performance and validation
4. Bonsai-Q1 architecture
5. DFlash and MTP stack
6. API and deployment notes
7. Roadmap and release notes

## Core narrative: what changed
Bonsai is strong by design, but getting it fast on Apple Silicon requires low-level control at every stage.

### 1) 1-bit Bonsai support in production
- Implemented support for `quantization.bits = 1` and grouped affine layouts.
- Added runtime JIT Metal kernels because upstream MLX does not provide required affine 1-bit kernels.
- Kept packed execution as the hot path for high-frequency decode operations.

### 2) Bonsai-Q1 execution path and exactness
- Dedicated packed execution for Qwen3-shaped checkpoints.
- Canonical verifier batching for Qwen3.5-style checkpoints with exact checks up to the tested row sizes.
- Configurable gates and explicit A/B controls for promotion thresholds and layout behavior.

### 3) MLP projection layout promotion (TG-LUT4)
- Promotes eligible symmetric projections to threadgroup-local row4 layout.
- Improves locality while preserving exactness constraints.
- Keeps non-symmetric tensors on the safe canonical path.
- Explicit environment and experiment toggles for safe rollback.

### 4) DFlash (`dSpark`) integration for Bonsai-27B
- Added conversion path and `higgs-target-artifact-v1` binding for paired integrity.
- Enforces tap semantics for paired drafter/target behavior.
- Supports conservative verifier defaults and explicit override modes.

### 5) Speculative decoding with quality guardrails
- Supports `MTP` and `DFlash` in request path.
- Uses conservative runtime defaults, with explicit disablement and policy controls.
- Prevents acceptance drift by design, including environment/entropy-aware behavior.

### 6) Prefill, cache, and runtime resilience
- PFlash path for experimental compressive prefill.
- Transactional cache update model to avoid stale cache commits.
- Strong config/runtime validation before serving.

## Evidence section for the site
### Methodology baseline
- Benchmark machine: **Apple M4 Base 32GB**
- Power: AC-connected measurements for baseline claims; off-AC battery runs are diagnostic and conservative.
- Last updated: **July 20, 2026**.
- Temperature: `0`
- Warmup excluded
- Details: `docs/benchmarking.md`

Update rule:
- If the host differs from this hardware profile, replace the full performance table before presenting new numbers.
- If power source or cooling differs, treat the result as diagnostic and do not publish as stable speedup.

### Representative results
- Decode throughput (apples-to-apples vs mlx-lm): Qwen3-1.7B-4bit (`higgs 305 tok/s` vs `mlx_lm 293 tok/s`).
- MoE prefill (TTFT): DeepSeek-V2-Lite-4bit, 59 tokens dropped from `472ms` to `227ms` (2.1x).
- Concurrency: Llama-1B at 8 concurrent requests sustained `755 tok/s`.
- Bonsai-27B TG-LUT sample: up to `1.435x` decode speedup with unchanged acceptance and byte-exactness markers in an `OFF--ON--OFF` battery diagnostic context.

The `1.435x` value is not currently considered AC-promotable; it is included as an operationally observed upper bound under constrained power.

### Ternary (2-bit / Q2) completion status
- Current state: functional, with strong verifier-shape math and tested kernels.
- Remaining completion work to move from "works well" to fully productionized:
  - 2-bit has no separate production loader/eager-dispatch branch like 1-bit `BonsaiQ1`; it shares the generic `Qwen3Next` path.
  - The default quantized forward currently only uses `bonsai_q2_qmv_simd` for AR (`M=1`) and MLX stock for wider matmuls while `bonsai_q2_wide_qmm` remains pending.
  - Row2 M=5/Verifier specialization is present and validated, but not yet part of a fully default, AC-promoted end-to-end policy.
  - AC-stable reruns are still the missing outer validation layer for headline claims.

Evidence status:
- All listed blockers are visible in source comments and dispatch behavior as of **July 20, 2026**.
- There is no new quality regression signal in the same set, but quality/perf framing is intentionally conservative until AC reruns complete.

### Trust language
- We pair performance gains with reproducible checks.
- Results are presented with hardware and condition context.
- Debug and diagnostic runs are labeled as such when not finalized for broad claims, especially for power-state and thermal effects.

## Copy templates by persona
### User-facing narrative
- `BonsaiMeetsHiggs was built so Bonsai feels faster and more dependable on Apple devices.`
- `You get throughput where it matters, with measurable safeguards that keep outputs consistent.`
- `When models get difficult, the system chooses reliability by default.`

### Developer-facing technical text
- `The stack is co-optimized across quantization kernels, speculative policies, cache topology, and validation policy.`
- `Every new speed path has acceptance checks, explicit toggles, and fallback semantics.`
- `Our default policy is benchmark-driven and safe-first.`

## Suggested page copy blocks
### Why BonsaiMeetsHiggs
`BonsaiMeetsHiggs is a purpose-built implementation for Bonsai performance on Apple Silicon, combining kernel-level and runtime-level optimization in one coherent stack.`

### How it works
`From model load to decode loop, we control memory layout, verification depth, speculative scheduling, and cache lifecycle.`

### Quality statement
`No optimization is published without a named reproduction path and explicit scope. If confidence drops, behavior defaults conservative and prevents quality regressions.`

## Technical appendix links
- `docs/BONSAI_Q1.md`
- `docs/benchmarking.md`
- `.planning/DESIGN-pflash-higgs.md`
- `docs/DSPARK_MLX_DESIGN.md`

## Page-level publishing note
- The live site is configured for an **M4 Base / 32GB / 120 GB/s** baseline context.
- Keep benchmark cells as apples-to-apples comparisons: same model, same prompt set, same decoding settings, same host.

## SEO metadata
- Title: `BonsaiMeetsHiggs | Bonsai Performance on Apple Silicon`
- Description: `BonsaiMeetsHiggs delivers transparent, benchmark-driven engineering for Bonsai on Apple Silicon: 1-bit kernels, speculative decoding, cache safety, and quality controls.`
- Keywords: `BonsaiMeetsHiggs, bonsai, mlx, apple silicon, speculative decoding, dflash, mtp, llm inference`
