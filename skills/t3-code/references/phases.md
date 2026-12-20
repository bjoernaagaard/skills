# Multi-phase execution modes

Read this reference when planning or stepping through multi-phase work on T3 Code. Skip it for single-file or tightly coupled tasks that belong in one session.

## Match each phase to its coupling boundary

Pick the lowest-coordination T3 Code mode that fits each phase's file ownership and state needs:

| Coupling and need | T3 Code mode | When it fits | Never use for |
| --- | --- | --- | --- |
| Coupled edits, shared contracts, coherence | **Single session** (this thread) | Overlapping file edits, schema or API contract changes, performance passes, single-script refactors | Independent wide sweeps that bloat one context window |
| Bounded slices, exploration, reviews | **Subagent** (native child or `delegate_task`) | Read-only research, isolated single-turn fixes with clean interfaces, fresh-context cross-family review, cross-machine verification (`target.environmentId`) | Overlapping write files, single-script tasks that need no delegate, or work needing a Thread Group |
| Independent write streams across packages or repos | **Grouped worktree threads** (`t3_thread_launch` + `t3_thread_group`) | Parallel write slices with separate file ownership or repos (`workspaceStrategy: { type: "worktree" }`, `notifyOnCompletion: true` for coordinated merge-back) | Tightly coupled files that share an undecided contract |
| Restartable stages, approvals, crash recovery | **Durable workflow** (`t3-workflows` via `t3 workflow`) | Multi-stage pipelines with human `ask` gates, host reboots, or step retries (`t3 workflow start/show/signal/resume`) | One-off interactive coding sessions |

## Track state natively

Keep the phase list in chat and the host's built-in task list only. Do not create a `todo.md` or `.agents/artifacts/` plan file to track phase state or next modes.

- **Single-file or fully coupled tasks:** stay in one single session with no subagents, no thread groups, no workflows, and no mandatory review step.
- **Interactive multi-phase runs:** track progress in the host's built-in task list and group spawned threads under one `t3_thread_group`.
- **Durable or unattended runs:** keep per-run stage state and approvals inside `t3-workflows` (use `t3 workflow store` only for cross-run values).

## Phase plan and transitions

Before launching workers on a multi-phase task, present one compact table in chat:

`Phase | Owned files or contract | T3 mode | Verification check | Transition`

- Never assign two concurrent writers to overlapping files or an unsettled shared contract; settle the contract in a single-session phase first.
- At each phase boundary, verify real state (`git status`, commit SHA, and combined-tree checks after parallel merges), name the next phase and its T3 mode, and proceed automatically on safe, reversible phases. Pause only for risky, irreversible, or approval-gated steps.
- Check [delegation.md](delegation.md) for tier, effort, shared-pool limits, and review independence before dispatching workers.
