---
name: schedule
description: >
  Set up a recurring or one-time Lilith task, such as a daily project brief or a
  weekly check on one project, using the app's own scheduler. Use on
  "/lilith:schedule", when the user asks Lilith to run a brief or project check on a
  schedule, or when genesis offers one and the user says yes.
metadata:
  version: "1.0.0"
---

# Schedule -- Proactivity

Help the user set up work that runs on its own.

1. Confirm WHAT should run (e.g., "a morning brief", "a weekly spending check"),
   WHEN (cadence or a one-time future moment), and which project it concerns.
2. Create the scheduled task using the host's scheduling capability.
3. Confirm back in plain language: what will run and when. Offer to change or
   cancel it later.

Good defaults to offer during onboarding: a daily brief, and a weekly check on
the user's first project (e.g., new transactions for Finance).
