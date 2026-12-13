---
name: review-replay-ssm
description: Review ReplaySSM and RecoverSSM changes in vLLM and vLLM-Ascend, including speculative Verify, grouped Commit, chunked algorithm eligibility, cache state, warmup, and performance evidence.
---

# Review ReplaySSM changes

Review the PR head, its companion operator PR, and the upstream vLLM revision actually used. Trace the changed condition from its definition to the kernel launch. Cite the commit and lines responsible. On re-review, verify the current diff against each requested change.

Apply [review-code-change-principles](../review-code-change-principles/SKILL.md) for the shared review rules. Load it from the same skill root when the skills are installed.

**Each applicable ReplaySSM rule below is mandatory.** Passing CI, favorable throughput, or promised cleanup cannot waive a requirement.

## 1. Keep implementation decisions inside the component that owns them

Follow model forward, metadata construction, state commit, worker setup, and warmup. All callers must use common operator interfaces with consistent input, output, and state semantics. Backend selection, fallback, layout adaptation, and backend-specific setup belong in the operator package.

Block layer attributes such as `_gdn_recoverssm_ops` and `_gdn_recoverssm_bind_commit`, injected `self._commit_step` callbacks, and equivalents retrieved from the first layer or a context-indexed table. Block callers inferring the backend from `use_tilelang_recoverssm`, a provider type, or workspace presence to select QKV strides, output buffers, or warmup paths. A real algorithm workspace may be passed as data. Verify what uses its contents. Preserve upstream group scheduling in `RecoverSSMState.commit_step`.

Identify the assignments, reads, and branches that must go. For a proposed patch, trace the shared entry point to working implementations and check imports, arguments, fallback, cache lifetime, and warmup. Label a caller-only sketch accurately.

## 2. Measure Mamba speculative Verify algorithm selection

Chunked processing targets multi-token prefill (P). Recurrent processing targets token-by-token decode (D). Speculative Verify runs during decode but verifies several candidate positions together. Determine experimentally which algorithm wins at which speculative length. Block new or changed performance thresholds based only on deployment stage, a feature flag, a layout restriction, or one benchmark point.

Run both algorithms on identical supported inputs with the same hardware, precision, parallelism, and warmup. Sweep speculative lengths and distinguish the configured count from the live verification window. Check the conversion at the call site. Cover short windows and both sides of any crossover. Vary per-rank batch size and local head count where they affect the result. Report numerical agreement, warm kernel latency, throughput, time per output token, and tail latency on a representative decode workload. Report unsupported shapes separately. If there is no crossover in the tested range, report that range. A RecoverSSM-off baseline measures the whole feature. An algorithm choice requires a direct comparison.

Keep the measured selection inside the operator. Record feature enablement, correctness constraints, and performance eligibility separately. For example, a positive speculative token count enables speculation; dtype and alignment can determine whether a kernel can launch. Avoid transferring another model's thresholds.

## 3. Require a measured bottleneck and a verified benefit for added complexity

For a performance-driven change, identify the slow operation, quantify its contribution to the observed regression, and compare the proposed fix with the simplest viable alternative under the same workload. Block extra mechanisms whose benefit remains unproven after fixing the root cause. Check the costs they introduce, including memory, startup time, and synchronization.

### Example — Graph capture for a suspected dispatch stall

Block separate graphs, batch buckets, memory reservations, or lifecycle hooks justified by an unlocated dispatch stall. Trace forward, sampling, accepted lengths, and group commit. Count participating attention groups per step, commit calls per group, and kernel launches per commit. Layer count alone does not determine launch count.

Obtain matched host/device traces including a slow step. Account for host dispatch, device execution, idle gaps, synchronization, and serving-time JIT. Compare compile counts at startup and during serving. Verify that warmup sees final KV strides while registration is active and that execution reuses the warmed keys and kernel instances. Reconcile timings with the end-to-end slowdown. Fix the root cause, rerun the same workload, and remove graph machinery without independent justification.

## 4. Require a distinct failure mode for every retained test

Block private-wiring assertions and parameter cross-products with no distinct failure to catch. Apply the same standard to nightly E2E. Use representative parity cases, actual selection boundaries, and regressions established by the change.

For state changes, inspect accepted prefixes, zero acceptance, rejected tails, exact block boundaries, request remapping, and page reuse as applicable. Check address, dtype, stride, and ownership for convolution state, checkpoints, and replay. For disaggregated serving, check both transfer descriptors and which state must remain local. Select tests for affected behavior without turning this list into a mandatory matrix.

## 5. Remove redundant checks and unnecessary control flow

### Example — Kernel eligibility on the decode path

Identify each oversized `if` in Verify or Commit as a separate required correction and inspect every predicate under the shared rule. Block repeated predicates, branches with identical outcomes, and per-step revalidation of proven invariants. Inspect nested branches, long conjunctions, all-element checks, and helpers that conceal the same decisions. For each condition, identify its source, when it can change, and the specific failure it prevents. Separate fixed geometry, live tensor strides and offsets, and experimentally supported performance thresholds.

Validate stable constraints where their lifetime is guaranteed. Trace the predicate through helper calls to find any duplicated decision that survives extraction.

## 6. Use established names for established concepts

Compare the behavior with upstream code and the project's existing vocabulary. Block new aliases for the same concept and names that conflate an algorithm with its implementation. For a genuinely new term, require a concrete semantic distinction that readers can verify in the code.

### Example — Naming chunked verify

Establish algorithm identity from the computation or its upstream counterpart. For chunked Verify, require **chunked verify** consistently in predicates, functions, configuration, tests, benchmarks, logs, and documentation. Block alternative algorithm names such as `block_verify`, `mixed_verify`, or `fused_verify`. A predicate selecting the algorithm can use `_use_chunked_verify` or the established upstream name.

Cube/SIMT describes execution, and Triton/TileLang describes implementation. A fused kernel, tiled access, or an eligibility predicate alone does not establish algorithm identity. Keep precise execution terminology where it describes a choice within one algorithm.

## Report and precedents

Attribute findings to the correct operator or framework PR in a stack.

- [GLM short-window comparison](https://github.com/vllm-project/vllm-ascend/pull/24619#discussion_r4853318910) and [chunked verify terminology](https://github.com/vllm-project/vllm-ascend/pull/24619#issuecomment-7587223853)
- [Backend-neutral operator interface](https://github.com/vllm-project/vllm-ascend/pull/24686#discussion_r4857310093) and [caller encapsulation requirement](https://github.com/vllm-project/vllm-ascend/pull/25161#issuecomment-7652597199)
- [Grouped commit profiling and serving-time compilation](https://github.com/vllm-project/vllm-ascend/pull/25161#issuecomment-7624148643)
