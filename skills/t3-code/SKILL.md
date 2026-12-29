---
name: t3-code
description: Facts about T3 Code that its tools and session instructions leave out, covering host service settings, database cleanup, usage limits, t3.json and project settings, managed policy, durable workflows, and what a move to another machine leaves behind. Use to set up, configure or troubleshoot T3 Code, to move a thread to another machine, or to get an independent review of an agent's work. Not for ordinary coding.
---

# T3 Code

T3 already tells every session how to start, follow and stop delegates and threads, and how to handle pull requests. Follow those instructions, except where user-configured T3 session overrides explicitly supersede them. This skill holds only what they leave out.

## Look it up

T3 Code changes often, so read the page before you answer instead of relying on memory. Fetch `https://t3.codes/docs/<page>.md`. The index is <https://t3.codes/docs/llms.txt>, and `t3 <command> --help` shows what the installed version supports.

| Need | Page | Start with |
| --- | --- | --- |
| `t3.json`, scripts, setup and settle hooks | `t3-json` | A value in Settings, for the project or the whole environment, hides the one in `t3.json`. T3 reads only the project folder's file, not those in nested repositories |
| A setting that is locked or does not stick | `managed-policy` | `t3 policy show`. A locked value beats Settings and project overrides, so only the administrator can change it |
| Environment variables for the background service | `background-service` | `~/.t3/service.env`, then `t3 service restart` |
| A large T3 database | `background-service` | `t3 doctor --dry-run`. Ask before `--fix`, because it pauses the server and every agent on it, sometimes for over an hour. It only reclaims space and does not repair damaged data |
| T3 Code itself fails | `triage` | The user runs **Triage an issue** from the command palette, or `t3 triage` in a terminal if the app does not start |
| Subscription limits left | `usage` | `t3 usage limits`, which spends nothing. The numbers are cached, so check their time and `notices` |
| Threads stopped by a usage limit | `thread-sidebar` | **Resume after usage limits** in Settings → Threads |
| Stages, approvals, or work that must survive a restart | `workflows` | `t3 workflow`, once the user turns on Workflows in Settings → Labs. To write one, follow the `t3-workflows` skill that the page links. A scheduled task only repeats one prompt |

## Decide

- **Independent review:** use `delegate_task` with a model from another provider than the author's, because a model tends to accept its own mistakes.
- **Move to another machine:** `t3_thread_handoff` carries unpushed commits and uncommitted edits in the project's own repository, but nothing from other repositories the project tracks. T3 refuses the move while those have uncommitted edits, and does not check them for unpushed commits. Check them first, and tell the user what to commit and push. Ignored files such as `.env`, scheduled tasks and running subagents also stay behind. If the project has submodules or Git LFS files, read "Continue a thread on another machine" in the `remote-access` page first.
