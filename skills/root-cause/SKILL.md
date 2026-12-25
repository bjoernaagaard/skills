---
name: root-cause
description: "Diagnose why something failed, broke, hung or keeps happening before anyone fixes it, even when the cause looks obvious. Traces a failed command, exit code, stalled or slow run, intermittent error or unexplained state to the broken invariant and the layer that owns it, and grades an existing or proposed fix, such as a rerun or retry, as structural or masking. Use for \"why did this fail?\", \"what broke?\", \"why does this keep happening?\", when an agent or thread is churning, looping or stuck because of a hook or rule, when an agent broke a rule or reran, ignored or patched over a problem, or when a fix rests on an unverified cause. Not for why a business or product metric changed or choosing between options (issue-tree), or a dependency audit (adopt-native)."
---

# Root cause

Find the mechanism behind a symptom before anyone changes code, and judge any fix already on the table against it. Leave the project and live systems unchanged unless the user asked to diagnose and fix together.

## Gather primary evidence

Read the exact failing command, its exit code, stdout and stderr, logs, config, runtime state and the source lines involved. Reproduce it when repeating it is safe; when the command changes state, reproduce it in a scratch copy. Treat agent summaries, earlier guesses (your own included) and commit messages as leads to check. Quote what you observed, with secret values redacted.

## Trace the chain

1. Walk upstream: `symptom -> trigger -> broken owning invariant -> owning layer`. The layer is code, config, dependency, environment, contract, agent controls or tool ownership.
2. List the competing hypotheses and try to falsify each, cheapest check first, such as a grep, a version lookup, a config diff, or a safe rerun with one variable changed.
3. Mark each link `Verified` (cited path, value or `rc`) or `Unverified`. When the evidence stops short of the invariant, report the gap and the next check that closes it as the result.

Two chains tend to stop one link early:

- **An agent's own action.** "My process" or "my tool choice" is the trigger, not the root cause. Continue to what let the action through or hid its result: a permission, sandbox, hook, tool default, repository setting or missing signal. Editing instructions can guide an agent but cannot enforce anything, so do not grade it structural or offer it as the guard. Check in current docs or a safe trial that the control you propose really blocks the action, and name the routes, agents and hosts it leaves open. If no control can enforce it, say so.
- **Repeated defects in bespoke tooling.** After two or more related defects in custom glue, hooks or a runner for a job that maintained tools already do, the owning layer is the choice to build it. Grade another local patch there as masking, and send the replacement to the `adopt-native` skill when it is installed.

## Audit the fix

When a fix exists or is proposed, grade it against the chain:

- **Structural:** restores the invariant at its owning layer and deletes the glue it replaces.
- **Downstream masking:** a retry, catch, fallback, longer timeout, default or special case that hides the symptom while the invariant stays broken. Name what is still broken and where it will resurface. A stopgap can be worth keeping, but it is still masking.
- **Unrelated:** changes something off the chain.

## Report

Open with one sentence: the root cause and its owning layer. Then one table, with a row per independent cause:

| Symptom | Confirmed mechanism | Owning layer | Existing-fix verdict | Structural fix | Regression guard |
| --- | --- | --- | --- | --- | --- |

- **Structural fix:** the smallest change at the owning layer, plus the glue it lets you delete.
- **Regression guard:** the smallest deterministic check at the source (type, lint, static check, required check or test) that fails when the invariant breaks.
- Keep cells short and `Unverified` links visible in the table. Put longer evidence below it.

For a diagnosis-only request, end with a `Next:` line naming the structural fix for the user to approve. When the user asked for both, apply the fix and show the guard failing without it and passing with it.
