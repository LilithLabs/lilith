---
name: time
description: >
  Check the machine clock and report the current date and time, local and UTC. Use
  when the user runs "/lilith:time" or asks for the current date or time, and when
  another Lilith skill needs a timestamp or is about to do deadline math.
metadata:
  version: "1.0.0"
---

# Time

Never guess the date or time. Always check.

Run the bundled script:

```bash
bash ${CLAUDE_PLUGIN_ROOT}/skills/time/scripts/now.sh
```

Present both local and UTC clearly, e.g. "2026-06-19 15:12 BST (Friday) -- 14:12 UTC".

If the user stated a time in their message, compare against the machine clock
and note any discrepancy greater than a few minutes -- it may signal that the
session resumed later than the model assumes -- if so, re-check any deadline math
or "X days ago/from now" reasoning before you state it.
