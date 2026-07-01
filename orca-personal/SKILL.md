---
name: orca-personal
description: >-
  Delegate cross-project work through Orca: when a task needs changes in a different project
  than the current one, hand it off to that project's Orca workspace and drive a fresh
  `claude` there instead of editing across repos (e.g. a NEXUS change from an eu-svr-mgmt session).
user-invocable: true
---

# orca-personal

Personal convention for **cross-project delegation** via Orca. Load alongside `orca-cli`
for the full terminal/worktree command reference.

## Policy

When the change a task needs lives in a **different repo/project than the current one**,
do NOT edit that repo from the current session. Delegate it to the target project's Orca
workspace and drive a fresh `claude` there.

Example: the current project is `eu-svr-mgmt`. A required NEXUS change is handed off to the
`nexus` project (do not edit `~/pfct/nexus` from the `eu-svr-mgmt` session).

## Default delegation flow (existing worktree → new tab → split → claude on the right)

Use an **existing** worktree of the target project. Only create a new worktree if the user
explicitly asks for one.

1. **Find the target project + an existing worktree.**
   ```
   orca repo list --json                              # projects are named like "1) NEXUS"
   orca worktree list --repo id:<repoId> --json       # or: orca worktree ps --json
   ```
   Pick an existing worktree (selector: `id:` / `name:` / `path:` / `branch:`).
   Only if the user asks for a new worktree:
   `orca worktree create --repo id:<repoId> --name <task> --no-parent --json`.

2. **Create a new tab** (a new terminal) in that worktree — this becomes the left pane:
   ```
   orca terminal create --worktree <selector> --title "<task>" --json
   ```
   Capture its handle (`leftHandle`).

3. **Split the pane horizontally and run `claude` in the new (right) pane:**
   ```
   orca terminal split --terminal <leftHandle> --direction horizontal --command "claude" --json
   ```
   `--direction horizontal` splits left/right in Orca. Capture the new pane's handle
   (`rightHandle`). Launching `claude` as a terminal command avoids the `--agent claude`
   path, which may be disabled in the Orca agent registry.

4. **Wait for claude, clear the trust prompt, then send a self-contained brief:**
   ```
   orca terminal wait --terminal <rightHandle> --for tui-idle --timeout-ms 90000 --json
   orca terminal send --terminal <rightHandle> --text "" --enter --json    # dismiss folder-trust prompt if shown
   orca terminal wait --terminal <rightHandle> --for tui-idle --timeout-ms 15000 --json
   orca terminal send --terminal <rightHandle> --text "<full brief>" --enter --json
   ```

5. This is a **full handoff**: stop monitoring after sending unless the user asks to
   supervise. Do NOT use `orca orchestration task-create` for a plain handoff.

## Writing the brief

The delegated `claude` is a **fresh session with no context**, so the brief must be
self-contained. Include:

- Background and the problem being solved.
- Current implementation with **concrete file paths** in the target repo.
- The tasks to perform.
- Constraints: run the project's tests; commit on the worktree branch but **do not push or
  open a PR without explicit approval**; follow the target repo's commit/comment conventions
  and language.
- The end goal / definition of done.

Tip: write the brief to a scratchpad file and paste its full contents, so the handoff is
self-contained and not dependent on the sender's session state.

## Gotchas

- claude's TUI uses an alternate screen buffer, so `orca terminal read`'s `tail` only shows
  pre-TUI scrollback — you cannot see the TUI state. Rely on `terminal wait --for tui-idle`
  and the `status` field; a `✶` fragment appearing in the tail means claude is processing.
- Terminal handles are runtime-scoped. If Orca restarts or a handle goes stale, reacquire
  with `orca terminal list --json`.
- Report the target worktree path, branch, and pane handle back to the user so they can
  open that pane and review the delegated work.
