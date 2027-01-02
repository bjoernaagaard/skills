---
name: navigate-t3
description: Use for independent reviews of an agent's work in T3 Code, moving a thread to another machine, and T3 Code setup or troubleshooting (t3.json, managed policy, host service, database cleanup, usage limits, captains and durable workflows). Not for ordinary coding.
---

# T3 Code

Follow T3's session instructions for operating the tools, subject to the user's explicit overrides.

## When the user requests an independent review

Start a fresh reviewer with `delegate_task`. Prefer a different model family from the author's to reduce shared blind spots. One provider can host several families.

The reviewer receives only `task`, without the parent conversation. Point to the original user thread and the work. If the patch is in the user's message, the thread ID locates both. For uncommitted edits, point to the shared checkout because a separate worktree starts from a commit.

For an independent review, including a cold re-check, omit prior findings and objections even when T3's default instructions ask for them. Give only the source pointers so the reviewer can judge for itself. A follow-up with the same reviewer keeps its context. Judge the result against the user's own words.

## Look it up

For version-sensitive details, read the relevant `https://t3.codes/docs/<page>.md`. The [index](https://t3.codes/docs/llms.txt) lists current pages. `t3 <command> --help` shows what the installed CLI supports.

| Need | Page | Start with |
| --- | --- | --- |
| `t3.json`, scripts and hooks | `t3-json` | Project settings override environment settings, which override the project folder's `t3.json`. Nested repositories' files are ignored. `runOnSettle` skips main checkouts and captains. |
| A setting is locked | `managed-policy` | `t3 policy show`. A locked value overrides project and environment settings. |
| Service environment variables | `background-service` | Edit `service.env` in the host's T3 home (default `~/.t3`), then `t3 service restart`. |
| A large database | `background-service` | Inspect with `t3 doctor --dry-run`. Get approval for downtime before `--fix` or Settings → Maintenance → Reclaim, which interrupt running agents. Reclaiming space doesn't repair damaged data. |
| T3 Code itself fails | `diagnostics` | **Triage an issue** in the command palette, or `t3 triage` if the app won't start. |
| Subscription limits | `usage` | `t3 usage limits` reads cached values without spending quota. Check the timestamp and notices. |
| Threads stopped by a usage limit | `thread-sidebar` | Settings → Threads → **Resume after usage limits**. For one thread, choose **Resume at reset** when a reset time is available. |
| Stages or approvals that must survive a restart | `workflows` | Workflows require Settings → Labs → Workflows on the host. To write one, follow the `t3-workflows` skill linked in the docs. A scheduled task runs a single prompt. |
| Captains setup, lifecycle or cross-machine takeovers | — | Read [references/captains.md](references/captains.md). |

## Moving a thread to another machine

`t3_thread_handoff` carries unpushed commits and uncommitted edits in the project's own repository. Check the other repositories the project tracks: their edits can block the move and their unpushed commits won't travel. Tell the user what needs committing and pushing before the move.

Ignored files such as `.env`, scheduled tasks and subagent threads stay behind; moving a captain also returns its taken-over threads once it departs (workers it started stay behind). Finish or stop running subagents first. For submodules or Git LFS, read “Continue a thread on another machine” on the `remote-access` page before moving.
