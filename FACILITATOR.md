# FACILITATOR.md — the runbook

This is the play-by-play for running navi-lite as a live, in-person session.
Your friend can read it too; it's not secret. But it's written for **you**, the
guide.

**The one thing to remember:** you're not demoing your setup. You're getting him
to *feel the difference on his own work*. Every gate ends with him pointing at
something he made and going "oh." Keep your hands off his keyboard. Let him type.

---

## Before he arrives (do this solo)

1. **Publish the repo** to your personal GitHub so he can clone it:
   `gh repo create navi-lite --public --source=. --remote=origin --push`
   (Fallback if his git is unhappy: AirDrop the folder. macOS Xcode Command Line
   Tools usually already provide `git`.)
2. **Rehearse Gate 4 once yourself** — it's the only step that can stall live.
   Build the hook from the answer-key below, wire it, relaunch, approve the
   prompt, run five turns, confirm the reminder fires and a memory file gets
   written. Do this once and the live run is muscle memory.
3. **Pick his real material in advance.** Text him: "Bring one real project and
   one real upcoming customer meeting." Gates 2 and 3 die without real inputs.
4. **Time-box expectation:** Gates 0–4 is a full, energetic ~2.5 hours. If energy
   flags, Gate 4 has a short path (below). The *build* is the lesson; the
   5-turn watch is just the flourish.

---

## The contrast lines (say these out loud)

The whole conversion is Desktop-vs-Code contrast. Have these ready:

- Gate 1: *"You just wrote your system prompt once. It's here every session, and
  it's a file you can edit. In Desktop you retype this in every chat."*
- Gate 2: *"Start a brand-new session — cold. Watch it already know the project.
  In Desktop, new chat means you re-paste everything, and it still forgets."*
- Gate 3: *"That skill ran the same phases in the same order with the same
  quality checks. Run it again tomorrow, you get the same rigor. That's
  determinism — the workflow lives in a file, not in the model's mood."*
- Gate 4: *"You just built working tooling and you didn't write a line of code.
  You told it what you wanted and you governed what it produced. That's the
  whole game."*

---

## Gate-by-gate

### Gate 0 — Install & first contact (~15m)
- He installs Claude Code, `cd`s into his clone, runs `claude`.
- Have him send one throwaway prompt so he feels the loop.
- **Don't linger.** This is on-ramp cost, not the payoff. Move.

