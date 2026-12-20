# Projects, multi-repo workspaces, and `t3.json`

Read this reference before creating or updating T3 Code projects, changing tracked folders, editing `t3.json`, or setting up custom worktree layouts and settle hooks.

## Project management (`t3_project_*`)

- Inspect first (`t3_project_list`, `t3_project_read`) before creating, updating, or deleting a project.
- Clone then register: run `t3_project_clone`, then `t3_project_create` with the same `environmentId`. Omitting `workspaceRoot` on `t3_project_create` initializes a new Git repo from `title` with a README and initial commit (check `commitError`; the project still exists if the commit fails).
- Preserve tracked folders: `t3_project_update.trackedFolders` replaces the entire list. Always call `t3_project_read` first and pass the merged list.
- Deletion safety: `t3_project_delete` leaves files on disk; nonempty projects require `force: true` and explicit user authority.

## Checked-in project config (`t3.json`)

Place `t3.json` at the project root with `"$schema": "https://t3.codes/schema/t3.json"`. Never put secrets in `t3.json`.

- **Precedence (first non-inherited value wins):** `Project override in Settings` -> `Environment setting` -> `t3.json` -> `Built-in default`.
- **Shadowing:** a project script override in Settings (`projectSettingsOverrides`) hides every checked-in `t3.json` script. When `t3.json` owns scripts, leave them on **Inherit**.
- **Multi-repo rule:** only the **project folder's** `t3.json` is read; nested repository `t3.json` files are ignored.
- **Top-level fields:** `iconPath`, `defaultThreadEnvMode` (`"local"` or `"worktree"`), `worktreeSubmodules` (`"recursive"`, `"top-level"`, or `"none"`), `worktreeSparsePatternsPath` (repo-relative non-cone Git sparse-checkout file; Git 2.35+; missing file fails worktree creation), `ignoreRepositories` (relative paths excluded from repo discovery and worktrees), `worktreeLayout`, and `scripts` (up to 50 project actions).

### Project actions (`scripts`)

- Fields: `name`, `command`, `icon` (`play` default, `test`, `lint`, `configure`, `build`, `debug`), `runOnWorktreeCreate`, `async`, `stopOnSettle`, `runOnSettle`, `previewUrl`, and `autoOpenPreview` (desktop only).
- `runOnWorktreeCreate`: runs on new worktrees (`async: true` default starts the agent immediately; `async: false` holds the agent until exit). Skipped for agent-initiated worktrees below `full-access`.
- `runOnSettle`: runs in worktree threads only (skipped on main checkouts), serialized one at a time server-wide; terminal closes on success and stays open on failure. Use it to drop heavy build output (e.g. `cargo clean` for Rust `target/`).
- `stopOnSettle`: stops that action's terminal and child processes when its thread settles.
- **Port and local-state isolation:** Git worktrees isolate files, `.git/index` and branches, not `localhost` ports, local databases, Redis or containers. For parallel worktrees, use dynamic ports (e.g. `--port 0`, auto-detected by T3 **Servers** without hardcoding `previewUrl`), derive per-worktree DB/temp paths inside `runOnWorktreeCreate`, and set `stopOnSettle: true` on dev servers.

### Custom `worktreeLayout` and multi-repo worktrees

- T3 Code auto-discovers Git repos one level down (plus one level deeper inside non-repo folders) and tracks external folders per machine (`trackedFolders`, max 128).
- Worktree threads select all repos by default when `<= 8` and none when `> 8`; pass `workspaceStrategy.repositories` explicitly when targeting specific repos. Plain-folder files outside repos are linked (shared) across worktrees.
- `worktreeLayout` (`{ create, remove }`) runs in the project folder (10-minute timeout, serialized per project) with `T3_PROJECT_ROOT`, `T3_WORKTREE_ROOT`, `T3_WORKTREE_PROJECT_PATH`, `T3_WORKTREE_BRANCH`, `T3_WORKTREE_BASE`, and `T3_WORKTREE_REPOSITORIES`. `create` must idempotently create linked Git worktrees on `T3_WORKTREE_BRANCH`.
- **Approval gate:** exact `create`/`remove` command strings require human approval on web/desktop (invalidated on any edit), and agents need `full-access` to trigger `worktreeLayout` or `runOnWorktreeCreate`. If blocked, report the constraint instead of creating worktrees in the shell.
