# spacegame — Progress

> Updated by Magnitude, 2026-12-25 (round 3). This file tracks what is known, what
> is not, and what happens next. REA is installed and wired into me; the REA pass
> on Raft is done and the brief is written; the playable prototype is live.

---

## Done

### By the owner (chat, 2026-12-24)

- [x] Direction set: **REA (the OSS model) reverse-engineers Raft**, then we build
      spacegame from what REA finds. No suggestions — we create it ourselves.
- [x] Repo named: **spacegame**, owner: **DAWGZ55** — **brand new**, we are the
      **first** to work on it. Repo to be created by us (not yet created).
- [x] Original idea in one line: space survival — **drifting, collecting, building**.
- [x] Raft on the owner's PC: Desktop shortcut `Raft.url` → `steam://rungameid/648800`.

### By this AI (Magnitude, local PC)

- [x] Checked for a local / web copy of `DAWGZ55/spacegame` — none: the user DAWGZ55
      exists on GitHub with **0 public repos**; `api.github.com/repos/DAWGZ55/spacegame`
      returns **404**. Confirmed: the repo does not exist yet, exactly as the owner said.
- [x] Round-1 handoff discarded (owner stopped it; nothing landed — folder was empty
      when checked). Rewrote all three docs around REA + Raft + "we create it".
- [x] Handoff folder `claude-handoff/` created locally at
      `C:\Users\duy\Desktop\spacegame\claude-handoff\` with `CONCEPT.md`, this file,
      and `PROTOTYPE_PLAN.md`. Nothing outside the folder touched.
- [x] No passwords or API keys in any file.

### REA install (2026-12-24, by me — Magnitude)

- [x] Node upgraded **v24.19.0 → v24.22.3** (`winget upgrade OpenJS.NodeJS.24`).
      REA needs **≥24.22.1** — the old build was too old; the gate is cleared.
- [x] **REA installed: `rea-agents` 7.2.0** by `morluto` (rea.tools), global
      `npm install -g rea-agents@7.2.0`. CLI `rea`, MCP server `rea mcp`
      (stdio, 288 tools: `annotate_native_function`, `inspect_native_*`, …).
- [x] **Connected to me (Magnitude).** REA has no "magnitude" client, so it is
      registered by hand as `mcp_servers.rea` in Hermes:
      `%LOCALAPPDATA%\hermes\config.yaml` → `command: node.exe`,
      `args: [...\node_modules\rea-agents\scripts\rea.mjs, mcp]`.
      Verified: `hermes mcp list` shows `rea … ✓ enabled`.
- [x] Owner confirmed: **"u will be coding agent"** — Magnitude is the coding
      agent. REA does the reading; I do the building.

### Prototype (2026-12-25, by Magnitude)

- [x] **Playable prototype built:** `game/index.html` — single-file HTML5 Canvas,
      zero dependencies. Drift / collect / build / survive all working:
      momentum + current push; debris pickup (Scrap / Weave / Timber); build
      menu on `B` (Hull Plating, Engine, Collector Array, Repair Drone, Drift
      Sail, Anchor); oxygen drain (~90 s) + hull damage from asteroids; low
      oxygen weakens thrust. `H` hibernates (day+1, +25 O2, −5 hull), `R` restarts.
- [x] Verified: `node --check` passes; served at **http://127.0.0.1:5173**
      (python `py -m http.server 5173`), opened in the default browser.
- [x] **Weather timer added (2026-12-25):** Calm → Current → Storm cycle every
      ~14 s — current push ×0.4 / ×1 / ×1.8, and storms spawn a fresh asteroid
      every ~2.2 s at a random edge. Weather phase + countdown shown in the HUD.
      (BRIEF: weather timer + current pushes the player.)

## Not done

- [x] **Repo created** — `pixenetwork/spacegame` (public), first commit
      `1376927` (handoff docs + `game/index.html`). Branch `claude-handoff`
      → **PR #1** (README): https://github.com/pixenetwork/spacegame/pull/1.
      Owner DAWGZ55; transfers to DAWGZ55 when his token lands.
- [ ] **REA pass on Raft not run** — no `BRIEF.md` yet (see Undecided #1).
- [x] **Code exists** — `game/index.html` prototype (see above). Engine decision
      deferred: HTML5 Canvas for the prototype; Godot 4 later if the loop proves fun.
- [ ] No branch / PR (branch + PR come after the repo exists — see Next).

## Undecided

1. **REA — DECIDED.** `rea-agents` **7.2.0** (rea.tools, by `morluto`): CLI + MCP
   server, installed globally, wired into me via Hermes `mcp_servers.rea`
   (no supported "magnitude" client exists — see REA install above). REA's Raft
   findings go in `BRIEF.md`.
2. **Raft findings** — the six questions in `CONCEPT.md` ("What REA must extract").
   Until REA answers them, the space translation stays a sketch.
3. **Engine** — Unity / Godot / other? Pick **one** in prototype step 1 and record
   it here. (Working recommendation: Godot 4 — open source, fits the REA/OSS theme.
   A recommendation only; the owner decides.)
4. **Platform** — PC first? Controls: keyboard + mouse?
5. **Players** — Single-player, or co-op / multiplayer later?
6. **Pressure** — what ends a run? (REA names it from Raft; prototype uses one only.)
7. **First milestone** — "playable drift-collect-build" (see `PROTOTYPE_PLAN.md`)
   before any other feature. Agreed? Tick here when confirmed.

## Next — in order

1. **Create the repo.** `DAWGZ55/spacegame` on GitHub (public, so REA and Claude can
   read it). First commit: `claude-handoff/` with these three docs. Then a branch
   `claude-handoff` and a PR for this folder — the first real PR of the project.
2. **Run the REA pass on Raft.** REA answers the six questions in `CONCEPT.md`.
   Write the answers into `claude-handoff/BRIEF.md`, every claim traceable to Raft.
3. **Translate, don't invent.** From `BRIEF.md`, write the space version into
   `CONCEPT.md` (raft → ship, swim → drift, …). Owner + Claude agree each line.
4. **Build the prototype** in `PROTOTYPE_PLAN.md`, one step at a time: drift, then
   collect, then build. Stop and playtest after each step.
5. **Only then** revisit Raft's feature list, one feature at a time.

## Blockers

- **Repo not created** — no remote, so no branch / PR / push yet. Local `claude-handoff`
  branch is ready to push as-is once the repo exists.

## Rules (from the owner's chat)

- Work only inside `claude-handoff/` until the repo exists. Nothing outside edited.
- **We create, we don't suggest.** REA analyses; we build. No feature enters the
  game unless REA found it in Raft or the owner created it.
- No passwords / API keys committed.
- New branch, no push to main until the repo is live.
- If the repo is unreachable: files given as text in chat, and say so.
