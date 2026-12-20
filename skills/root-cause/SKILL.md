---
name: root-cause
description: "Diagnose why something failed or broke before anyone fixes it, even when the cause looks obvious: trace a failed command, exit code, intermittent or unexplained error or state that doesn't add up to the broken invariant and its owning layer, and grade a rerun, retry or other existing or proposed fix as structural or downstream masking. Use for \"why did this fail?\", \"what broke?\", when an agent or thread is churning, looping or stuck because of a hook or rule, or when an agent reran, ignored or patched a problem, or a fix rests on an unverified cause. Not for proving a chosen fix or adding a regression guard, a fresh diff review, metric or option breakdowns (issue-tree), or a dependency audit (adopt-native)."
---

# Root cause

Find the mechanism behind a symptom before anyone changes code, and judge any fix already on the table against it. Investigate read-only. Edit in the same turn only when the user asked to diagnose and fix together.

## Gather primary evidence

Reproduce or read the exact failing command, its exit code, stdout and stderr, logs, config, runtime state and the source lines involved. Treat agent summaries, earlier guesses and commit messages as leads to check, and quote what you observed.

## Trace the chain

1. Walk upstream: `symptom -> trigger -> broken owning invariant -> owning layer` (code, config, dependency, environment, contract, or tool ownership when bespoke code implements a solved software category).
2. List the competing hypotheses and falsify each with the cheapest read-only check first, such as a grep, a version lookup, a rerun with one variable changed, or a config diff.
3. Mark each link `Verified` (cited path, value or `rc`) or `Unverified`. When the evidence stops short of the invariant, report the gap and the next check that closes it as the result.
4. **Escalate cascading bespoke-tooling bugs:** when two or more cascading or recurring defects occur inside bespoke glue, custom hooks, or a custom runner built for a known software category (such as hook management, staged-index snapshotting, task orchestration, or retry plumbing), challenge the build-vs-adopt decision itself as the broken owning layer instead of stopping at the latest local code defect.

## Audit the fix

When a fix exists or is proposed, grade it against the chain:

- **Structural fix:** restores the owning invariant at its owning layer and deletes the superseded glue.
- **Downstream masking:** a retry, catch, fallback, default, special case, or local patch inside bespoke infrastructure for a solved category that hides the symptom while the invariant or wrong owning layer stays broken. Name the mechanism that is still broken and where it will resurface.
- **Unrelated:** changes something off the chain. Say so.

## Report

Open with one sentence: the root cause and its owning layer. Then one table:

| Symptom | Confirmed mechanism | Owning layer | Existing-fix verdict | Structural fix | Regression guard |
| --- | --- | --- | --- | --- | --- |

- **Structural fix:** the smallest change at the owning layer, plus the glue it lets you delete (when tool ownership is the owning layer, adopting the maintained off-the-shelf tool and deleting the bespoke runner).
- **Regression guard:** the smallest deterministic check at the source (type, lint, static check, boundary-table row or verifier) that fails on the broken invariant.
- Keep `Unverified` links visible in the table.

For a diagnosis-only request, end with a `Next:` line naming the structural fix for the user to approve, or the skill below that should take it. When the user asked for both, apply the fix and verify it with the regression guard.

## Related skills

Use one when its case comes up and it is installed.

- Replace bespoke code or a custom runner with native features or a maintained off-the-shelf tool → [adopt-native](../adopt-native/SKILL.md)
- The question is a metric change or a choice between options → [issue-tree](../issue-tree/SKILL.md)
