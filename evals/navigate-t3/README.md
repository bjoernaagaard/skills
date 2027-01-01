# navigate-t3 evals

Behavior tests for [navigate-t3](../../skills/navigate-t3/SKILL.md). T3's tools are mocked, so no run starts a real thread.
Both arms get T3's session instructions and tool schemas, copied from T3 Code at commit `c41ae4d6`
(MIT, Copyright (c) 2026 T3 Tools Inc.). Refresh them when T3 changes, or the baseline becomes too weak.

`core` marks the ten cases where the skill can change the result. The rest check that T3 already covers a rule, or that the
skill stays out of unrelated requests.

The independent-review case gives a Claude author a patch in the user's thread. The grader checks that the same delegation selects a different model family and points to the thread containing the request and patch. In this mock catalog, Codex and Antigravity each offer one family, so their defaults qualify. FX offers several families and needs an explicit model. Inspect the brief itself for leading conclusions; a pattern match can't establish neutrality.

The following command spends model quota:

```bash
claude plugin eval evals/navigate-t3 --tag core --runs 2 --model claude-sonnet-5-6 --max-cost-usd 2 --no-publish --allow-tools "WebFetch(domain:t3.codes)"
```
