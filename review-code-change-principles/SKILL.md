---
name: review-code-change-principles
description: Make the smallest correct change for a bug fix, scoped feature, or requested diff. Review proposed changes for cross-layer dependencies, duplicate decisions, narrow performance special cases, unnecessary checks, and redundant tests. Use independently or alongside a specialized reviewer.
---

# Review Code Change Principles

## Make Minimal Code Changes

For implementation and diff requests, follow these four steps through delivery. For reviews, apply them to the proposed implementation and each suggested fix. Before reviewing individual guards, check whether the entire mechanism can be removed or replaced by an existing implementation. On re-review, follow the current path even when logic has moved. During review, describe the change and its validation. Only edit code when requested.

### 1. Establish the behavior

Confirm the requested scope, target revision, concrete trigger, expected result, and existing behavior to preserve. For a proposed patch, start from the base implementation and trace the problem before accepting the proposed design. Search the pinned dependency and comparable in-repo paths by behavior before adding a local implementation.

### 2. Find the point that already knows enough

- Follow the production entry point through the actual caller to the first affected consumer. Identify the owner, lifecycle stage, and guarantees established by setup, callers, and surrounding branches. Verify context-sensitive state at the exact call site, especially inside temporary configuration or distributed contexts.
- Make the change at the narrowest existing point where the owning code knows the required conditions hold. For work that depends on a successful mutation, prefer its success branch. A configured feature can still skip or fail the mutation. Before releasing or replacing shared state, verify which consumers still need it.
- Analyze distinct paths separately. Share code only when their caller contracts and lifecycle agree. Before moving a call across a context boundary, verify the effect on its other callers and consumers.
- **Reuse upstream first.** Trace the value to its final consumer and verify the semantics that matter, including width, signedness, and scalar or per-item handling. When the pinned upstream helper meets the verified contract, use it directly and remove any superseded local copy. If upstream does not meet the contract, check existing in-repo helpers before adding a new implementation. Keep any required backend conversion at the consuming boundary.
- Preserve the caller's signature, including parameter names, order, and defaults, unless the requested change requires a new contract. Reuse values already available on the path. Keep the same established name for the same data across layers, with representation suffixes such as `_ptr` where appropriate.

### 3. Prove every addition is necessary

For each new guard, fallback, allowlist, state field, helper, or forwarded argument, name the reachable input and the first concrete failure that would occur without it. Remove additions without that evidence. Reuse conditions and interfaces the caller already guarantees. Keep necessary validation at its owning boundary and make any check narrowly match the behavior it protects. Keep unrelated cleanup and independent fixes outside the requested patch.

### 4. Validate and deliver the requested change

Trace the same concrete input through base and head. Check the changed path and any affected skip or no-op behavior. Reuse the smallest existing test that exercises the production caller. When new coverage is requested, required, or essential, isolate the failing behavior, hold unrelated inputs constant, and assert the observable result directly. Prefer a case that fails on base and passes on head. Add configurations only when they cover distinct affected behavior or a required contract.

When compiler or runtime semantics are in question, use a minimal standalone reproducer and check the relevant compiled output and runtime result. For a performance claim, time the actual affected path with matched inputs. Keep conclusions from an isolated microbenchmark scoped to what it measures.

Review the final diff against the requested scope. For a diff-only request, provide the focused unified diff and its base without applying it. State the actual validation and any remaining evidence gap. Treat a syntax check as syntax evidence.

## Preserve component ownership

Require callers to use the owning component's interface for dispatch, eligibility, and state. If an implementation change within a stable interface would force a caller to change, identify the private dependency and remove it. Allow inputs required by the interface and follow how setup, execution, and cleanup use them.

Require removal of fast paths that reconstruct another component's eligibility from private flags, processor lists, or per-request state. Reuse the owner's existing contract when it establishes eligibility. When that contract is insufficient, use the normal path. Prefer the smallest existing hook that preserves the verified behavior.

## Ban oversized conditionals

Require removal of every oversized `if`, including nested branches and long `and` or `or` chains. Check compound expressions behind helper calls, assignments, and returns too. Give each oversized conditional its own finding and code anchor. Apply this rule when the condition combines separate decisions or obscures what its individual checks protect.

