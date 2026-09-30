# Live Hardening, Governor & Tape Budget

Kinetic Curator is engineered to withstand long live performances without dropped frames, memory exhaustion, or visual interruptions.

---

## 1. The Governor as Curator

The governor is not a passive crash-protection fallback; it is a **curatorial agent**:
- Operates under two adversarial dynamics:
  - **The Teenage Engineering Enforcer:** *"What can we afford?"* Tracks hardware load, enforces strict frame-rate budgets, and triggers systematic shedding.
  - **The Davis Curator:** *"What is worth keeping?"* Preserves essential visual characteristics and expressive identity during pressure.
- **Render-Only Cuts:** Governor sheds never touch the underlying project document, user recipes, or store parameters.

---

## 2. Tape Pre-Flight & Track Caps (#342 / PR #383)

To prevent visual overcommitment before it occurs:
- **Strict Caps:**
  - Content Tracks: **Max 4** (`MAX_CONTENT_TRACKS = 4`)
  - FX Layers: **Max 4** (`MAX_FX_LAYERS = 4`)
- **Tape Pre-Flight Verification:** When an operator attempts to arm or add a new track, the tape pre-flight evaluator computes the projected GPU frame cost. If existing load is already at or above 100% of the 60 Hz budget (16.6ms), the engine declares `TAPE FULL` and refuses the addition rather than degrading the live set.

---

## 3. Present During Bake (Spine B)

Clicking a palette chip, flagship voice, or new asset combination must never freeze the stage:
- **Missing Cell Fallback:** If a texture atlas cell (`comboKey`) is currently baking in the background, `renderer.mjs` skips the missing cell without throwing.
- **Continuous Presentation:** The live loop maintains animation, simulation, and presentation of all valid cells instead of returning `buildFrame === null` for a full second.
- Once the background worker completes atlas generation, newly minted cells appear seamlessly.

---

## 4. The Showrunner's cut list — order is the contract

The governor's shed order is owned by `app/src/hooks/governorCuts.js`. One step per sustain + cooldown cycle; the cheapest cosmetic cut goes first, pixels drop before anything visible is cut:

| # | Cut | What it does | Recovery |
|---|---|---|---|
| 0 | Edge AA off (FXAA) | Cosmetic — the cheapest thing to lose. First shed, last restored (#740) | Auto |
| 1 | Resolution scaling | `renderScale` 1 → 0.75 → 0.5 → 0.33 | Auto |
| 2 | Quality tier step | HIGH → BALANCED → PERF | Auto |
| 3 | Mirror/gloss/ACCUM shed | The existing `perfTier1` path | Auto |
| 4 | Asset thinning | Drop highest-`costScore` assets first | Auto |
| 5 | Count clamp | Render-only count clamp below the PERF floor | Auto |
| 6 | Freeze motion | `slowRender` — Evolve/LFO/ACCUM/swarm paused | Auto |
| 7 | Hard stop | Watchdog trip — manual resume | Manual |

- **One performer-facing knob: FULL / SHOW / LEAN** (`BudgetKnob.jsx`). It replaces the old AUTO ON/OFF boolean with a chosen ceiling. The governor may shed *downward* from the ceiling when frames demand it and restores back up to it — the ceiling itself is never auto-cleared. A manual quality choice always wins over a governor shed claim.
- **RENDER FINAL is uncapped.** `RENDER FINAL · UNCAPPED` bypasses every cut via `FINAL_CAPS` — finals never render a shed frame.
- **Governor state never serializes.** `renderScale`, `assetThin`, `frameLock`, `perfTier1`, `slowRender`, `perfClampOverride`, `stageTimings`, `costScore` — none of it lands in project JSON.
- **Event log.** Every shed and restore is recorded with timestamps, FPS windows, and clearance reasons; one honest readout lives in the MasterBar (the tape counter) and an in-panel expansion is slated for PLAY.

**The governor's name is Showrunner** (`docs/SHOWRUNNER.md`) — the realtime performance authority. Same machinery, honest name: a stalled instrument is failure; a simpler live frame is not.

---

## 5. Fail-Soft Architecture & Panic Key

- **Two-Tier Watchdog (`usePerformanceGovernor`):**
  - **Tier 1 (Shed):** Sustained low FPS (< 16 FPS for 2s) triggers render-only shedding.
  - **Tier 2 (Trip):** Critical render stall hard-pauses playback and Evolve, requiring manual operator resume.
- **Nested Error Boundaries:** Each UI panel and canvas layer is isolated within its own error boundary. A failure in one layer never crashes the entire shell.
- **Panic Key (`Escape`):** Universally forces playback pause, exits fullscreen, and dismisses all dialogs and overlays.
