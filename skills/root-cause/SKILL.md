---
name: root-cause
description: Diagnose unexpected command failures, exit codes, hangs, slow or intermittent runs, agent loops, hook stalls and unexplained state. Use when an agent broke a rule or a proposed fix, retry or rerun may have hidden the problem. For business metrics or choices use issue-tree; for dependency audits use adopt-native.
---

# Root cause

Find what went wrong, which layer was responsible for preventing it and what would prevent it next time. When the user asks only for an explanation or assessment, leave the project and live systems unchanged. When the task includes a fix, diagnose first and carry the repair through verification.

## What does the evidence establish?

Trace the symptom back to the event that triggered it and the condition that should have held. Use the original command, output, exit status, logs, configuration, runtime state or source as evidence. Earlier explanations, including your own, are leads. Prefer evidence that distinguishes plausible causes.

Check what the command actually did before repeating it. A pipeline can exit successfully even when an earlier stage failed and the last stage received no input. Compare each stage's status and output with the work expected. Reproduce only where the effects are safe: a scratch copy can still reach live services.

Explain the mechanism and cite the observations that support it, redacting secrets. If the evidence runs out, say what remains uncertain and which observation would settle it. A successful rerun alone doesn't explain the failure.

## Where responsibility can be easy to miss

**Agent mistakes.** The agent's action explains the trigger. What allowed it or hid the result? Compare the user's original instruction with the tool call and its outcome. A clearer prompt can guide judgment, but only an enforceable control can guarantee a boundary. Verify a proposed control against current documentation or a safe trial, and say which routes, agents or hosts it leaves open. If no such control exists, say so.

**Recurring failures in custom tooling.** Repeated defects warrant checking whether the project should own that job. Would a maintained tool have prevented this failure under the same conditions? Use `adopt-native` when available to assess the alternative. The answer depends on the mechanism, not the number of defects.

## Does the fix hold?

A structural fix restores the required condition where it belongs. A workaround hides the symptom while leaving that condition broken. Explain what could still fail, even if the workaround is worth keeping. A change outside the causal chain is unrelated.

For diagnosis alone, recommend the smallest repair the evidence supports and a way to verify it. When fixing, remove any glue the repair supersedes and show the regression check failing before and passing after when safe and reproducible. Otherwise report what you could verify and what remains unproven.
