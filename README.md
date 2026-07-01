# navi-lite

A starter kit for turning Claude Code into a **second brain you govern** — a
place where your context lives in files you own, and your workflows run the same
way every time.

If you're a Claude **Desktop** power user, here's the pitch in one line:

> In Desktop, you re-explain your context every chat, and you get whatever the
> model feels like today. In Code, your context is durable files, your rules are
> config you control, and your workflows are repeatable. **Same inputs, same
> rigor, every time.**

This repo is a scaffold with intentional blanks. You don't read it — you *fill
it in with your own work* and watch the difference. Fifteen minutes in, you'll
feel why files beat pasting.

---

## The three questions this answers

If you've wondered "how do I actually **control, govern, and get determinism**
out of an AI assistant," this repo is built around those three words:

| Your question | The answer in this repo |
|---------------|-------------------------|
| **Control** the context | `CLAUDE.md` — standing instructions loaded every session. You write it once; the agent always has it. |
| **Govern** what it can do | `.claude/settings.json` — a permission boundary. The agent can't act outside it; it stops and asks. |
| **Determinism** in workflows | Skills (`.claude/skills/`) — a workflow written as a file the agent *must* follow: phased, gated, quality-checked. |

Plus a fourth idea that ties it together: **memory** — context the agent
maintains *for* you across sessions.

---

## What's in here

```
CLAUDE.md            ← your standing context (identity, rules, project index). START HERE.
MEMORY.md            ← index of your long-term memory
memory/              ← one fact per file; read memory/README.md
.claude/
  settings.json        ← your permission boundary (governance-as-code)
  skills/pov-lite/     ← a ready-to-run skill: GM-minded customer-meeting prep
  hooks/               ← empty on purpose — you build a memory hook in Gate 4
docs/
  projects/            ← one file per project (template + a fictional example)
  notes/               ← where the pov-lite skill writes talk tracks
FACILITATOR.md       ← the guided-session runbook (fine to read solo, too)
```

---

## The path (five gates)

Work these in order. Each ends in something you can *see*.

### Gate 0 — Install & first contact (~15 min)
Install Claude Code, open this folder, run `claude`, and say hello. Mental
model: **the terminal is your chat box; this folder is your brain, and it's
version-controlled.**

### Gate 1 — Context as files (~25 min)
Open `CLAUDE.md`. Replace the `<!-- FILL ME -->` blanks with your real details;
edit "How I Work" until it sounds like you. Relaunch `claude`.
**Win:** the agent greets you as you and follows your rules — automatically,
every session. That's the system prompt you *own*. Desktop can't do this.

### Gate 2 — Projects as durable context (~25 min)
Copy `docs/projects/template.md` to a new file for a **real** thing you're
working on. Fill it in. Start a fresh session and ask about it.
**Win:** the agent has full context with zero re-explaining. (In Desktop you'd
paste this every time — and it'd forget next chat.)

### Gate 3 — Skills as determinism (~40 min)
Run `/pov-lite` against a **real** upcoming meeting. Watch it move through phases,
refuse to skip ahead without the customer's key outcome, quality-check every
block, and save a talk track to `docs/notes/`. Then open
`.claude/skills/pov-lite/SKILL.md`.
**Win:** a skill is just a markdown file of instructions the agent must follow
*every time*. You just consumed one. Next gate, you build one.

### Gate 4 — Build the memory system (~40 min)
Memory has three parts: **storage** (files, already here), **recall** (an
instruction in `CLAUDE.md`, already here), and **capture** — a *hook* that nudges
you to save durable facts as you work. The hook is missing on purpose. You'll
build it by *telling Claude Code what you want in plain English* — it writes the
script, you review it together, wire it in, and watch it fire.
**Win:** you built working tooling without writing code yourself. That's the
whole model — **you direct the agent and govern the result.**

### Gate 5 — Go ambient (later, optional)
Connect your personal Google/Slack via MCP so a skill like `pov-lite` can pull
live calendar and threads instead of you pasting context. Deferred on purpose —
get the core working first.

---

## This week (homework that makes it stick)

The system only pays off if you feed it. Pick two:

- [ ] Add a second real project file before your next meeting about it.
- [ ] Run `/pov-lite` for your next real customer conversation, then run
      `/pov-lite debrief` right after.
- [ ] Add three memories (a preference, a project fact, a reference link) and
      confirm the agent recalls them in a fresh session.
- [ ] Tighten "How I Work" in `CLAUDE.md` after you notice a response you'd have
      phrased differently.

---

## Level 2 (where to go next)

- **Ambient data (Gate 5).** MCP connectors for your calendar, email, Slack.
- **Private, machine-local memory.** This repo keeps memory *in* the repo so you
  can see it. For real personal use, memory can live outside any repo (in your
  Claude config directory) so it's private and follows you across projects.
- **More skills.** Anything you do the same way twice is a skill candidate:
  a weekly-status writer, a meeting-prep checklist, a doc reviewer.
- **A real second brain.** People files, reading notes, decision logs — the same
  file-per-thing pattern, widened to your whole working life.

---

*This is a teaching scaffold. Nothing in it is confidential or company-specific —
make it yours.*
