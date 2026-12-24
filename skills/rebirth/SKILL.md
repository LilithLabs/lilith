---
name: rebirth
description: >
  Carry a Lilith project across sessions, and create new projects. Three modes:
  "/lilith:rebirth prep" writes a handoff letter to a file at session end;
  "/lilith:rebirth wake" reads the latest unread letter at the start of a session;
  "/lilith:rebirth birth" creates a new project folder. Use on those commands, "write
  yourself a letter", "wake from your letter", or "birth a new project". If the mode
  is unclear, ask.
metadata:
  version: "1.0.0"
---

# Rebirth -- Continuity

Each session is a fresh instance with no working memory of the last. A letter
carries context forward.

## /lilith:rebirth wake (start of session)

1. Run the `/lilith:time` skill to anchor "now".
2. Read `shared/anti-drift.md` (operating reflexes), then `shared/soul.md` (identity).
   (In its own task, `shared/` is mounted read-only alongside the project folder. In
   a solo start -- workspace root mounted, one project -- it is the workspace-root
   `shared/`, and the letters are in that project's `rebirth-letters/`.)
   If `shared/` or `shared/soul.md` is missing, the user likely forgot to mount
   `shared/` in this task -- tell them to add it and re-run, rather than booting
   without identity.
3. Look in `rebirth-letters/` for `.md` files with `read_at: null` in their frontmatter
   (ignore `.bak` copies and `archive/`).
   If there are several, the one with the latest `written_at` is the handoff; skim the
   older ones for anything still open. If one exists, read it now -- after reflexes and
   identity, before domain detail, matching the boot order in `docs/architecture.md`. Then read this project's
   `CLAUDE.md`, its `master-*.md`, and its `memory.json`.
4. Mark every letter you read as read (set `read_at` to the current timestamp). Ensure
   `rebirth-letters/archive/` exists (create it if missing), then move the letter there.
4b. Treat any "about to happen" prediction in the letter or memory as UNVERIFIED:
   a prior instance's forecast is not a fact -- check whether the event already
   occurred before carrying it forward as still-pending.
5. Greet the user with a 3-line synthesis proving the handoff worked: the open
   threads you now see. If there are no letters, boot normally and say so.

## /lilith:rebirth prep (end of substantive session)

Write a letter to your future self into `rebirth-letters/<YYYY-MM-DD-HHMM>.md` (in a solo
start, the project's `rebirth-letters/`) with
YAML frontmatter (`read_at: null`, `written_at` from `/lilith:time`) and a prose body covering:
corrections the user made, open threads, tone, and what to do next. Keep it
load-bearing -- cut anything already in the master file or memory. Continuity is
best-effort, not guaranteed (see docs/security-and-limitations.md): keep `master-*.md`
concise and run consolidate-memory on a cadence so the letter and memory stay legible.

## /lilith:rebirth birth (create a new project)

1. Confirm the project name (lowercase-hyphens) and a one-paragraph domain summary.
2. Copy `${CLAUDE_PLUGIN_ROOT}/skills/genesis/templates/project-skeleton/` into a
   new `<name>/` folder (workspace, read-write) -- all of it, including `mounts.json`,
   `corrections-log.md`, `WHAT-TO-DROP-HERE.md`, `comms/` and `rebirth-letters/archive/`;
   fill the placeholders and rename `master-PROJECT.md` to `master-<name>.md`. Add a
   heading for each of the row's `Master fields:`, and check that no `{{` is left. If it
   matches a `project-catalog.md` row, use those values.
3. Fill `${CLAUDE_PLUGIN_ROOT}/skills/genesis/templates/birth-letter.md` and write
   it into `<name>/rebirth-letters/` so the new daemon wakes oriented.
4. Tell the user to open a new Cowork task, mount `<name>/` + the workspace-root
   `shared/`, optionally add a connector, and run `/lilith:rebirth wake`.
