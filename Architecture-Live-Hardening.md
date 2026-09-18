# Live Hardening & the Governor

A live set can run for hours under a poisoned project, a mid-performance render error, or a frame-rate cliff. The instrument is built to survive all three without losing the operator's work.

## The governor is the curator

The old name was "performance governor." The manifesto promoted it: **every shed is a curatorial decision about what matters most.**

The governor runs on the two adversarial dynamics — the TE enforcer (measured cost, shed order, *"what can we afford?"*) vs the Davis curator (taste model, keep/pass ledger, *"what's worth keeping?"*). When the enforcer says "cut something" and the curator says "not that one," the system learns what matters. See [The Idea](Philosophy-Manifesto).

## Shed order (documented, enforced)

When FPS drops, the governor sheds in a fixed, documented order — **resolution → quality → assets → counts → motion** — the render-only cut ladder. Shed states are **reported, never silent**: the PLAY constraint readout shows what got dropped and why, and auto-recovers when headroom returns. Cuts are render-only and never touch saved data or `layoutParams`.

## Measured cost tiers

Every effect and pass declares a **cost tier** (0–3) at registration. Real GPU costs were measured in headless Chromium, and the build fails on declared-vs-measured mismatch (proven by mutation test). The governor's shed ladder reads the registry — shedding happens in the same order every time. A new control that adds GPU cost without a declared tier fails review.

## Event log & X-ray

The governor keeps a **bounded diary** of every shed/restore — timestamp, FPS window, cut, clearance — with JSON export, plus a **dev-only X-ray panel** showing the live pass chain with per-pass cost. Recording and display only; shed behavior untouched.

## Two-tier watchdog (`usePerformanceGovernor`)

- **Tier 1 — shed** (FPS < 16 sustained 2s): render-only load-shed across every visible layer. Auto-clears the instant FPS recovers.
- **Tier 2 — trip** (FPS ≈ 0 sustained, or a critical render error): hard-stops playback and Evolve. Does **not** auto-resume — manual Play/Evolve toggle required, the same one-way-trip semantics as the Escape panic key. A trip mid-export cancels any in-flight RENDER FINAL/BATCH restore, so live sliders never get stuck at FINAL density.

## Nested fail-soft

Each panel and each layer has its own error boundary, so a render error stays local to whatever broke. Only the top-level Shell boundary is `critical` — a crash there escalates to the watchdog; a per-layer crash never freezes the session.

## Panic key

`Escape` is the single panic gesture: force-pause, force-exit fullscreen, close the hotkey sheet and the first-run overlay — always, regardless of current state.

## Live-only overlays

Ambient life drift and the governor's density clamp never touch `layoutParams` — see [State Management & Store Slices](Architecture-State).
