# T3 Code Captains

Non-obvious T3 Code captain mechanics not included in general session instructions.

## Enabling and custom brief

- **Enable:** Captains live in a hidden Labs section (`captainsEnabled` in `~/.t3/userdata/settings.json`, or reveal the hidden section in Settings search with `i love slop`).
- **Custom brief override:** A non-empty `captain-instructions.md` next to `settings.json` (default `~/.t3/userdata/captain-instructions.md`) replaces the built-in captain brief and collapses per-turn reminders into one generic note. Clear or delete it to restore upstream's brief and differentiated user-vs-worker reminders.

## Lifecycle

- **Promoting or demoting** requires an idle thread (rejected mid-turn) and unloads its session; the new role takes effect on the next message. Demoting returns taken-over threads (local and linked), while workers the captain started remain as its subagents.
- **Settling** leaves a captain running (it wakes on worker results, auto-resumes after restarts, and reopens on `message_user` or worker user-waits). Settling or archiving stops `watch_pull_request` on **local** managed threads and blocks new watches from them while settled/archived.
- **Deleting** a captain deletes **local** taken-over threads and local subagents. **Linked cross-machine** threads survive on their own machine; the remote user may need to remove a remaining claim. Give back any local thread you want to keep before deleting.
- **Moving:** `t3_thread_handoff` is excluded from `CAPTAIN_TOOLS`, so captains cannot move themselves.

## Workers and cross-machine takeovers

- **Worker PR watching:** Unlike ordinary delegated children, a captain's workers keep `watch_pull_request` and `unwatch_pull_request` (`subagent: false`).
- **Cross-machine takeover:** `t3_captain_thread` with `environmentId` leaves the thread running on the linked machine under a claim recorded in `delegatedFrom` (requires a full-access peer link). The remote user can always release it even if the captain's host is offline.
