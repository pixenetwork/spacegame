# spacegame — Prototype Plan

> The smallest thing that proves **drifting, collecting, and building** — built from
> what **REA** finds in **Raft**. Built in order, one step at a time, playtested
> after each step. **No suggestions** — only things REA found in Raft or the owner
> created. (Updated by Magnitude, 2026-12-24, round 2.)

---

## What the prototype is

A tiny playable loop: a ship drifts through space, picks up what drifts by, and
builds something that helps it survive — using the rules REA reverse-engineers from
Raft. If this loop is fun, the rest of the game follows. If it is not, we stop.

## What it is not

Not the full game. No combat, no planets, no story, no multiplayer, no art pass.
It is the proof that the loop works. Raft's other features come later, one at a
time, after the loop is proven.

---

## Step 0 — Create the repo (before anything else)

1. Create **`DAWGZ55/spacegame`** on GitHub (public). It does not exist yet — we
   create it.
2. First commit: this `claude-handoff/` folder — `CONCEPT.md`, `PROGRESS.md`,
   `PROTOTYPE_PLAN.md`. Nothing else.
3. Cut a branch `claude-handoff`, open a PR for the folder. This is the first real
   PR of the project.

## Step 1 — Pick ONE engine, and record it

1. Choose **one**: Unity, Godot 4, or other. (Working recommendation: **Godot 4** —
   open source, fits the REA/OSS theme. The owner decides.)
2. Create the project skeleton. Record the choice in `PROGRESS.md` (Undecided #3).
3. One screen, one ship, and controls that feel right. Nothing else yet.

## Step 2 — REA reverse-engineers Raft

REA is installed: **`rea-agents` 7.2.0**, MCP-wired into Magnitude
(`mcp_servers.rea` in Hermes — see `PROGRESS.md`). REA does the reading;
we do not invent. From Raft itself, REA answers the six
questions in `CONCEPT.md`:

1. Core loop (minute to minute).
2. Drift — how the base moves, what it costs.
3. Collect — what resources, where from, cheapest way.
4. Build — what can be built, from what, what it unlocks.
5. Survive — the pressures; what ends a run; what makes another run.
6. Feel — in one sentence, what makes Raft feel like Raft.

Output: a short **`BRIEF.md`** in `claude-handoff/`, every claim traceable to Raft.
Then — and only then — translate it into space: raft → ship / station, swim →
drift, shoreline → deep space. Update `CONCEPT.md` with the translation, owner +
Claude agreeing each line.

## Step 3 — Make it DRIFT

- Free movement with momentum: thrust, coast, brake. It should feel weighty.
- One empty space, one ship, no other systems yet.
- **Playtest: does drifting feel like drifting?** If not, fix this before anything
  else. The survival pressure from REA's pass ticks while you decide where to go.

## Step 4 — Make it COLLECT

- Resources that float by / are scattered where you drift, as REA found them in Raft.
- Pick them up (no menu magic — you fly over / touch them, or however REA found it
  in Raft). Show the count plainly.
- **Playtest: does collecting feel rewarding enough to keep drifting?** If not,
  adjust the placement, not the rules.

## Step 5 — Make it BUILD

- Spend collected resources on *one* thing that helps you survive longer — the
  cheapest, clearest build from REA's Raft findings (e.g. a structure, a tool, a
  better ship part).
- The build is **seen** in the world, not just a number going up.
- **Playtest: is building satisfying, and does it help survive?** If not, we are
  back to step 3. No more features until this loop holds.

## Step 6 — Make it SURVIVE

- Add **one** pressure only — the one REA found matters most in Raft.
- A run can end. A player who survives wants another run.
- **Playtest: do people want a second run?** If yes, the loop is proven.

## After the loop — then, one feature at a time

Only after steps 3–6 play well:

- Revisit Raft's feature list (from `BRIEF.md`), one feature at a time.
- Each new feature needs its own step, its own playtest, and a `PROGRESS.md` tick.
- The owner says when to stop adding. We do not add on our own.

---

## What "done" looks like

- [ ] `DAWGZ55/spacegame` exists; first PR (this folder) merged.
- [ ] `BRIEF.md` written from REA's Raft findings.
- [ ] One ship, drifting, collecting, building — proven by playtest.
- [ ] One survival pressure. A run can end; a survivor wants another.
- [ ] `PROGRESS.md` records every decision, in order.

If the prototype does not feel right, we go back to the REA brief — we do not
paper over it with more features.
