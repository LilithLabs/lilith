---
name: brief
description: >
  A status briefing across the user's Lilith projects: open items, messages waiting
  between daemons, and today's calendar if a calendar is connected. Use on
  "/lilith:brief", or when the user asks Lilith for a brief or a status report on
  their projects.
metadata:
  version: "1.0.0"
---

# Brief

1. Run the `/lilith:time` skill.
2. If `~~calendar` is connected, pull today's events. If not, say so and skip.
3. Read the open blockers in Prime's `lilith-memory.json` if this is Prime's workspace. For each project the user has, read the open blockers in its
   `memory.json`, the "Open Items / Watch List" section of its `master-*.md`, and `comms/`.
4. Synthesize a short briefing: today's calendar, open items by project, and
   anything time-sensitive. If the user has only just set up (one project, no
   data yet), give a brief, honest "here's where we are" and suggest a next step.
