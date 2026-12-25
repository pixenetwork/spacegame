# spacegame — Concept

> Written by Magnitude (local AI), 2026-12-24 — **round 2, rewritten after the owner
> added the real direction.** Round 1 (a generic brief handoff) was discarded: the
> owner stopped it before anything landed, and said we build it ourselves.
>
> Repo: **spacegame**, owner: **DAWGZ55** — brand new, first work on it, to be created
> by us. Folder: `claude-handoff/` (Claude is our AI partner on the build).

---

## The direction (owner, in chat)

> "we will use REA the oss model to reverse engineer raft
>  its a brand new repo we will be the first to work on it
>  we wont suggest we will create it ourself for him"

That is the whole brief. Everything in this folder follows from it:

1. **REA does the reading.** REA (the OSS model) reverse-engineers **Raft** — the
   survival game on Steam (`steam://rungameid/648800`, shortcut on the owner's Desktop).
   REA tells us *what Raft actually does*, not what we think it does.
2. **We do the building.** No suggestions dropped in, nothing borrowed on faith.
   Every feature in spacegame is created by us, from what REA found in Raft.
3. **It is a space version of that loop.** The original prompt named the three verbs:
   **drifting, collecting, building** — a space survival game. Raft proves the loop
   works (a floating base, gather, build, survive); spacegame moves it into space.

## One line

A space-survival game about **drifting, collecting, and building** — a ship that
floats like a raft, gathering what drifts by and building something that keeps
you alive.

## What we know (facts, from the owner)

- Friend's game. Owner / friend: **DAWGZ55**. Repo: **spacegame** — **brand new**,
  we are the **first** to work on it. It does not exist yet; we create it.
- **We create it ourselves** — no suggestions. REA analyses, we build.
- The reference is **Raft**: REA reverse-engineers it first, then we build from
  what REA finds. REA = **`rea-agents` 7.2.0** (rea.tools, by `morluto`) — CLI +
  MCP server, installed and wired into Magnitude (see PROGRESS.md).
- The loop to prove: **drift → collect → build → survive.**
- At idea stage: "only ideas, with no code or design work that I know of" — that
  stays true until the prototype in `PROTOTYPE_PLAN.md` exists.

## What REA must extract from Raft (the reverse-engineering brief)

REA does not write game code. REA answers these, from Raft itself:

1. **Core loop** — what does the player do, minute to minute? (Drift / swim / gather /
   build / survive — in what order, and what does each one *cost*?)
2. **Drift** — how does the base move? Free drift with momentum? What does drifting
   cost (time, hunger, risk)?
3. **Collect** — what resources exist, where do they come from, and what is the
   cheapest way to get each one?
4. **Build** — what can be built, from what, and what does building *unlock*?
5. **Survive** — what pressures the player (hunger, thirst, day/night, danger)?
   What ends a run, and what makes the player want another one?
6. **Feel** — movement feel, camera, controls, session length. What makes Raft
   *feel* like Raft, in one sentence?

Output of the REA pass: a short `BRIEF.md` in this folder, every claim traceable to
Raft ("Raft does X" — not "we think X would be nice"). Then — and only then — we
translate it into space: raft → ship / station, swim → drift in space, shoreline →
deep space, etc. See `PROTOTYPE_PLAN.md` step 2.

## Core loop (space version, to be confirmed by the REA pass)

```
DRIFT  ->  COLLECT  ->  BUILD  ->  SURVIVE (again, further out)
```

1. **Drift** — move through space with momentum. You do not stop instantly; you
   coast, brake, and steer. Drifting is the *risk*: time (and whatever REA finds
   is the pressure) ticks while you decide where to go.
2. **Collect** — pick up resources that float by / are scattered where you drift.
   Collecting is the *reward*: the only way to get building materials.
3. **Build** — spend what you collected on something that helps you survive longer:
   a better ship, a structure, a tool. Building is the *progress*: you leave the
   drift better than you entered it.
4. **Survive** — the loop only counts if something presses you. REA names the
   pressure from Raft; the prototype starts with **one** pressure only.

## Design pillars

1. **REA first, us second.** No feature enters spacegame until REA has shown it in
   Raft (or the owner has explicitly created it). Analysis, then creation.
2. **Drift first.** Movement feels weighty and physical before anything else. If
   thrust feels wrong, nothing else matters.
3. **Everything costs a decision.** Going for the far scrap means drifting longer.
   No free pickups on the main path.
4. **Build from what you found.** No shop, no menu magic — materials become things,
   and every build is *seen* in the world, not just a number going up.
5. **Small steps, visible.** Every build should be seen. The prototype proves the
   loop; it does not prove every feature in Raft.

## Tone & feel

Quiet, cold, and hopeful. Big empty space, small ship, a few bright things worth
picking up, and the satisfaction of making something permanent out of loose scrap.
No loud action until the loop works.

## Scope guardrails

- This handoff is **documentation only**. No code, no art, no engine choice yet.
- The prototype is deliberately tiny: one ship, drifting, collecting, building.
  If it is not fun at that size, bigger features will not save it.
- Anything beyond the prototype (combat, planets, multiplayer, story) is **out of
  scope until the owner says otherwise** — and REA's Raft findings come first.
- **We do not suggest.** If REA did not find it in Raft and the owner did not create
  it, it is not in the game.
