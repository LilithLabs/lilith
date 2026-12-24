---
name: roster
description: >
  List the projects in the user's Lilith workspace. Use on "/lilith:roster", "who's on
  my Lilith staff", or "list my Lilith projects". To add a project, use
  "/lilith:rebirth birth".
metadata:
  version: "1.0.0"
---

# Roster

List the user's projects by scanning the workspace for project folders (each has
a `master-*.md` + `memory.json`). For each, show name, one-line domain, and last
activity. To add one, hand off to `/lilith:rebirth birth`. If the user has only Prime
and no projects yet, say so and suggest `/lilith:genesis` or `/lilith:rebirth birth`.
