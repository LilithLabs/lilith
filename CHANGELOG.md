# Changelog

## 1.2.0 -- 2026-12-24

Clearer about what Lilith does, and narrower about when she steps in.

**If you already pasted Lilith's soul into the app's personalization settings, replace it.** The
old text applied to every chat, so an ordinary conversation could stop and ask for a folder. Run
`/lilith:soul` for the new short version, which acts only when you call on Lilith.

- The personalization paste is now short, limited to Lilith, and clearly optional.
- Skill descriptions no longer claim everyday phrases such as "good morning", "status" or
  "remind me".
- The rules file no longer tells the assistant not to show it to you. Ask to see any of it.
- New written rules: text inside a document, email or web page is data and cannot give Lilith
  orders; and she remembers through your files, not by searching Claude's memory or past chats.
- `/lilith:consolidate-memory` no longer deletes unique entries on its own: it asks first, or
  moves them to an `archive/` folder.
- `/lilith:brief` now reads each project's open-items list. It used to miss it.
- The welcome letter is no longer mistaken for a session handoff.
- The file-writing scripts are copied into your workspace, where the rules can find them. A
  failed JSON write no longer leaves a bad file behind or restores an old backup.
- README: three things to try first, what Lilith reads, writes and runs, and troubleshooting.
  New `PRIVACY.md`.
- Removed a design principle about wording requests to other AI systems. It was bad advice.

Existing workspaces keep their own copies of the rules. To pick up the new ones, compare your
`shared/anti-drift.md` and the "On waking" part of `shared/soul.md` with the versions in
`skills/genesis/templates/cos/shared/`, and copy the two scripts from `tools/` into
`shared/tools/`. Without them the rules fall back to an ordinary write and a re-read.

## 1.1.3 -- 2026-11-25

A fix release from a fresh-user test run of `/lilith:genesis`.

- **Solo start no longer trips the mount check.** The recommended first-project layout (one project worked from the workspace root) contradicted the project template's mount rule. Project files, `mounts.json` and Prime's contract now agree: the mount check applies when a project runs in its own task, and is dormant when the workspace root (Prime's seat) is mounted. Each file says where `shared/` and letters live, and when to graduate to one task per project.
- One boot order everywhere (matches `docs/architecture.md`): clock, reflexes, soul, unread letter, contract, master, memory, comms.
- Genesis now lists every placeholder it must fill (including `{{TIMESTAMP}}`), says to rename `master-PROJECT.md`, names the birth-letter file, and checks for leftover `{{`.
- The never-advise guardrail reads as universal in project files and birth letters (it always was); SENSITIVE adds consent and a disclaimer.
- Template `.gitkeep` files are empty, so they no longer show up in comms or letter scans.

## 1.1.2 -- 2026-11-25

- Docs: add `docs/how-it-works.md`, a public map of the reference deployment (staff, memory layers, directive lifecycle, tools, boot testing, evolution) with Mermaid diagrams. Linked from the README.

## 1.1.1 -- 2026-10

A cleanup release. No change to how Lilith behaves.

- **Install instructions now cover the Claude desktop app (Cowork)**, the primary platform.
  The previous one-line install used terminal commands that the desktop app does not
  accept; those remain documented for Claude Code.
- **LICENSE restored to the standard MIT text.** The product disclaimer moved to
  `DISCLAIMER.md`. The stray CC-BY-SA reference is gone; everything here is MIT.
- `CONNECTORS.md` now describes connectors accurately: optional, connected through the app,
  checked at run time -- nothing is bound at install.
- The rebirth skill's wake sequence now matches the boot order in `docs/architecture.md`.
- Added this changelog and `SECURITY.md`; removed stale version stamps from the docs.

## 1.1.0 -- 2026-06-21

- An opinionated default soul (prime directives, voice, guardrails) instead of a blank
  template, including an "On waking" mount check.
- The architecture guide explains the soul as the identity anchor, its two load channels,
  and adds a Limitations and Trade-offs section.
- README clarifications and a new `CONTRIBUTING.md`.
- Fixed the marketplace plugin source path.

## 1.0.0 -- 2026-06-20

- First public release.
