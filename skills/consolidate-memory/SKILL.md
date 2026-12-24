---
name: consolidate-memory
description: >
  Tidy Lilith's own memory files (memory.json and master-*.md in the user's Lilith
  workspace): merge duplicates, fix stale facts, prune old entries. Use on
  "/lilith:consolidate-memory" or "tidy my Lilith memory files". Works only on those
  files; it does not read or change Claude's built-in memory or chat history.
metadata:
  version: "1.0.0"
---

# Consolidate Memory

Scope: `memory.json`, `lilith-memory.json` and `master-*.md` inside the Lilith workspace
only. Never read or edit the app's built-in memory or past chats.

Reflective pass over the relevant memory file(s): merge duplicate entries, fix
stale facts, prune a bloated session log, and validate that cross-references
(people, projects, decisions) still resolve. Show the user a summary of what
changed. Never invent facts; only reorganize what is already recorded.

Two extra grooming passes:
- Reclassify stale open items past a threshold -- blocked (name the root cause AND
  owner), pending, or dormant -- rather than leaving them nominally "open."
- When a shared input value has changed (a rate, a path, a fee, a deadline), cascade
  it through every affected Lilith memory file in one pass -- never a split-brain where some
  files carry the old value.

The user asked for this pass, so make the merges and corrections and then show what changed.
Before removing anything that is not a duplicate, list it and get a yes, or move it to an
`archive/` folder in the same project instead of deleting it.
