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

This skill covers **different-repo** work only. For a worktree of the current repo, follow the
Orca section in `~/.claude/CLAUDE.md`: create it without `--agent` and keep working in the
current session.

When the change a task needs lives in a **different repo/project than the current one**,
do NOT edit that repo from the current session. Delegate it to the target project's Orca
workspace and drive a fresh `claude` there.

Example: the current project is `eu-svr-mgmt`. A required NEXUS change is handed off to the
`nexus` project (do not edit `~/pfct/nexus` from the `eu-svr-mgmt` session).

## Default delegation flow (run `claude` in the worktree's first/default terminal)

**Never create an extra tab or split for the AI.** `claude` must run in the worktree's
**first (default) terminal** — the one Orca auto-opens on `worktree create`, or the existing
default terminal of an existing worktree.

Reuse an **existing** worktree of the target project. Only create a new worktree if the user
explicitly asks for one.

1. **Find the target project + worktree.**
   ```
   orca repo list --json                              # projects are named like "1) NEXUS"
   orca worktree list --repo id:<repoId> --json       # or: orca worktree ps --json
   ```
   Pick an existing worktree (selector: `id:` / `name:` / `path:` / `branch:`).

2. **Get `claude` running in the first terminal — no new tab, no split.**

   - **New worktree** (only if the user asked): launch the agent in the first terminal at
     creation time, with a parent (see [Parent lineage](#parent-lineage)):
     ```
     orca worktree create --repo id:<repoId> --name <task> --parent-worktree <parent> \
       --agent claude --prompt "<full brief>" --json
     ```
     If the Orca agent registry has `--agent claude` disabled, create the worktree normally
     (`orca worktree create ... --json`) and start claude in its first terminal as below.

   - **Existing worktree**: take the **first** terminal's handle and start `claude` there:
     ```
     orca terminal list --worktree <selector> --json   # use the first terminal's handle
     orca terminal send --terminal <firstHandle> --text "claude" --enter --json
     ```
     Only if the worktree has no terminal at all, create exactly ONE:
     `orca terminal create --worktree <selector> --command "claude" --json`.

3. **Wait for claude, clear the trust prompt, then send a self-contained brief** (skip if the
   brief was already passed via `--agent claude --prompt`):
   ```
   orca terminal wait --terminal <handle> --for tui-idle --timeout-ms 90000 --json
   orca terminal send --terminal <handle> --text "" --enter --json    # dismiss folder-trust prompt if shown
   orca terminal wait --terminal <handle> --for tui-idle --timeout-ms 15000 --json
   orca terminal send --terminal <handle> --text "<full brief>" --enter --json
   ```

4. This is a **full handoff**: stop monitoring after sending unless the user asks to
   supervise. Do NOT use `orca orchestration task-create` for a plain handoff.

## Parent lineage

Every new worktree gets a parent so the sidebar nests it under the work it came from
(`N children` chip). Never pass `--no-parent` unless the user says the work is unrelated.

Orca only accepts a parent from the **same repo and host**, so pick `<parent>` by case:

| Caller session | Target repo | `<parent>` |
| --- | --- | --- |
| Same repo (default checkout or another worktree) | same | `active` |
| Different repo, caller is inside a folder workspace | different | `folder:<folderId>` |
| Different repo, otherwise | different | the target repo's default-branch worktree, e.g. `path:/Users/myunghyunkim/pfct/nexus` (absolute) |

- A cross-repo `worktree:<id>` parent is not eligible and will not nest; do not use it.
- Re-parent an existing worktree with
  `orca worktree set --worktree <child> --parent-worktree <parent> --json`.
- Confirm with `orca worktree show --worktree <child> --json` (`parentWorktreeId`) and report
  the parent to the user.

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
- Report the target worktree path, branch, and terminal handle back to the user so they can
  open that terminal and review the delegated work.