### Gate 1 — Context as files (~25m)
- He opens `CLAUDE.md`, fills the blanks, edits "How I Work."
- Relaunch. Ask it something that should reflect his rules (e.g. "give me your
  read on X" — watch it be terse / push back if he asked for that).
- Detour worth taking: open `.claude/settings.json`, ask the agent to run
  something *not* on the allowlist (like `curl example.com`), watch it ask
  permission. **"That prompt is governance. You decide, not it."**

### Gate 2 — Projects as durable context (~25m)
- He copies `docs/projects/template.md` → a file for his real project, fills it.
- **Start a fresh `claude` session.** Ask about the project. It just knows.
- Point at `EXAMPLE-customer-meeting.md` if he wants a filled model first.

### Gate 3 — Skills as determinism (~40m)
- `/pov-lite` on his real upcoming meeting. Let it run the phases.
- Call out the gate when it refuses to proceed without the #1 outcome. Call out
  the ✓/✗ quality filters. Show him the talk track it wrote to `docs/notes/`.
- Then open `SKILL.md` together: *"This is the whole skill. It's just
  instructions. You could write one."* Segue to Gate 4.

### Gate 4 — Build the memory system (~40m) — THE PAYOFF
This is where "you could make these" becomes "I just did." See the full
answer-key below. The arc:
1. Look at `MEMORY.md` + `memory/` together. *"Storage and recall exist. Nothing
   writes to them yet. Let's build the missing piece — capture."*
2. **He types the plain-English prompt** (below) to Claude Code. The agent writes
   the hook. He does NOT hand-write bash.
3. Review the script together — explain the three concepts (below).
4. Wire it into `settings.json`; relaunch; **approve the hook-permission
   prompt** — that prompt is the governance lesson, don't rush past it.
5. Work ~5 turns, watch the reminder fire, let the agent write a real memory
   file, `git diff` it together.

**Short path if time is tight:** stop after step 3 (agent writes + you review the
script). The understanding is the lesson; skip the live 5-turn watch.

### Gate 5 — Go ambient (don't run live)
He has no work MCP and doesn't need it today. Point him at the README's Level 2
section for connecting his *personal* Google/Slack later. Deferred on purpose.

---

## Gate 4 answer-key (so the live build can't flounder)

### The plain-English prompt he types to Claude Code
> "I want a memory-capture reminder. Write a `UserPromptSubmit` hook, saved to
> `.claude/hooks/memory-reminder.sh`, that only does something if a `MEMORY.md`
> file exists in this project. It should count how many prompts I've submitted
> and, every 5th prompt, inject a reminder telling you to update `MEMORY.md` with
> anything worth remembering from the session. Keep the per-project counter out
> of git."

### Reference implementation (paste if the build wanders)
`.claude/hooks/memory-reminder.sh`:

```bash
#!/bin/bash
# UserPromptSubmit hook: every 5th prompt, nudge Claude to update MEMORY.md.
# Only fires if this project has a MEMORY.md at its root.

PROJECT_DIR="${CLAUDE_PROJECT_DIR:-$(pwd)}"

if [ ! -f "$PROJECT_DIR/MEMORY.md" ]; then
  exit 0
fi

# Per-project counter, kept next to the hook (gitignored).
COUNTER_FILE="$PROJECT_DIR/.claude/hooks/.memory-counter"

COUNT=0
if [ -f "$COUNTER_FILE" ]; then
  COUNT=$(cat "$COUNTER_FILE")
fi
COUNT=$((COUNT + 1))
echo "$COUNT" > "$COUNTER_FILE"

if [ $((COUNT % 5)) -eq 0 ]; then
  echo '{"hookSpecificOutput": {"hookEventName": "UserPromptSubmit", "additionalContext": "PERIODIC REMINDER: If anything durable came up this session (a preference, a decision, a project fact), save it to memory/ and add a line to MEMORY.md before your next response."}}'
fi
```

Make it executable: `chmod +x .claude/hooks/memory-reminder.sh`

### The settings wiring (add to `.claude/settings.json`)
Add a `hooks` block as a sibling of `permissions`:

```json
"hooks": {
  "UserPromptSubmit": [
    {
      "matcher": "",
      "hooks": [
        { "type": "command", "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/memory-reminder.sh" }
      ]
    }
  ]
}
```

(Remember JSON commas: `permissions` and `hooks` are two keys in the same object.)

### The three concepts to explain during review
1. **Hook event.** `UserPromptSubmit` = "run this every time I hit enter." Claude
   Code has a handful of these lifecycle events; this is the one that fires per
   prompt. (Others: on tool use, on session start, on stop.)
2. **The counter.** The script is stateless between runs, so it writes a count to
   a file and reads it back. That's why it can act "every 5th time." It's
   gitignored because it's machine-local state, not shared content.
3. **`additionalContext`.** The JSON the hook prints gets injected into the
   agent's context for that turn. That's the actual mechanism — a hook doesn't
   "talk to you," it *feeds the model context*. This is the same door your
   `CLAUDE.md` comes through, just triggered on an event.

### The governance beat (don't skip)
On first relaunch, Claude Code will ask him to **approve the hook** before it
runs. Say: *"It's showing you the command it's about to trust and asking your
permission. Hooks aren't silent background magic — you govern them. Approve it,
and now it's yours."*

---

## What YOU are watching for (Matt's own learning)

You wanted this session to surface where your real navi could improve. While he
works:

- **Where does he get confused?** Confusion points are where your own docs /
  skills are probably under-explained too.
- **What does he ask for that pov-lite/navi doesn't do well?** That's a feature
  request from a fresh set of eyes.
- **Which contrast landed hardest?** That's your best pitch line for the next
  skeptic — and maybe for evangelizing internally.
- **Did he reach for a skill you don't have?** Note it. Your next build.

Jot these in the margins. They're worth a memory entry when you get home.
