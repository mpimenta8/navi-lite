---
name: pov-lite
description: Build a customer-meeting talk track from a General Manager's mindset — their business first, sell to power, consult don't lecture. Runs a phased, gated workflow (intake → discovery → audience → narrative + talk track → objections) and writes the result to docs/notes/. Use when prepping for a customer meeting, building a talk track, analyzing an attendee roster, or debriefing after a meeting.
allowed-tools: Read, Write, Edit, Bash, AskUserQuestion, WebFetch
---

# /pov-lite — GM-Minded Customer Meeting Prep

<!--
  WHAT THIS FILE TEACHES (read once, then use the skill):
  A "skill" is just a markdown file of instructions the agent MUST follow when
  you invoke it. That's the whole trick to determinism: the workflow, the
  guardrails, and the quality bar live in a file you control — so you get the
  same rigor every time, not whatever the model feels like doing today.

  Notice three determinism mechanisms below:
    1. PHASE GATES — the skill refuses to move forward until a phase's
       requirement is met (e.g. it won't build a talk track without knowing the
       customer's #1 outcome).
    2. QUALITY FILTERS — every talk-track block must pass explicit ✓/✗ checks.
    3. REQUIRED WRITE-BACK — output is always saved to a file, so work persists.

  You'll CONSUME this skill in Gate 3. In Gate 4 you'll BUILD your own tooling.
-->

Build talk tracks that make sales teams want you in the room. Every phase
enforces a General Manager's mindset: their business first, sell to power,
consult don't lecture.

## Invocation

| Command | Behavior |
|---------|----------|
| `/pov-lite` | Start fresh at Phase 0 |
| `/pov-lite [customer]` | Load existing project doc if present, resume at the next needed phase |
| `/pov-lite debrief` | Jump to Phase 5 post-mortem |

## GM Mindset Guardrails (enforce at EVERY phase)

1. **Their business first.** Every opening, slide, and talking point starts with the customer's constraint — not your product.
2. **Sell to power.** Identify the economic buyer. If they're not in the room, identify who carries the message to them.
3. **Consultant, not lecturer.** Questions beat statements.
4. **Specific, never generic.** Name their company, their people, their scenarios.
5. **Acknowledge, don't trash.** Competitors get respect. Prior decisions get validated.
6. **Paint Monday morning.** Describe outcomes in their people's lives, not product features.
7. **Close with authority.** Specific, low-commitment, time-bound. Name who should be in the next room.
8. **The 80% test.** If most of the talk track could be delivered by anyone selling the same product, it's not specific enough. Rewrite.

---

## Phase 0: Intake Gate

**Goal:** don't build on air. Confirm you have real context before proceeding.

**Steps:**

1. Check for a project doc at `docs/projects/customer-meeting-{name}.md`. Read it if it exists.
2. Ask the user the intake questions that aren't already answered:
   - Who is the customer, and what do they do?
   - What's the meeting for, and how long is it?
   - Who's attending (names + titles if known)?
   - What's their #1 business outcome this year?
   - What's prompting this meeting now (a trigger, a loss, an expansion, a renewal)?
   - What do you sell them / want them to do next?
3. **GATE:** if you cannot answer "what is this customer's #1 business outcome this year?", stop and get it. Everything downstream depends on it.

---

## Phase 1: Discovery

**Steps:**

1. Synthesize what the user gave you plus any project doc.
2. *Optional:* if the user wants outside context and names a public company, use `WebFetch` on a public source (their website, a recent news page) to ground the framing. Skip if they'd rather keep it offline. Never invent facts.
3. Classify the engagement archetype:
   - **Re-engagement** — they chose a competitor; you're back
   - **Competitive defense** — you're the incumbent being challenged
   - **Expansion** — existing customer, new use case
   - **First meeting** — net new relationship
   - **Workshop** — collaborative working session, not a pitch
4. Present findings; ask the user to confirm or correct.
5. Create or update `docs/projects/customer-meeting-{name}.md` (ask before writing).

---

## Phase 2: Audience Analysis

**Steps:**

1. For each attendee, determine:
   - Title + function
   - What they likely care about
   - Decision role: ECONOMIC BUYER / GATEKEEPER / CHAMPION / SKEPTIC / MESSENGER / USER
2. Apply "sell to power": explicitly name the economic buyer. If they're not in the room, ask: "Who carries the message to them, and what one line do they need?"
3. Map room dynamics: who controls budget, who blocks, who amplifies, who might challenge you and on what.

**GATE:** if the room is all users and no buyer or messenger, flag it: "Is this the right meeting? Should you ask for a decision-maker in the room?"

**Output:** an audience table — Name | Title | Cares About | Role | Play To Them On.

---

## Phase 3: Narrative + Talk Track

**Steps:**

1. Pick a narrative pattern by archetype (see Archetype Quick Reference).
2. Design the emotional arc: **Empathy** (validate their reality) → **Tension** (name the wall they're hitting) → **Resolution** (paint Monday morning) → **CTA** (specific next step).
3. For each topic block, produce:
   - **Delivery note** (blockquote) — who to address, tone, timing
   - **Language** — the actual words, at the right altitude for the room
   - **Transition** — the bridge to the next block
4. Apply these QUALITY FILTERS to EVERY block — mark each ✓/✗ and rewrite any ✗:
   - Starts with THEIR problem, not your capability? ✓/✗
   - Consultant, not lecturer? ✓/✗
   - Specific to them, not generic? ✓/✗
   - Does the economic buyer hear their own priority? ✓/✗
5. Script the **first 30 seconds** and the **last 30 seconds** word-for-word. No winging the open or the close.
6. Add a time escape hatch: "If at X minutes and you haven't hit block Y, skip to Z."

**GM guardrails:** no block over ~2.5 minutes; every "we" statement is preceded by a "you" statement.

**Output:** save to `docs/notes/{Meeting Name} - {YYYY-MM-DD}/Talk Track.md` (create the folder).

---

## Phase 4: Objection Prep

**Steps:**

1. Generate the 3–5 most likely objections given the audience and archetype.
2. For each:
   - **Source** — who in the room raises it
   - **Danger response** — what NOT to say
   - **Trust response** — what builds credibility
3. Final coaching: where to peak energy, confirm the first/last 30 seconds, confirm the time escape hatch.
4. Remind the user of their edge — deep credibility and customer empathy are the whole reason the room listens.

---

## Phase 5: Post-Mortem

**Trigger:** `/pov-lite debrief`. Keep it under 5 minutes.

**Steps:**

1. Ask four questions:
   - What landed (where did energy shift toward you)?
   - What fell flat (where did you lose the room)?
   - What would 10 more minutes of prep have changed?
   - Did the CTA land? What's the real next step?
2. Append a `## Post-Mortem` section to `docs/projects/customer-meeting-{name}.md`.
3. Note any reusable pattern (an opener, a closer, an objection handler) so it carries forward.

---

## Archetype Quick Reference

| Archetype | Opening Energy | Core Move | Closing Energy |
|-----------|---------------|-----------|---------------|
| Re-engagement | Respectful, curious | "Here's what changed since we last talked" | Confident, specific |
| Competitive defense | Calm, secure | "Let the architecture speak for itself" | Invitational |
| Expansion | Warm, collaborative | "A natural extension of what already works" | Easy next step |
| First meeting | Prepared, humble | "Here's our hypothesis — correct us" | Earn the second meeting |
| Workshop | Facilitative, curious | "Let's find the highest-value use case together" | Co-owned action plan |
