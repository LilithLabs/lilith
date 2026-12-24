---
name: comms-check
description: >
  Scan the comms/ folders in a Lilith workspace for notes, requests and alerts left
  between the user's daemons. Use on "/lilith:comms-check", "check comms", or "any
  messages between my daemons". Does not read email or chat apps.
metadata:
  version: "1.0.0"
---

# Comms Check

1. Find every `comms/` folder across the user's projects.
2. Report any unhandled items (notes, requests, alerts) grouped by project.
3. If there are no projects yet, or all `comms/` folders are empty, say plainly
   "No items -- nothing waiting between your daemons" rather than erroring. For a
   solo user this is the normal, expected state.
