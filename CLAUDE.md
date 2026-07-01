<!--
================================================================================
  CLAUDE.md — this file IS your context. Read this comment once, then delete it.
================================================================================

  Claude Code reads this file automatically at the start of EVERY session in
  this folder. Whatever you put here becomes standing instructions the agent
  always has — no pasting, no re-explaining. This is the thing Desktop can't do.

  Two layers stack, most-general first:
    1. ~/.claude/CLAUDE.md   — GLOBAL. Applies to every project on your machine.
                               Put machine-wide preferences there (how you like
                               commit messages, your name, etc.).
    2. ./CLAUDE.md (THIS)    — PROJECT. Applies only in this folder. Overrides
                               and extends the global one.

  How to use this file in Gate 1:
    - Replace every <!-- FILL ME --> with your real details.
    - Edit "How I Work" until the defaults actually sound like you.
    - Relaunch `claude` and watch the agent behave like it knows you.

  Keep it tight. This file is loaded on every turn — bloat costs you context
  budget. A page or two is plenty.
================================================================================
-->

# About Me

<!--
  WHY THIS SECTION EXISTS: gives the agent your identity and domain so it stops
  guessing. The more specific you are, the less it hedges. One short paragraph.
-->

I'm <!-- FILL ME: your name -->, a <!-- FILL ME: your role/title --> at <!-- FILL ME: company / team -->.
My background is in <!-- FILL ME: 1-2 sentences — where you came from, what you're expert in -->.
I mainly work on <!-- FILL ME: what you actually spend your days building/deciding -->.

# How I Work

<!--
  WHY THIS SECTION EXISTS: this is your governance layer for TONE and BEHAVIOR.
  These are seeded with sensible defaults — edit them until they're true for you.
  Delete any you don't want. Add your own.
-->

- Be direct and terse. Skip filler and preamble; lead with the answer.
- Push back when my thinking is murky or there's a better approach. Be a
  trusted advisor, not a yes-machine.
- I'm technical but not a career engineer — when you use CLI, git, or config,
  briefly explain what you're doing and why, so I learn by doing.
- When drafting text in my voice, match how I actually write. <!-- FILL ME: any writing tics? e.g. no em-dashes, no exclamation points -->
- Ask before doing anything hard to undo (deleting, overwriting, sending).

# Active Projects

<!--
  WHY THIS SECTION EXISTS: this is an INDEX, not the content. Each project's real
  detail lives in its own file under docs/projects/. The agent reads the file
  when a project is relevant. You'll create your first real one in Gate 2.

  Pattern: one line per project → link to its file. Keep this list short and
  current; it's a table of contents, not a dumping ground.
-->

- <!-- FILL ME: Project name --> — [docs/projects/FILL-ME.md](docs/projects/FILL-ME.md)
- Example customer meeting (fictional, for reference) — [docs/projects/EXAMPLE-customer-meeting.md](docs/projects/EXAMPLE-customer-meeting.md)

# Memory

<!--
  WHY THIS SECTION EXISTS: this is the RECALL half of the memory system. It tells
  the agent to treat MEMORY.md as a durable, cross-session notebook. Storage
  (MEMORY.md + memory/) already exists in this repo. The CAPTURE half — a hook
  that nudges you to save — you'll BUILD in Gate 4. Leave this section as-is.
-->

You have a persistent memory in `MEMORY.md` (an index) and the `memory/` folder
(one fact per file). At the start of a session, consult `MEMORY.md` to recall
what's relevant. When something durable comes up — a stable preference, a
decision, an ongoing project fact — that isn't already captured, save it: write
a file in `memory/` following `memory/README.md`, then add a one-line pointer to
`MEMORY.md`. Don't save things already recorded here or in the code. Keep each
memory to one fact.