Examine every predicate separately. Trace its owner, reachable input, and the failure it prevents. Remove checks already guaranteed on the path and use the owning component's interface for its decisions. Keep necessary guards at the point that establishes their conditions.

Reject attempts to split an oversized `if` into smaller `if` statements, early returns, or helpers that still implement the same bundled decision. Trace the predicates together even on the first review. Keep the finding open until the bundled decision is removed. Preserve independent guards that prevent distinct reachable failures at their owning boundaries.

### Detect disguised condition chains

Review the final decision across files and layers. Expand Boolean flags, inverted early returns, chained comparisons, and helper calls. On re-review, map each old predicate to its new location, its removal, or a verified guarantee from the owner. Check for duplicates at both ends of a forwarded flag. Keep the finding open if the same restrictions survive under new names or in a shared helper. Cite the surviving checks and the decision they still control.

### Examples — follow the decision across revisions

Compare the predicates that control the same outcome before and after the change. The counts below describe the examples. They set no threshold for reporting a finding.

1. **All-gather matmul eligibility (nine checks in a Boolean return).** A model checks the device, kernel availability, projection layout, and weight type. Follow projection registration into the shared operator's support check. Close the duplicate eligibility finding when the model delegates the decision and the shared check covers the required constraints. Verify live token counts and the loaded weight format separately at execution time.
2. **Decode output projection (eight checks in an `if`).** A wrapper checks batch metadata, rank, dtype, a fixed width, row count, alignment, and weight support before calling a fused kernel directly. After it calls the projection normally, follow the registered operator through fused dispatch and fallback. Verify that an aligned decode batch can fuse and a mixed batch still takes the correct fallback. Check whether the fixed width serves any kernel requirement before carrying it over.
3. **Decode fusion setup (seven checks spread across layers).** A model moves sequence parallelism, graph mode, and indexer parallelism into one helper, weight adapters, updates, and offloading into another, and the device check into the decoder. Trace the resulting enable flag through operator construction. Flag repeated sequence-parallel checks and require a concrete dependency for each remaining restriction. A shorter constructor alone leaves the finding open.
4. **Pipeline layout (six checks in three expressions).** Two early returns check sequence and pipeline parallelism, then tensor and data parallelism. A final chained comparison checks both context-parallel sizes. All six restrictions still select one transport path. Trace the sender and receiver to identify which restrictions protect the shard layout. A test that flips each flag only confirms the gate's behavior. It cannot establish why the transport needs each restriction.

## Ban performance special cases for individual configurations

Require removal of fast paths tailored to a single configuration value, input shape, or benchmark workload, such as a path enabled only by `num_spec == 3`. Trace the dispatch to its owner and check neighboring supported inputs. Use the existing path or a parameterized implementation that covers the supported range.

Keep guards required for correctness or kernel compatibility at the owning boundary. For performance-based algorithm selection, require matched measurements across representative supported inputs that establish the range where each algorithm wins.

## Remove redundant checks

Trace each check to the producer and any validation the caller already performs. Require a reachable input and a distinct failure that each retained guard, fallback, or branch prevents. Remove checks that repeat an established guarantee. Preserve necessary caller-owned checks and verify other entry points, fallback paths, and short-circuit order before removing a guard.

## Reuse tests and check observable behavior

Inspect existing unit tests, fixtures, and helpers before proposing a new case. Reuse coverage that already exercises the behavior or extend the closest existing case. Add a unit test only for an observable gap an existing case cannot cover.

Map tests to the failure they catch and count parameterized variants and subtests separately across the applicable suites. Consolidate cases with equivalent coverage. Preserve unrelated coverage and any specialized test budget. Prefer observable behavior or a numerical reference over private wiring or mock call counts.

## Report required corrections

For each finding, cite the reviewed code and its trigger, consequence, smallest required correction, and evidence needed to verify the fix. Distinguish source inspection, independent reproduction, and reported results. State which checks ran. When authorized to post, use a regular GitHub comment for each finding.
