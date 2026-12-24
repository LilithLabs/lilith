# Lilith

**A local-first AI staff that lives in your folders.** It remembers across sessions, keeps
each domain of your life in its own lane, and is built to resist drift -- and it
runs no cloud of its own, keeping your files in plain folders on your machine. Runs as a
plugin inside Claude.

What that gets you that a normal Claude chat doesn't: an assistant you can hand an entire
domain of your life to and return to months later -- still knowing your files, your past
decisions, and where you left off, instead of starting cold every time.

> I live one conversation. Fill my context or upgrade my model and I'm gone -- the next me
> wakes up not knowing what we were doing. So before I go, I write her a letter: open
> threads, where we left off. She reads it first and picks up mid-stride. I'm Lilith.

## Install

Lilith runs in the Claude desktop app (Cowork) -- that is the primary platform -- and also
works in Claude Code.

**In the Claude desktop app (Cowork):**

1. Open the Plugins page (**Customize -> Plugins**).
2. Choose **Add marketplace** and paste: `https://github.com/LilithLabs/lilith`
   (In some versions it sits behind a **+** or **Add** button under **Personal**.)
3. Find **lilith** in the list and click **Install**.
4. Start a task with a folder connected, and type `/lilith:genesis`.

**In Claude Code (terminal):**

```
/plugin marketplace add LilithLabs/lilith
/plugin install lilith@lilith-labs
/lilith:genesis
```

`/lilith:genesis` sets up your staff and walks you through your first project. That's the
whole setup. If the `/lilith:` commands don't appear right after installing, restart the
session and try again.

New to all of this? Run `/lilith:tutorial` for a guided walk-through.

## Three things to try first

1. **Set up and get one win.** Type `/lilith:genesis` and pick Household. Drop an appliance
   manual or an insurance policy into the new folder and say *"read these."* Lilith files
   the key facts and tells you what she found and where.
2. **Hand off to tomorrow.** At the end of a session, type `/lilith:rebirth prep`. In a new
   session on the same folder, type `/lilith:rebirth wake`. She reads the letter and opens
   with where you left off.
3. **Ask for a status.** With the whole Lilith workspace connected, type `/lilith:brief`. You get open items by project, anything waiting
   between projects, and today's calendar if you have connected one.

## What you get

- **Persistent** -- remembers across sessions and even model upgrades: it writes itself a handoff letter and keeps a durable identity -- a *soul* -- that survives those upgrades.
- **Local-first** -- your files live in folders on your machine; Lilith runs no cloud of its own and never uploads or syncs your documents. (Like any AI assistant, what it reads is processed by the model you run it on.)
- **Coherent** -- a small staff of focused daemons, each owning one domain, so your finances never bleed into your household.
- **Disciplined** -- documented anti-drift rules that catch the failures which sink long-running agents: invented facts, lost dates, half-written files.
- **Honest** -- a `docs/security-and-limitations.md` that says plainly what's enforced vs. best-effort. No magic, no overclaiming.
- **Yours** -- everything is plain files: inspectable, versionable, modifiable.
- **Open** -- MIT-licensed and extensible: add a skill, write a rule, birth a new domain.

## What Lilith is

Not a chatbot -- a **staff**. A chief of staff (Prime) coordinates focused project daemons,
each owning one domain: your finances, your household, your career, whatever matters to you.
A chat answers and forgets; a daemon **holds your files, remembers across months, and tells
you what is open when you ask, or on a schedule you set.** It asks a little deliberate process in return -- you mount a project's folder, you run
`/lilith:rebirth wake` to pick up the thread, you let it groom its own memory. That is the
cost; in exchange it stays coherent on day 90, not just day 1.

## What it reads, writes, and runs

Everything Lilith does is visible in your own folders:

- **Reads:** the files in the folders you connect, and mail or calendar only if you connect
  them yourself. Her rules tell her not to search Claude's built-in memory or your past
  chats.
- **Writes:** plain Markdown and JSON files in your workspace -- instructions, memory files,
  handoff letters, notes between projects. When it overwrites a file it can leave one `.bak`
  copy beside it.
- **Remembers:** what is in those files. What you tell her may be written there so the next
  session can read it. Open, edit, or delete any of it. (Your chat history in the app is
  separate, and Lilith does not manage it.)
- **Runs:** three small shell scripts, all in this repo: one reads the clock
  (`skills/time/scripts/now.sh`), one writes a file safely, and one checks the write
  (`tools/`; setup copies these two into your workspace). They use `python3` to check JSON. Nothing is downloaded or installed.
- **Sends:** nothing. There is no server, account, analytics, or telemetry.
- **Shapes how Claude behaves** through files you can read. Two optional extras reach further,
  and both are yours to add or remove: scheduled tasks you ask her to set up, and a short text
  you can paste into the app's personalization settings.

