# Audio & the Davis Engine

Designed for live performance, continuous visual respiration, and tight audio coupling.

---

## 1. Audio Ballistics & Follower (`gl/audioBallistics.mjs`)

Audio reactivity is governed by a dedicated ballistics follower module:
- **One-Pole Attack & Release Filters:** Incoming FFT/mic energy drives a continuous envelope follower rather than raw instantaneous noise:
  $$y_t = y_{t-1} + \alpha (x_t - y_{t-1})$$
  with calibrated attack and release time constants.
- **Peak Hold & Decay:** Captures percussive transient hits (e.g. kick drums) with instantaneous attack and linear falloff.
- **Silence Contract:** Silence is strictly guaranteed to be a true no-op ($\text{scaleMul} = 1.0$, $\text{alphaBoost} = 0$, $\text{glow} = 0$).
- **Response Curves:** Shapes incoming energy across linear, exponential, or s-curve profiles to match musical dynamics.

---

## 2. Heading Springs & Motion Smoothing (Spine C)

To eliminate erratic rotational snapping in responsive swarms:
- **Critically Damped Heading Integration:** Rotation tracks velocity vectors using second-order exponential springs:
  $$\Delta \theta = (\theta_{\text{target}} - \theta) \times \left(1 - e^{-\lambda \times \text{dtSec}}\right)$$
- **`motionSmoothing` Knob:** Adjusts $\lambda$ dynamically between responsive darting and cinematic, gliding turns.
- **Frame-Rate Invariance:** Heading dynamics integrate with $\text{dtSec}$, behaving identically at 30, 60, or variable refresh rates.

---

## 3. Layered Life & Organic Respiration

- **Per-Agent Phase Offsets (`seedOffset`):** Each agent derives an individual phase offset from the deterministic channel hash ($i \times 3$ on `CH.attr`). Breathing swell, wing flapping, and body scale oscillate out of lockstep, producing organic collective movement rather than mechanical unison.
- **Continuous LFO Respiration:** Background life oscillates across subtle scale and alpha modulations, keeping the canvas alive even when stationary.

---

## 4. Synthetic Biology & Bio-Drives (`engine/particles.js`)

Organisms feature simulated metabolic drives:
- **Metabolism & Fatigue:** Agents expend energy over time; hungry agents exhibit heightened cohesion pull, closing in on flock mates.
- **Dynamic Scent Field (`engine/kernel/field/scent.js`):** A $64 \times 36$ diffusion-decay grid where mold colonies deposit scent trails and navigate uphill along gradients (chemotaxis).
- **Pigment Leaking:** Adjacent organisms gradually exchange and blend colors over time.
- **Grazer Eroder Trait:** Grazers deposit and erase background color trails in the ACCUM buffer.

---

## 5. The Davis / Evolve Engine

- **Beat Arbiter:** Routes musical triggers through `PHRASE`, `EVOLVE`, or `BOTH`. Phrase serves as the loop clock; evolve gates parameter mutations.
- **Hits Setlist:** Curated favorite presets with $1–9$ number-key recall, Enter key advance, and seamless morph transitions.
- **Morph Transitions:** Smooth parametric interpolation between recipes with single-entry undo history.
