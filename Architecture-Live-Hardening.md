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

## 4. Documented Load Shedding Ladder

When sustained frame rates drop below performance thresholds, the governor sheds load in a strict, documented sequence:

$$\text{Resolution} \longrightarrow \text{Quality} \longrightarrow \text{Asset Thinning} \longrightarrow \text{Count Clamp} \longrightarrow \text{Slow Render} \longrightarrow \text{Hold}$$

- **Resolution:** Drops render buffer resolution multiplier.
- **Quality:** Reduces particle caps and turns off expensive visual features (e.g. mirrors).
- **Asset Thinning:** Sheds heaviest asset variants from pools.
- **Count Clamp:** Clamps maximum active particle and placement counts.
- **Auto-Restoration:** As soon as frame times recover, the governor automatically climbs back up the ladder, restoring full visual fidelity.
- **Event Log:** Every shed and restore is recorded with exact timestamps, FPS windows, and clearance reasons.

---

## 5. Fail-Soft Architecture & Panic Key

- **Two-Tier Watchdog (`usePerformanceGovernor`):**
  - **Tier 1 (Shed):** Sustained low FPS (< 16 FPS for 2s) triggers render-only shedding.
  - **Tier 2 (Trip):** Critical render stall hard-pauses playback and Evolve, requiring manual operator resume.
- **Nested Error Boundaries:** Each UI panel and canvas layer is isolated within its own error boundary. A failure in one layer never crashes the entire shell.
- **Panic Key (`Escape`):** Universally forces playback pause, exits fullscreen, and dismisses all dialogs and overlays.