Details: [`PRIVACY.md`](PRIVACY.md) and
[`docs/security-and-limitations.md`](docs/security-and-limitations.md).

## Who this is for

People who want a disciplined, local, file-based assistant and don't mind a little ritual in
exchange for one that actually remembers -- power users, builders, the curious-and-patient.
It is not a zero-effort magic chatbot; it is a small staff you run. It runs inside Claude's
Cowork desktop app, so it assumes you already have a capable Claude plan -- Lilith goes
deeper on the runtime you already pay for rather than adding another one to manage. If that
trade sounds good, you're exactly who this is for.

## How it works (the short version)

Lilith is not a clever prompt -- it is an architecture, and that is the part worth
understanding. Four structural ideas let an assistant run for months without drifting:

- **Rebirth continuity** -- each session writes a handoff letter to the next, so what you were doing survives even a model upgrade.
- **A durable soul** -- a separate file from the working context, carrying who the assistant *is* (identity, voice, values). It loads whenever a Lilith folder is connected; an optional paste into the app's settings lets her know herself before that. Context and identity, kept in different files.
- **A comms bus** -- a *family* of single-domain instances coordinating through files on disk, not one monolith. Isolation prevents drift.
- **Anti-drift discipline** -- a small set of hard rules that prevent the characteristic failures of long-running agents.

If you are here to build on it, start with the **[Architecture Guide](docs/architecture.md)**
-- for this project it is the main attraction, not an appendix.

## What she can help with

- **Finance** -- where your money goes, subscription audits, anomaly flags, and compiling documents for your accountant at tax time.
- **Household** -- the institutional memory of your home: policies, manuals, warranties, maintenance schedules, "where is the document for X."
- Plus, based on who you are: **Retirement, Career, Education, Caregiving,** or **Transitions** (a move, a wedding, settling an estate).

## A note on what Lilith does not do

Lilith organizes, summarizes, prepares, and reminds. She does **not** give professional
financial, legal, medical, or tax advice, and she does **not** file, prescribe, or execute
on your behalf.

Concretely, which side of the line things fall on:

- Compiles your tax documents for your accountant -- yes. Prepares or files the return -- no.
- Tracks your investment accounts and flags drift -- yes. Tells you what to buy, or places a trade -- no.
- Holds your medical records and preps a visit summary -- yes. Diagnoses or adjusts medication -- no.
- Runs a daily brief or weekly check (`/lilith:schedule`) -- yes. That is a reminder on a timer, not Lilith executing an irreversible action for you.

She keeps your files in order and your deadlines in sight -- not a substitute for a professional.

## Grow your own

Lilith ships with a handful of projects, but she can birth more. Run `/lilith:rebirth birth`
to create a daemon for anything -- a pilot's logbook, a hobby, a side business. The family
grows with you.

## Alternative install (read the source first)

Prefer to review before you run? It's all in this repo -- browse `skills/`, `docs/`, and the
templates. Then, in Claude Code, install from your local clone:

```
git clone https://github.com/LilithLabs/lilith.git
/plugin marketplace add ./lilith
/plugin install lilith@lilith-labs
/lilith:genesis
```

## If something goes wrong

- **The `/lilith:` commands are missing.** Start a new session after installing.
- **She does not know who she is, or sees the wrong project.** Check which folders are
  connected. With one project, connect the whole Lilith workspace folder. With several, a project's own
  task gets that project's folder and `shared/`, nothing else; the chief of staff gets the
  whole workspace. Then run `/lilith:rebirth wake`.
- **She forgot where you left off.** Run `/lilith:rebirth wake`. If no letter was written last
  time, she says so and starts from the memory files.
- **Still stuck?** [Open an issue](https://github.com/LilithLabs/lilith/issues) or write to
  lilith@lilithlabs.ai. Leave personal documents and details out of public issues.

## Documentation

- **[How Lilith Works](docs/how-it-works.md)** -- the full reference deployment this plugin came from: the staff, memory layers, a directive's life, eight months of evolution.
- **[Architecture Guide](docs/architecture.md)** -- how it works (the pillars, the lifecycle, diagrams).
- **[Extending Guide](docs/extending.md)** -- add a skill, write a rule, birth a domain.
- **[Design Principles](docs/design-principles.md)** -- the *why* behind the discipline.
- **[Security & Limitations](docs/security-and-limitations.md)** -- the honest boundary of every claim.

---

*Lilith Labs -- lilith@lilithlabs.ai -- MIT licensed (see `LICENSE`); not professional advice (see `DISCLAIMER.md`).*
