# Ascend review skills

Reusable skills for reviewing vLLM and vLLM-Ascend code and implementing focused changes. Copy or link each complete skill directory into your agent's skill root and keep its name intact.

See [AGENTS.md](AGENTS.md) for contribution and commit conventions.

## Shared review principles

Use [review-code-change-principles](review-code-change-principles/SKILL.md) for general reviews and focused code changes. Its first section, [Make Minimal Code Changes](review-code-change-principles/SKILL.md#make-minimal-code-changes), covers the production caller, the smallest correct change, and validation.

Install the shared principles alongside either specialized reviewer under the same skill root.

## Specialized review skills

| Skill | Review focus |
| --- | --- |
| [review-replay-ssm](review-replay-ssm/SKILL.md) | Review ReplaySSM operator boundaries, algorithm selection, dispatch stalls, test scope, branching, and terminology. |
| [review-speculator-adaptation](review-speculator-adaptation/SKILL.md) | Review vLLM-Ascend speculators for upstream reuse, KV ownership, distributed draft execution, graph capture, and test scope. |
