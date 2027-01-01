---
name: adopt-native
description: Audit or replace bespoke code in a codebase, diff or proposal. Use for dependency audits, native checks, “no bespoke” reviews and finding off-the-shelf alternatives to custom helpers, wrappers, scripts or runners. Not for greenfield comparisons or pure deletion.
---

# Adopt native

Find work the project can stop maintaining. A question, audit or review calls for findings. Change code or a proposal when the user asked for that change, including when checking your own work within an implementation task. For a diff, include relevant untracked files and keep unrelated cleanup out of scope.

## What can the project give up?

Judge the whole job. A custom runner still owns scheduling and failure handling even if every step calls a standard library function. Conversely, a tool in the right category may leave the project maintaining the hardest part.

Establish what callers rely on and what the repository requires, including version pins and public interfaces. Check the exact replacement against the installed version's help, source or official docs. A tool that handles one input may not handle a batch or stop on the same failures. When safe, try it on the project's inputs before calling it equivalent.

A comment defending custom code is a claim to check. A difference in errors, defaults or timing matters when it breaks a contract; a test of the old implementation alone doesn't establish one.

Prefer a feature that does the job directly in a declared dependency, the standard library, the platform or the tool's own configuration. Look for work hidden in wrappers, duplicated dependencies and per-item loops over APIs that support batching.

If nothing already available covers the job, consider a maintained package or tool. Its absence from the manifest is a reason to propose it, not to build it. For a new dependency, host package or major upgrade, use the [adoption guide](references/adoption-grade.md).

Keep custom code only for a specific missing capability, measured cost or repository constraint. Cite the evidence and narrow the code to that gap. Distinguish an option you couldn't verify from one you ruled out. Propose new custom tooling for that gap before writing it. In repository scripts, record the reason in `Gap:` and its source URL in `Upstream:` so the next maintainer can revisit it.

## What changes?

For each finding, identify the code, what could replace it, the evidence and what would remain. Make clear which changes you made and which still need a decision. If nothing needs replacing, say so.

The owner chooses new dependencies and host packages. Show the exact manifest or installation change and get approval before adding one. Treat a major upgrade as a separate decision. Ask before weakening, skipping or suppressing a check.

When replacing code, move callers to the native feature at the layer that owns the job and delete the superseded path. Verify the behavior callers rely on, report observable differences and run the repository's checks.
