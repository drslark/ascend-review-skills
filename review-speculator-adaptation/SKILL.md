---
name: review-speculator-adaptation
description: Review vLLM-Ascend speculative decoding adapters and PR revisions against their paired upstream vLLM speculator. Use for draft proposal, target KV reuse, DP coordination, vocabulary parallelism, ACLGraph capture, and the associated UT and kernel E2E scope.
---

# Review a vLLM-Ascend speculator

Pin the reviewed HEAD and the vLLM revision selected by its dependency or CI configuration. Trace both normal sampling and dummy execution from the runner through `propose()` to the draft model, attention and sampling. Compare the matching upstream algorithm and existing Ascend adapters. On re-review, check the new code against earlier findings, including logic moved to other files.

Apply [review-code-change-principles](../review-code-change-principles/SKILL.md) for the shared review rules. Load it from the same skill root when the skills are installed.

## Keep overrides narrow

- Reject a second implementation of an existing proposal flow, input preparation, capture sequence or sampling loop. Check the actual method resolution order and calls to `super()`. A subclass can still bypass its immediate parent or reconstruct every argument before forwarding. Identify the precise incompatible upstream operation and the smallest hook that can handle it.
- Preserve constructor checks and configuration updates. If a platform dtype or ModelSlim policy conflicts with upstream validation, trace which other checks a bypass drops. Verify that draft configuration changes survive validation, the target stays isolated, and temporary overrides are restored on failure. Check shared nested state when the adapter uses shallow copies.
- Verify compatibility against each supported vLLM revision. Prefer direct calls for shared APIs and the repository's `vllm_version_is` for proven version splits. Flag broad import catches or attribute probes that mask broken dependencies. Identify private planner APIs explicitly.

## Preserve encapsulation across layers

A speculator can pass logical query positions and consume attention metadata. If it must decode C8 rows, calculate physical page offsets, or inspect private buffers to choose a kernel, the storage or operator abstraction has leaked. A target-reuse adapter that calls back into the speculator to build those page tables leaves the same dependency in place.

Use these ownership examples when tracing a draft request:

| Owner | Responsibility |
| --- | --- |
| Speculator | Schedule the draft, prepare logical query inputs, invoke reuse and sampling interfaces, and return valid draft tokens. |
| Target reuse adapter | Bind target layers, validate storage, and maintain Top-K snapshots and index updates. Check for callbacks that route the whole implementation back into the speculator. |
| Attention backend and metadata builder | Own BF16/C8 layout, page tables, index buffers, packing, and temporary causal draft KV. Verify target history stays intact during replay. |
| KV cache builder and allocator | Account for per-block mirror bytes in the physical block cost. Account for fixed scratch once through the appropriate allocation or profiling path. Check explicit budgets and block overrides. |
| Model and operator modules | Keep weight mapping, model math, device kernels and launch details behind their owning interfaces. Group model-specific operators with their consumers. |

Flag model-specific worker hooks that duplicate an available planner extension. Ask for the concrete layout or cost the existing interface cannot represent before recommending a new hook.

Identify every oversized `if` in speculator or runner eligibility as a separate required correction and inspect each predicate. Require removal of a target verification shortcut that reconstructs sampler eligibility from the processor list or private sampling state. Check the sampler or verifier contract on the runner’s existing path.

## Trace distributed execution before alleging a hang

1. Identify the actual process groups used by embedding, LM head and experts. A dense TP1 draft may share target vocabulary modules spanning DP ranks. Check both embedding-only and LM-head-only configurations when supported.
2. Follow the producer of `dp_sync_state`. Verify whether ranks exchanged metadata or a skip-coordination path replicated local values. A non-null state alone does not prove agreement. Distinguish skipping metadata exchange, a group-wide `skip_drafts` decision, and local early returns on zero requests or zero speculative tokens.
3. Trace one uneven batch, for example real request counts `[8, 4, 2, 0]`. If the group agrees to skip, all members may return. Otherwise verify matching collective order and compatible shapes, including idle ranks. For a shared eight-row execution batch, only four target rows may be read on the second rank. Check dummy inputs, padding masks and output slicing. Derive draft token counts from draft query width.
4. Inspect the shared runner and vocabulary sampling mixins before requesting another synchronization or padding implementation. Verify which call sites Ascend actually owns. Keep shared participation policy reusable and model-specific input semantics local. Treat extraction as a suggestion when the current behavior is correct.

## Check graph and stream changes

Default to upstream graph pools and stream selection. For a private pool, identify the live target tensor, replay order and conflicting write. For a stream override, locate the path where the current stream diverges from the capture stream. Check graph buckets, eager fallback and restoration after exceptions. Ask for a reproducer when the proposed hazard remains unverified.

## Enforce the test budget for this review

Keep exactly one representative UT per critical feature and exactly one E2E case per newly introduced kernel across PR and nightly suites combined. Map each case to the feature or kernel it exercises, including renamed or relocated tests.

## Report findings

Cite the upstream guarantee or missing extension point. Separate demonstrated correctness failures from maintainability suggestions and unverified risks. Report test counts by feature and kernel when reviewing test scope.
