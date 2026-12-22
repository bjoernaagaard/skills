# t3-code evals

Behavior tests for [t3-code](../../skills/t3-code/SKILL.md). T3's tools are mocked, so no run starts a real thread.
Both arms get T3's session instructions and tool schemas, copied from T3 Code at commit `c41ae4d6`
(MIT, Copyright (c) 2026 T3 Tools Inc.). Refresh them when T3 changes, or the baseline becomes too weak.

`core` marks the ten cases where the skill can change the result. The rest check that T3 already covers a rule, or that the
skill stays out of unrelated requests.

```bash
claude plugin eval evals/t3-code --tag core --runs 2 --model claude-sonnet-5-6 --max-cost-usd 2 --no-publish --allow-tools "WebFetch(domain:t3.codes)"
```
