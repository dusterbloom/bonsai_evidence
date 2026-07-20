# From Bonsai-27B on MLX to Lucebox DeepSeek-V4-Flash on Strix Halo

Status snapshot: 2026-07-16.

`Luce-Org/lucebox-hub` currently resolves to the canonical
`Luce-Org/lucebox` repository; all links below use that current repository
name.

## Executive answer

Yes, a Bonsai-class decode speedup is a credible target for
DeepSeek-V4-Flash on AMD Strix Halo. The important correction is that this is
not a hypothetical port from an unrelated DS4 engine: Lucebox has already
implemented most of the transfer.

On the Lucebox `codex/ds4-q4-weight-reuse` branch, the real stack is:

- the 102.3 GB `DeepSeek-V4-Flash-ROCMFP2-STRIX.gguf` target;
- the 11.3 GB, three-layer DeepSeek DSpark drafter;
- direct ROCmFPX kernels on `gfx1151`;
- a fused q=2/3/4 target verifier;
- exact light rollback across the ratio-4 compressor boundary;
- confidence-adaptive verification width; and
- a new q=4 ROCmFP4 kernel that decodes each packed weight fragment once and
  reuses it across all four verifier columns.

Lucebox reports:

- **31.51 tok/s** in open PR
  [#534](https://github.com/Luce-Org/lucebox/pull/534), versus 30.15 tok/s
  for its matched q4 control: **+4.50%**;
- **108.13 ms per q4 verification step**, down from 112.99 ms in the same
  stable matched window;
- **26.88 tok/s AR** in the same top-k4 serving configuration, although its
  reported GSM subset is not the same aggregate used for the speculative
  number;
- an earlier controlled ROCmFPX AR kernel improvement from 24.270 to
  **25.664 tok/s**, or +5.744%; and
- **29.25 tok/s** for confidence-adaptive q=2/3/4, within 0.8% of its paired
  fixed-q4 control at 29.49 tok/s.

The PR #534 run used ROCm 7.2.2, a pinned 2.9 GHz `performance/high` state,
fixed q4, and `DFLASH_DS4_TOPK=4`. Official DeepSeek routing uses top six
experts. Lucebox describes top-k4 as a bandwidth lever with a small quality
cost that must be validated per deployment. The new kernel is byte-identical
to its top-k4 control, but the overall serving lane is not an exact
official-top6 result.

The 31.51 and 26.88 figures also use different reported request aggregates.
Their numerical quotient is about 1.17x, but the strict speculative multiplier
still needs a same-prompt AR/spec run.

The newest four-column weight-reuse commit is the direct HIP analogue of the
Higgs kernel that unlocked Bonsai. PR #534 measured a 4.50% whole speculative
gain and a 4.30% verifier-time reduction, with 76/76 traced q4 verifier inputs
and host logits byte-identical to control. More importantly, it is limited to
dense `Q4_0_ROCMFP4_FAST` matrices with no expert IDs. It therefore does not
yet accelerate the routed `MUL_MAT_ID` expert path that defines much of
DeepSeek-V4-Flash.

That makes the answer precise:

> Lucebox has already reached 31.51 tok/s in its performance-oriented top-k4
> lane. A Bonsai-like 1.5x over that lane's 26.88 tok/s AR reference is
> 40.32 tok/s. The credible path is to finish the same transfer: optimize the
> indexer, remove the remaining host-resident speculative loop, and extend
> verifier-column reuse to routed experts.

The PR #534 window generated 896 tokens in 263 verification steps, or about
3.407 outputs per round. Ignoring end-of-request truncation, that implies
roughly 2.407 of three candidates accepted per fixed-q4 round, about 80.2%.
At the same acceptance, 40.32 tok/s requires round time to fall from 108.13 ms
to about 84.5 ms: a **21.9% reduction**. That is a frontier target, but the
current source contains enough avoidable host synchronization, indexer cost,
and unshared MoE work to justify trying.

## Claim and metric discipline

“SOTA” below means the best measured Higgs path on this MacBook for the tested
Bonsai-27B artifact and settings. It is a machine-local result, not a universal
leaderboard claim.

For Lucebox:

- all DeepSeek speculative claims in this document refer to the
  open stacked DS4 branches and PRs, not Lucebox `main`;
- decode, prefill, and wall throughput must remain separate;
- the branch documents decode results but does not publish a matching DS4
  prefill/wall-time table;
- exact official-top6 and approximate top-k4 results are separate benchmark
  lanes and must never be cross-divided;
- PR #503 marks several fused decode/FFN/HC options as opt-in and not
  bit-identical, so every result must publish its exact flag set;
- results from different prompt suites or clock windows must not be divided to
  manufacture a speedup; and
- open-PR measurements remain pre-merge evidence until reproduced on their
  final integrated stack.

## What Higgs achieved on Bonsai-27B

The decisive Bonsai result was not higher acceptance. Acceptance was already
high when speculative decode was slower than AR. The target verifier became
cheap enough to turn accepted drafts into throughput.

| Stage | AR decode | dSpark decode | Decode speedup | AR wall | dSpark wall | Acceptance |
|---|---:|---:|---:|---:|---:|---:|
| Before native row4 verification | 23.31 | 22.55 | 0.967x | — | — | 90.0% |
| First native row4 M=5 integration | 19.51 | 29.01 | 1.487x | 15.72 | 21.63 | 90.0% |
| Stable primary-row4, fusion off | 20.42 | 29.31 | 1.435x | 16.56 | 21.95 | 90.0% |
| Fresh AC-gated row4 release gate | 19.55 | 28.67 | 1.466x | 15.85 | 21.29 | 90.0% |
| Later full-Q4 ABBA battery gate | 19.95 | 29.14 | 1.461x | 16.14 | 21.80 | 90.0% |
| Paired-radix diagnostic | 16.80 | 25.59 | 1.52x | — | — | 87.8% |

These rows came from different controlled or diagnostic windows. The causal
result is the transition from 0.967x to a fresh AC-gated 1.466x at the same
90.0% acceptance after the native verifier landed.

The two dominant dense-MLP verification shapes improved as follows:

| Shape | Previous aligned QMV | Native row4 TG-LUT | Kernel speedup |
|---|---:|---:|---:|
| M=5, N=17,408, K=5,120 | 946.0 us | 639.5 us | 1.479x |
| M=5, N=5,120, K=17,408 | 894.1 us | 583.5 us | 1.532x |

The whole-model result followed the kernel economics: read and decode the
packed target weights once, then apply them to all verifier rows.

## The Bonsai winning stack

### 1. Preserve the native low-bit target path

Higgs added runtime-JIT Metal kernels for Bonsai's packed affine one-bit
weights. Decode and narrow verification did not expand the checkpoint into a
larger FP16/BF16 representation.

Relevant commits include:

- `da94a148`: route the Qwen3.5 backbone through packed Q1;
- `b604754c`: affine-Q1 Metal kernels;
- `ca397190`: occupancy and residency tuning; and
- `2a1bf830`: keep narrow verification packed.

### 2. Remove only metadata proven redundant

For every affine-Q1 tensor, the loader checked whether
`bias == -scale / 2` exactly. Only tensors satisfying that identity dropped the
bias allocation and derived it in-kernel. On Bonsai, 191 of 192 dense-MLP
projections qualified; the exception stayed on the general affine path.

### 3. Make the verifier layout authoritative

Eligible tensors were promoted once into the row-interleaved physical layout
used by the hot kernel. Higgs did not retain a duplicate canonical copy. This
removed about 2.230 GiB of packed-weight duplication and aligned model
residency with the verifier.

### 4. Preserve the trained drafter contract

The Prism dSpark GGUF was converted losslessly from Q4_1 to MLX affine
Q4/group-32. The reference profile kept the full frozen Q4 proposal head
instead of substituting the target's one-bit head.

The sidecar binds:

- the exact target artifact;
- the capture layers and post-layer tap semantics;
- the trained proposal block;
- absolute position conventions; and
- the shared target embedding.

### 5. Make verification transactional

The target is the only authority for emitted tokens. Candidate execution can
advance convolution, Gated-DeltaNet, attention/KV, taps, and sampler state, but
only the accepted prefix becomes visible. Rejection restores or truncates every
mutable component to the same token boundary.

### 6. Specialize the real verifier shape

Bonsai proposes four candidates, so the hot target shape is M=5: one anchor
plus four proposals. The successful kernel:

- creates one threadgroup activation lookup table;
- keeps five independent FP32 accumulators;
- shares packed weight and scale reads across all five rows;
- preserves each row's accumulation order; and
- uses a measured 256-thread schedule.

Generic narrow-batch kernels, global lookup materialization, matrix-primitive
prototypes, and padded stock QMM all lost.

### 7. Treat settings as part of the artifact

The promotable path pinned greedy decode, no-thinking mode, the frozen Q4
proposal head, trained depth four, block verification, native row4, and the
measured workgroup size. Generic adaptive sizing was disabled for the
reference result.

### 8. Reject fusion that does not remove bytes

A fused gate/up launch was exact but slower. It saved a dispatch without
reducing gate/up weight traffic, raised accumulator pressure, and reduced
scheduling freedom. Its microbenchmark was 0.9864x and the full speculative
path dropped from 29.31 to 27.29 tok/s.

### 9. Pair target and drafter caches

Session and radix reuse now treat target state, drafter state, tap frontier,
tokens, absolute position, and branch epoch as one capability. A failed
effectful transition publishes neither half. This protects correctness and
improves repeated-request prefill and wall latency without pretending to make
the hot verifier faster.

## The actual Lucebox DeepSeek-V4-Flash stack

### Published model pair

| Role | Lucebox artifact | Reported metadata |
|---|---|---|
| Target | [`DeepSeek-V4-Flash-ROCMFP2-STRIX.gguf`](https://huggingface.co/Lucebox/DeepSeek-V4-Flash-ROCMFPX) | 284B parameters, deepseek4, 102,320,631,200 bytes |
| Drafter | [`DeepSeek-V4-Flash-DSpark-draft-Q4RMFP4-denseF16.gguf`](https://huggingface.co/Lucebox/DeepSeek-V4-Flash-DSpark-Drafter-GGUF) | 19.85B parameters, deepseek4-dflash-draft, 11,304,737,056 bytes |

The target is the Lucebox ROCmFP2 STRIX artifact, not a generic upstream DS4
checkpoint. The drafter filename identifies the mixed Q4RMFP4/dense-F16
artifact actually used by this path.

Together, the two files occupy about **113.63 GB before KV/cache state,
allocator scratch, graph buffers, and the operating system**. On a 128 GB
unified-memory machine, duplicate layouts, full-model snapshots, page
migration, and GTT/TTM configuration are first-order performance constraints.

PR [#513](https://github.com/Luce-Org/lucebox/pull/513) parsed the target as
including 660 ROCmFP4_FAST dense matrices, 86 ROCmFP2 routed-expert gate/up
matrices, and 43 ROCmFP3 routed-expert down matrices. Its batched ROCmFPX MMQ
support compiles, but runtime correctness and performance validation remain
pending.

### Target architecture implemented by Lucebox

The branch documents and implements:

- 43 layers, hidden size 4,096;
- MLA with 64 query heads and one KV head;
- 256 routed experts, top six, plus one shared expert;
- hash routing for the first three layers and learned routing thereafter;
- ratio-4 and ratio-128 learned KV compressors;
- an indexer on ratio-4 layers;
- a 128-token raw sliding window; and
- four hierarchical-controller residual streams.

### DSpark contract implemented by Lucebox

The drafter is not a toy head. It is a three-layer DeepSeek stack with MLA,
routed and shared experts, HC state, a main projection from target features,
and tied target embedding/lm-head.

The loader test requires:

- exactly three drafter layers;
- `main_proj` and `main_norm`;
- Markov and optional confidence heads;
- target capture IDs;
- no duplicate token embedding or output matrix;
- routed and shared expert tensors;
- MLA and HC tensors;
- no target-style compressor tensors in the drafter; and
- a finite full GPU forward.

The converter maps the official auxiliary heads:

| DeepSeek MTP tensor | Lucebox GGUF tensor |
|---|---|
| `mtp.2.markov_head.markov_w1.weight` | `dflash.dspark.markov.w1` |
| `mtp.2.markov_head.markov_w2.weight` | `dflash.dspark.markov.w2` |
| `mtp.2.confidence_head.proj.weight` | `dflash.dspark.confidence.weight` |
| `mtp.2.confidence_head.proj.bias` | `dflash.dspark.confidence.bias` |

The reference runtime enables:

```bash
export DFLASH_DS4_SPEC=1
export DFLASH_DS4_FUSED_VERIFY=1
export DFLASH_DS4_DRAFT=/path/to/DeepSeek-V4-Flash-DSpark-draft-Q4RMFP4-denseF16.gguf
export DFLASH_DS4_SPEC_Q=4
```

On `gfx1151`, DSpark also defaults `LUCE_MMVQ_MAX_NCOLS` to four so the q4
verifier stays on MMVQ.

### Correct-by-construction q4 verification

The fast path uses q=4 total target rows: the seed plus up to three drafted
candidates. It executes one batched target verification per speculative round.

The q=4 cap is architectural, not arbitrary. With at most four rows, the batch
crosses at most one ratio-4 compressor boundary and cannot alias rolling-state
rows. Lucebox relies on:

- raw ring rows addressed by absolute position modulo the window;
- compressed rows addressed by compressed index;
- counters derived from the committed position; and
- a small saved journal containing only ratio-4 compressor prev-half rows and
  HC state.

On rejection, it truncates counters and restores the small non-idempotent state
only when the crossed boundary contains rejected tokens. The target bonus token
is deferred as the next round's seed.

For validation, Lucebox retains:

- `DFLASH_DS4_FULL_SNAP=1` for full snapshot, restore, and replay; and
- `DFLASH_DS4_SEQ_VERIFY=1` for exact sequential target verification.

This is the DeepSeek equivalent of the Higgs transactional GDN/KV contract.

### Relevant branch lineage

| Commit | Contribution |
|---|---|
| [`b9c0069`](https://github.com/Luce-Org/lucebox/commit/b9c006970bf863d44ff186f0b23c02a828dd3bc8) | Vendor ROCmFP4/ROCmFPX types and CPU/HIP kernels |
| [`42f1e10`](https://github.com/Luce-Org/lucebox/commit/42f1e10579e5536ce253fc48e754fe50b3149797) | Byte-safe DS4 decode and fused-decode path |
| [`b6fcc26`](https://github.com/Luce-Org/lucebox/commit/b6fcc26ecaad4efd898451d46d420c0e216fbbc6) | Bridge official DeepSeek DSpark auxiliary heads |
| [`b989d3f`](https://github.com/Luce-Org/lucebox/commit/b989d3f49c9b6b5dae22aa8af7bcd0cbec076978) | Add three-layer DeepSeek DSpark runtime and fused verifier |
| [`867c9b8`](https://github.com/Luce-Org/lucebox/commit/867c9b8a9054fe47322fc2f278d8060d74f94c46) | Confidence-adaptive q=2/3/4 |
| [`e943f2a`](https://github.com/Luce-Org/lucebox/commit/e943f2a169fe6fc9e2a9dd2cb51d4ccc008ef84c) | Specialize ROCmFPX AR decode on `gfx1151` |
| [`df6f907`](https://github.com/Luce-Org/lucebox/commit/df6f9074da9f34ac3a7906ae904439f9dd1a90ce) | Keep the q4 verifier on MMVQ by default |
| [`9982ec1`](https://github.com/Luce-Org/lucebox/commit/9982ec1459be124cdc4da44d4aa325b4d811c5dc) | Reuse dense ROCmFP4 weights across four verifier columns |

The working reference is the
[`codex/ds4-q4-weight-reuse`](https://github.com/Luce-Org/lucebox/tree/codex/ds4-q4-weight-reuse)
branch.

Repository status matters:

| PR | State on 2026-07-16 | Role |
|---|---|---|
| [#353](https://github.com/Luce-Org/lucebox/pull/353) | Merged | Base DeepSeek-V4-Flash backend |
| [#502](https://github.com/Luce-Org/lucebox/pull/502) | Open | ROCmFPX types and kernels |
| [#503](https://github.com/Luce-Org/lucebox/pull/503) | Open, stacked | Correctness fixes, fused DS4 decode, AR specializations |
| [#496](https://github.com/Luce-Org/lucebox/pull/496) | Open, stacked | DeepSeek DSpark runtime |
| [#534](https://github.com/Luce-Org/lucebox/pull/534) | Open, stacked | Dense q4 packed-weight reuse and 31.51 tok/s result |
| [#504](https://github.com/Luce-Org/lucebox/pull/504) | Open, separate | HIP partial top-k/indexer optimization |
| [#531](https://github.com/Luce-Org/lucebox/pull/531) | Open, separate stack | GPU greedy argmax for AR output paths |
| [#513](https://github.com/Luce-Org/lucebox/pull/513) | Open, compile-validated | Batched ROCmFPX MMQ; runtime validation pending |

## What is actually measured

| Path | Workload and control | Result | What it proves |
|---|---|---:|---|
| ROCmFPX AR parent | Five balanced GSM8K runs, matched build | 24.270 ± 0.018 tok/s | Controlled AR baseline for `e943f2a` |
| ROCmFPX AR optimized | Same harness, five runs | 25.664 ± 0.014 tok/s | +5.744% ± 0.122% at 95% confidence; all ten runs 5/5 and 583 output tokens |
| Earlier fixed q4 DSpark | ROCm 7.2.4, high clock, GSM+Math, 10/10 | 30.23 tok/s weighted | Fused q4 is net-positive in its validation harness |
| Confidence-adaptive | Paired GSM+Math validation, 10/10 | 29.25 tok/s weighted | Within 0.8% of its 29.49 fixed-q4 control |
| Adaptive low-acceptance stress | Warm prompt comparison | 21.9 vs 21.8 tok/s | Confidence policy avoids needless width without a material warm-run loss |
| PR #534 q4 control | First seven matched top-k4 GSM+Math requests, 896 tokens, 263 steps | 30.15 tok/s; 112.99 ms verify | Stable parent side of the packed-weight A/B |
| PR #534 dense q4 reuse | Same requests, clocks, and serving flags | 31.51 tok/s; 108.13 ms verify | +4.50% decode, -4.30% verify; 76/76 traces byte-identical |
| PR #534 AR check | Same top-k4 stack, separate 5/5 GSM aggregate | 26.88 tok/s | AR unchanged by the q4-only kernel; not a same-prompt spec multiplier |
| PR #504 HIP partial top-k | Older DS4+DSpark stack, 200-token decode | 17.0 → 19.0 tok/s; verify 95.8 → 83.8 ms | +12% on that stack, acceptance unchanged at 0.31 |
| PR #513 batched ROCmFPX MMQ | Release build and tensor-coverage inspection | No runtime result | Compile coverage only; not a speed claim |

The PR #534 totals imply about 3.407 generated outputs per verification step.
That is consistent with already-high acceptance, but position-wise acceptance,
prefill throughput, and request wall throughput are still missing from the
published result.

The PR reports candidate request throughput ranging from 28.7 to 35.0 tok/s.
It excludes control requests 9-10 from the matched comparison because the host
encountered a system-wide latency stall. The seven-request result is therefore
a valid matched window, not a substitute for a longer distribution.

PR #504 is important but cannot simply be added to PR #534. It used an older
stack and baseline. Applying its verifier-time ratio to 108.13 ms would
hypothetically yield about 94.6 ms and 36.0 tok/s at unchanged PR #534
acceptance, but that is a planning estimate, not a benchmark result.

## Direct transfer map

| Higgs Bonsai strategy | Lucebox DeepSeek status | Remaining work |
|---|---|---|
| Direct packed Q1 target kernels | Direct ROCmFPX exists; target uses FP4FAST dense, FP2 expert gate/up, and FP3 expert down matrices | Profile exact tensor-type share in AR and q4 verification |
| Native M=5 packed verifier | Fused q=2/3/4 verifier exists | q4 is seed + three candidates, not the full DSpark block |
| Decode one packed fragment once for all rows | Dense q4 ROCmFP4 reuse measured +4.50% in PR #534 | Reproduce on integrated stack; extend reuse to `MUL_MAT_ID` routed experts |
| Authoritative verifier layout | Offline ROCmFP2 STRIX GGUF avoids a second full target copy | Verify no runtime repack or duplicate hot tensor residency |
| Exact metadata removal | No direct equivalent yet | Audit only if scale/zero metadata is materially resident or bandwidth-bound |
| Frozen, target-bound drafter | Official three-layer DSpark contract and tied target head are implemented | Add explicit target/drafter artifact hashes to deployment metadata |
| Transactional recurrent/KV verification | q4 light rollback and full-snapshot oracle exist | Move the rollback journal off the host; generalize across multiple boundaries |
| Persistent target verifier graph | Fused verifier caches whole-model graph shapes | Keep q/flush variants warm and measure graph misses |
| Optimize the actual non-matmul verifier work | PR #504 makes HIP indexer top-k materially faster on an older stack | Rebase it onto the q4 reuse stack and run a controlled A/B |
| Device-side draft head | Markov argmax and confidence execute in one GPU graph | Cache/fuse the head graph and stop bouncing hidden states through host memory |
| Device-side target selection | PR #531 covers greedy AR output paths, not DSpark verification | Emit q argmax IDs and prefix acceptance inside the verifier graph |
| Device-resident tap frontier | Not complete | Keep captured layer features in a GPU circular buffer |
| Paired target/drafter cache | Not implemented as one DSpark capability | Port after the hot loop is device-resident and stable |
| Measurement-first fusion | Lucebox has both fused and opt-in paths | Continue parent/child and flag-by-flag A/B gates |

## The direct kernel match already landed

The Bonsai kernel and Lucebox commit `9982ec1` share the same economic idea.

### Bonsai M=5

- load and decode one packed Q1 fragment;
- reuse it for five activation rows;
- retain five independent accumulators; and
- preserve row-local numerical order.

### Lucebox q=4

- load and decode one packed ROCmFP4 fragment;
- reuse the decoded values and scale for four activation columns;
- retain four independent DP4A/FP accumulators; and
- preserve the original per-column accumulation order.

The Lucebox fast path is guarded by:

```text
architecture == gfx1151
weight type  == Q4_0_ROCMFP4_FAST
ncols_dst    == 4
has_ids      == false
```

That final guard matters. Multi-token routed-expert operations take the
dedicated MoE path before this dense specialization. The new kernel can improve
dense projections, shared matrices, and any eligible q4 head work, but it does
not yet reuse packed routed-expert weights across verifier columns.

In PR #534's pinned top-k4 window, this exact specialization moved speculative
decode from 30.15 to 31.51 tok/s and verification from 112.99 to 108.13 ms.
The 76 traced q4 inputs and full host logits were byte-identical to control,
and the new kernels reported no register spills, private segment, or dynamic
stack.

This proves the Bonsai principle transfers to HIP. It also shows the dense-only
version is not enough, by itself, to reproduce the entire Bonsai leap.

## Another measured verifier bottleneck: indexer top-k

PR [#504](https://github.com/Luce-Org/lucebox/pull/504) optimized the HIP
`TOP_K`/`ARGSORT` path used by the DeepSeek indexer. The q-wide verifier runs an
indexer `top_k=512` across all 43 layers, so this non-matmul cost compounds.

On its older stack:

```text
decode:       17.0 -> 19.0 tok/s
verify step:  95.8 -> 83.8 ms
acceptance:   unchanged at 0.31
```

The result cannot be added numerically to PR #534 because the stacks and
baselines differ. It is nevertheless the strongest already-measured candidate
for the next integrated gain and should be rebased onto the q4 reuse branch.

## Where the current Lucebox loop still spends avoidable time

### 1. Full target logits cross to the CPU

The fused verifier produces `[vocab, q]` logits, copies all of them to a host
vector, and scans them on the CPU for argmax. It also copies the final logits
row separately through the generic target output.

With vocab 129,280 and q=4, this is approximately:

```text
all q logits     = 129,280 * 4 * 4 bytes = 1.97 MiB
last logits row  = 129,280 * 4 bytes     = 0.49 MiB
total            ≈ 2.47 MiB per speculative round
```

The byte count is less important than the blocking synchronization. The
correct fix is to add q in-graph argmax outputs and copy four `int32` token IDs.
The full logits path should remain only as a validation oracle.

PR #531 implements this idea for greedy AR output paths, but the DeepSeek
DSpark verifier still installs the all-logits hook and performs the full q-wide
readback.

### 2. The target-feature frontier lives on the host

Each captured target feature is `3 * 4096` floats, or 48 KiB per token. At
q=4, verification copies up to 192 KiB of features to the CPU.

The drafter context is a host vector of up to 128 such columns:

```text
3 * 4096 * 128 * 4 bytes = 6 MiB
```

Once full, the loop shifts almost the entire 6 MiB vector with `memmove` for
every committed feature, then uploads the full context to the drafter graph.
A fully accepted q4 round can therefore perform nearly 24 MiB of host-side
shifting before the 6 MiB upload. This is exactly the kind of tap-frontier
traffic Higgs eliminated by making target and drafter state one
device-resident pipeline.

The correct construction is a GPU circular feature buffer indexed by absolute
position. Verification writes accepted feature rows into candidate slots; the
transaction publishes only the accepted range.

### 3. Drafter hidden state bounces through host memory

The cached three-layer drafter graph copies its five 4096-wide outputs to a host
vector. The Markov graph then uploads the candidate rows back to the GPU. The
Markov graph performs token argmax and confidence on-device, but the
drafter-to-head boundary is still host-resident.

Keep the drafter output tensor on-device and feed it directly into a cached or
fused Markov graph. Only proposed token IDs and confidence scalars need to
become host-visible until the whole controller moves on-device.

### 4. Light rollback is small in bytes but host-synchronous

Before every verify, Lucebox saves the ratio-4 compressor prev-half tensors and
HC state with multiple backend-to-host reads. Under the default 43-layer
schedule there are 21 ratio-4 layers. Each contributes four saved tensors, plus
one HC-state read: about **85 blocking reads and 904 KiB per speculative
round**. This is much smaller than a full KV snapshot and is semantically
elegant, but synchronization count matters more than bytes here.

For adaptive q=2/q=3 rounds, the save can be skipped when the proposed range
does not touch a ratio-4 boundary. Fixed q4 always spans one such boundary, so
its important fix is a device-resident shadow rather than a host-side special
case.

The journal should remain backend-resident:

- copy the non-idempotent state into preallocated GPU shadow tensors;
- restore conditionally in the same stream or transaction graph; and
- expose only a compact commit decision to the host.

### 5. The fused Markov topology is rebuilt each round

The Markov implementation already reduces candidate selection to one graph
compute and one synchronization, which is good. Its graph metadata is still
constructed and freed for every speculative round. Cache graphs by q and
confidence mode, or fuse them with the drafter tail.

### 6. Routed expert weights are not shared by the new kernel

DeepSeek verification uses `MUL_MAT_ID` for learned routed experts: ROCmFP2
gate/up and ROCmFP3 down in the published target. The current four-column reuse
specialization explicitly requires `has_ids == false`.

The next compute kernel should:

1. record the expert selected for every verifier row;
2. group equal expert IDs across q;
3. decode each packed expert fragment once per distinct selected expert;
4. apply it to every row in that expert's group; and
5. preserve independent row accumulation and output order.

The benefit depends on real route overlap. Lucebox should publish, by layer:

```text
unique experts among q rows
rows per selected expert
packed bytes read per committed token
MUL_MAT_ID time per speculative round
```

The first three hash-routed layers are also worth treating separately because
their IDs are known directly from token IDs.

PR #513's generic batched ROCmFPX MMQ is relevant groundwork, but it is only
compile-validated. Its exact-sequence and runtime performance checks on
`gfx1151` remain pending, so it must not be counted as an existing gain.

### 7. The fast transaction leaves drafter capacity unused

The drafter block size is five, while the fast verifier caps q at four total
rows. The current hot path therefore uses a seed plus at most three candidates.
The full-snapshot path can exercise a wider block, but pays restore and replay.

Using q=5 or q=6 without full replay requires a correct multi-boundary
transaction for ratio-4 compressor and HC state. This is a likely prerequisite
for a second leap after q4 is optimized.

## Correct-by-construction next design

The target transition should remain defined once:

```text
step(token, target_state)
  -> target_argmax, captured_features, next_target_state
```

The speculative transaction owns:

- raw and compressed KV/index positions;
- ratio-4 compressor prev/current halves;
- HC state;
- absolute position and counters;
- target capture rows;
- drafter feature-ring frontier;
- proposed and target token IDs; and
- the accepted-prefix decision.

For q4, the current positional idempotence proof is sound and should be
preserved. The implementation improvement is to keep the journal and feature
frontier on-device.

For q>4, model every compressor boundary crossed by the candidate block as a
journal entry. A commit of prefix length `k` chooses the boundary state
corresponding to the last accepted position. No target-only or drafter-only
frontier may be published.

Tests should force:

- mismatch at every candidate position;
- full acceptance;
- rejection immediately before and after a ratio-4 boundary;
- two boundaries in one wider verify;
- consecutive partial commits;
- EOS as candidate and as target bonus;
- resumption from an exact retained prefix; and
- byte-identical greedy output versus sequential verification.

## Ranked execution plan

### Phase 0: establish a real multiplier

Run two explicitly separate lanes:

```text
Lane A: official top-6 routing, operations validated against the exact oracle
Lane B: top-k4 routing, quality-screened performance configuration
```

Within each lane, run the same binary and model artifact with speculation off
and on:

- fixed high-clock policy and one pinned ROCm build; record whether reproducing
  PR #534's 7.2.2 lane or moving the whole comparison to 7.2.4;
- identical greedy/no-thinking prompts;
- identical prefill and generation lengths;
- fixed q4, with confidence adaptation disabled for the reference gate;
- prefix cache disabled;
- A/B/B/A or alternating samples;
- exact output and token-count checks; and
- decode, prefill, wall, acceptance, phase timings, memory residency, and page
  faults reported separately.

This is the missing evidence needed to say whether current Lucebox DSpark is
1.17x, 1.3x, or something else over its actual AR path. Never compare a top-k4
speculative result with a top-6 AR result.

### Phase 1: reproduce and broaden PR #534

Compare:

```text
parent: 726cc05
child:  9982ec1
```

Use the same fixed-q4 suite and record:

- whole decode throughput;
- verifier milliseconds per round;
- eligible dense ROCmFP4 kernel time;
- dense versus `MUL_MAT_ID` share;
- accepted tokens per round; and
- exact output parity.

Keep the verifier on MMVQ and ensure the tokenwise MMVQ override is not enabled,
because that earlier dispatch bypasses the new four-column specialization.

Reproduce the reported 30.15 -> 31.51 tok/s result, then extend it to the full
prompt suite, the official top-6 lane, and longer generations. Promotion
requires a stable whole-model win, not only the existing matched window.

### Phase 2: integrate the HIP indexer top-k work

Rebase PR #504 onto the q4 reuse stack. Repeat its kernel checks and run the
same lane-separated full-model harness. Do not assume its older-stack 12%
result stacks linearly.

### Phase 3: remove verifier logits readback

Add q-wide argmax to the fused verifier graph, retain full-logit comparison
behind a validation flag, and read back only q token IDs.

This is the cleanest low-risk systems win because it does not alter target
numerics or proposal quality.

### Phase 4: move rollback shadows onto the GPU

Preserve the existing light-rollback proof while replacing about 85 blocking
host reads per fixed-q4 round with backend-resident copies and conditional
restore. For adaptive q=2/q=3, skip the journal entirely when no ratio-4
boundary is touched.

### Phase 5: make the DSpark frontier device-resident

Replace:

```text
verify capture -> CPU feature vector -> memmove -> GPU drafter
GPU drafter hidden -> CPU vector -> GPU Markov head
```

with:

```text
verify capture -> GPU circular frontier -> drafter -> Markov head
```

The accepted-prefix commit advances one frontier pointer. Rejection leaves
future candidate rows unreachable.

### Phase 6: add routed-expert verifier-column reuse

Instrument expert overlap first. Then specialize `MUL_MAT_ID` for q=4 groups,
starting with common two-, three-, and four-row same-expert cases. Keep the
current generic MoE kernel as the guarded fallback.

This is the closest DeepSeek analogue to the full Bonsai dense-MLP win.

### Phase 7: generalize the transaction beyond q4

Implement a multi-boundary journal, validate q5/q6 against sequential
verification, then sweep:

```text
q: 2, 3, 4, 5, 6
policy: fixed, confidence-adaptive
```

Only after the chain path is correct and net-positive should Lucebox add a
tree policy.

### Phase 8: pair session and radix DSpark caches

Reuse one sealed state containing:

- target KV/compressor/index/HC state;
- drafter feature frontier;
- exact tokens and absolute boundary;
- target and drafter artifact identities; and
- branch epoch.

This phase targets repeated-session prefill, TTFT, and wall time. It must not
be credited as a decode-kernel speedup.

## Performance gates

### Correctness

- Greedy/no-thinking output matches sequential verification.
- Full-logit validation matches in-graph argmax.
- q4 light rollback matches full snapshot/replay.
- Every rejection position and ratio-4 boundary is tested.
- Target and drafter artifacts are explicitly bound.
- No failed transaction publishes one side of the pair.

### Measurement

- Stable clocks, temperature, package power, and memory pressure.
- Same prompts and output lengths for parent/child comparisons.
- A/B/B/A or randomized paired order.
- Median and distribution, not a best run.
- Separate prefill, decode, and wall throughput.
- Mean accepted candidates and distribution by position.
- Draft, head, save, verify, apply, and feature milliseconds.
- Dense and routed-expert kernel shares.
- Host/device bytes and synchronization count per round.

### Milestones

For the performance-oriented top-k4 lane only, using PR #534's 26.88 tok/s AR
reference and 31.51 tok/s speculative result:

| Milestone | Decode target | Reduction in time/token from 31.51 |
|---|---:|---:|
| Confirm the next integrated stack wins | >31.51 tok/s | Any stable reduction |
| 1.3x over top-k4 AR | 34.94 tok/s | 9.8% |
| Round-number frontier | 40.00 tok/s | 21.2% |
| Bonsai-class 1.5x | 40.32 tok/s | 21.9% |
| 2x over top-k4 AR | 53.76 tok/s | 41.4% |

These are engineering gates, not forecasts. The official-top6 lane needs its
own measured AR baseline and target table.

## What would falsify the 40 tok/s path

The plan should be revised if controlled profiling shows:

1. the new dense q4 reuse kernel affects too little verifier time;
2. routed expert IDs have too little overlap across verifier rows;
3. host transfers and synchronizations are already negligible in phase timing;
4. the three-layer 20B drafter dominates the speculative round after target
   optimization;
5. wider q does not increase accepted tokens enough to pay for verification;
6. device-resident rollback increases graph or copy overhead; or
7. memory pressure or page migration appears during warmed decode.

Even in that outcome, the AR ROCmFPX specialization and device-side target
argmax remain independently valuable.

## Conclusion

The Bonsai result taught one central lesson:

> High acceptance becomes throughput only when verification reuses the target
> weights across the real narrow batch and the speculative state transition is
> cheap enough to commit.

Lucebox has already reproduced the architectural half of that lesson on
DeepSeek-V4-Flash:

- native low-bit ROCmFPX;
- the real three-layer DSpark drafter;
- fused q4 target verification;
- exact light rollback;
- confidence-aware width; and
- dense four-column packed-weight reuse.

The remaining gap is concrete rather than mysterious. The current q4 kernel
does not cover routed experts, and the speculative controller still moves
logits, target features, drafter hidden state, and rollback data through host
memory.

Therefore:

- **31.51 tok/s is demonstrated in the open, performance-oriented top-k4
  lane, with a 4.50% exact kernel win over its control.**
- **40-40.32 tok/s is a credible research target if the indexer,
  host-residency, and MoE-reuse hypotheses survive integrated phase timing.**
- **The exact official-top6 result remains to be measured separately.**
- **A true 2x result likely requires q>4 or tree verification in addition to
  those systems wins.**

The highest-value immediate work is to reproduce PR #534 on the final stacked
branch, integrate PR #504's indexer optimization, and run same-prompt AR versus
DSpark gates in both top6 and top-k4 lanes.

## References

Local Higgs implementation and measurements:

- [`BONSAI_Q1.md`](BONSAI_Q1.md)
- [`DSPARK_MLX_DESIGN.md`](DSPARK_MLX_DESIGN.md)
- [`metal_kernel.rs`](../crates/higgs-models/src/metal_kernel.rs)
- [`qwen3_next.rs`](../crates/higgs-models/src/qwen3_next.rs)
- [`paired.rs`](../crates/higgs-engine/src/cache/paired.rs)

Lucebox DeepSeek implementation:

- [DeepSeek-V4-Flash branch documentation](https://github.com/Luce-Org/lucebox/blob/codex/ds4-q4-weight-reuse/server/docs/DS4.md)
- [Lucebox q4 packed-weight-reuse branch](https://github.com/Luce-Org/lucebox/tree/codex/ds4-q4-weight-reuse)
- [PR #534: dense q4 packed-weight reuse](https://github.com/Luce-Org/lucebox/pull/534)
- [PR #504: HIP partial top-k/indexer optimization](https://github.com/Luce-Org/lucebox/pull/504)
- [PR #531: GPU greedy argmax](https://github.com/Luce-Org/lucebox/pull/531)
- [PR #513: batched ROCmFPX MMQ](https://github.com/Luce-Org/lucebox/pull/513)
- [DeepSeek DSpark speculative loop](https://github.com/Luce-Org/lucebox/blob/codex/ds4-q4-weight-reuse/server/src/deepseek4/deepseek4_dspark_spec.cpp)
- [DeepSeek fused q4 verifier](https://github.com/Luce-Org/lucebox/blob/codex/ds4-q4-weight-reuse/server/src/deepseek4/deepseek4_fused_verify.inc)
- [ROCmFP4 MMVQ implementation](https://github.com/Luce-Org/lucebox/blob/codex/ds4-q4-weight-reuse/server/deps/llama.cpp/ggml/src/ggml-cuda/mmvq.cu)
- [DeepSeek DSpark loader/forward test](https://github.com/Luce-Org/lucebox/blob/codex/ds4-q4-weight-reuse/server/test/test_ds4_dspark_load.cpp)
- [Lucebox ROCmFPX target](https://huggingface.co/Lucebox/DeepSeek-V4-Flash-ROCMFPX)
- [Lucebox DSpark drafter](https://huggingface.co/Lucebox/DeepSeek-V4-Flash-DSpark-Drafter-GGUF)
- [AMD Strix Halo ROCm system optimization](https://rocm.docs.amd.com/en/docs-7.2.0/how-to/system-optimization/strixhalo.html)
