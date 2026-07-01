# How memory works

Memory is just files. No database, no magic — that's the point. You can read
every memory, edit it, and `git diff` it. This folder is the agent's long-term
notebook, and `../MEMORY.md` is its table of contents.

## The three parts of the system

| Part | What it is | Where it lives | Status |
|------|-----------|----------------|--------|
| **Storage** | The memory files themselves + the index | `memory/` + `MEMORY.md` | ✅ shipped |
| **Recall** | The instruction telling the agent to read `MEMORY.md` each session | the `# Memory` block in `CLAUDE.md` | ✅ shipped |
| **Capture** | A hook that nudges you to save durable facts as you work | `.claude/hooks/` | 🔨 you build this in Gate 4 |

Storage and recall already work — put a fact in a file, add a line to
`MEMORY.md`, and the agent will use it next session. Capture is what makes it
happen *automatically* instead of you remembering to ask.

## File format

Each memory is one file, one fact, with frontmatter:

```markdown
---
name: short-kebab-case-slug
description: one-line summary — used to decide relevance during recall
metadata:
  type: user | feedback | project | reference
---

The fact itself. Keep it to one thing. For feedback or project memories,
follow with a short **Why:** line so future-you remembers the reasoning.
```

## The four types

- **user** — who you are: role, expertise, stable preferences.
- **feedback** — how you want the agent to work with you (a correction, a
  confirmed approach). Always include the *why*.
- **project** — an ongoing fact about a piece of work that isn't obvious from
  the files. Convert relative dates to absolute ("next Friday" → the date).
- **reference** — a pointer to something external (a URL, a doc, a dashboard).

## Rules of thumb

- One fact per file. If you're writing "and also," start a second file.
- Don't save what's already in the code or in `CLAUDE.md`.
- Delete memories that turn out to be wrong — memory is editable, keep it true.
- After adding a file, add a one-line pointer to `MEMORY.md`.
