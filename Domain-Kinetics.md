# Kinetics — the animation-systems glossary

**Kinetics** is an umbrella name (Matt's pick, 2026-09-22) for six subsystem nouns that describe every piece of motion in the live loop. Use them verbatim in issue titles, PR titles, and conversation — "the jitter thing" becomes "LIFE drift" and everyone means the same file. The canonical source is [`docs/KINETICS.md`](https://github.com/NeuralIO444/Kinetic_Curator/blob/main/docs/KINETICS.md), with a per-system design brief under [`docs/kinetics/`](https://github.com/NeuralIO444/Kinetic_Curator/tree/main/docs/kinetics) (contract, testable invariants, failure modes, blast radius, guardrail specs).

This pass was primarily an audit and naming exercise, not new code — but it surfaced a real batch of bugs (issues #450–#458), all fixed the same window. See [Engine Spine Roadmap §4](Engine-Spine-Roadmap#4-second-wave-the-kinetics-design-pass-2026-0922-23) for the fix writeups.

---

## Quick reference

| System | Means | Primary files |
|---|---|---|
| **CLOCK** | What time it is — every other system reads it | `liveLoop.mjs`, `audioBallistics.mjs`, `phraseTick`, `beatArbiter`, `useBeatDecay` |
| **LIFE** | Autonomous ambient animation (runs with zero input) | `liveLoop` LFO, `liveResolve.mjs` drift, `particles.js` oscillators, `bioDrives` |
| **DYNAMICS** | Forces & springs — response physics | `particles.js`, springs in `liveLoop`, `contacts`, `behave` |
| **FIELDS** | Spatial-structure motion reads | `noise.js`, `liveResolve.mjs` warp, `kernel/field/`, `placement.js` |
| **TRACKS** | Self-feedback patches — motion driving its own look | `trackGraph.js`, `feedLive.js` |
| **TRANSITIONS** | Event tweens — animation that only fires on events | `itemMorph.mjs`, `paletteMix.mjs`, `useVoiceMixDriver` |

Two neighbors sit just outside the six: **TRAILS** (the ACCUM render buffer — fade/echo/glow/FLOW) and the **GOVERNOR** (cost-tier sheds + watchdog freeze), which are the *anti*-animation systems — they decide what motion the frame can afford, not how it moves.

---

## CLOCK — what time it is

Infrastructure, not feel: the dt clock (Spine A) clamps per-frame delta into `loopTimeMs`, keeping motion character stable at any FPS; the loop-life clock (`loopLifeT`, Spine C) is GL-loop-owned; the audio clock turns beat pulses into attack/release envelopes (`useBeatDecay`, `phraseTick`, `beatArbiter`); Evolve's timer fires discrete re-seed events on TIME/BEAT/PHRASE sources. The only feel decision anywhere in CLOCK is the dt clamp itself.

## LIFE — autonomous ambient animation

The "it's alive with nobody touching it" layer, and the one system with a known weak point.

- **Life LFO** — three incommensurate sines (0.55@0.73 + 0.30@1.19 + 0.15@0.29) on the GL loop clock. Quasi-periodic, acceptable for breath-class motion.
- **Life drift** (`applyLifeDrift` in `liveResolve.mjs`) — jitter, displacement, and noiseSpeed each ride `base + sin(t·k + φ) × mag × depth`, but with **three single fixed-frequency sines** (0.7 / 0.45 / 0.3). Jitter repeats every ~18s exactly — it reads as a metronome, not weather. This is the pass's headline finding (Matt's 2026-09-22 feel call). A fix is proposed — seeded fBm time channels reusing the per-project `worldNoise` that already exists, zero new noise machinery — but it's gated behind the Night Migration 30/60fps embargo sign-off (see `docs/EMBARGO.md`).
- **Per-agent oscillators** — breath swell and wing flap use per-agent phase offset + energy scaling, which reads organic even though the underlying function is a sine; a designed rhythm, not the drift problem.
- **Audio ballistics** and **bio-drives** (#287) are shaped responses, not formulas — healthy by the same audit.

## DYNAMICS — forces & springs

Response physics: state evolves from force accumulation, nothing is scripted. The swarm integrator (`particles.js`) accumulates WIND, curl wind (`noise.curl2`, shared weather across tracks per Spine F), graze, contact avoidance, behave-set forces, scent-follow, and the pointer attractor into velocity and position with damping. Springs — heading, breath scale/rotation (Spine C), and the slider springs every parameter move rides (`smoothedLayoutParams`, Spine E) — are correctly-chosen tools, not formulas standing in for them.

## FIELDS — spatial structure motion reads

The genuinely organic half: seeded simplex 3D + fBm (Kernel K1, #59) evaluated over *space*. Displacement warp evolves `worldNoise.fBm3D(x, y, t, 3)` in time; placement noise perturbs every placed point; scent/FIELD density diffuses and advects in `kernel/field/`; curl (`noise.curl2`) feeds DYNAMICS' wind. One caveat: **FLOW** (#284, `accumulationFlow`) re-advects the ACCUM trail buffer through a *separate*, static, seedless GPU value-noise field in `accum.mjs` — it does not read the shared `worldNoise` instance despite the UI copy calling it "curl-advects." Treat that as shorthand, not lineage. The gap LIFE is missing — noise over *time* rather than space — is exactly what FIELDS already has for space.

## TRACKS — self-feedback patches

Motion measuring itself and feeding back, no oscillators or external clock involved: MOD (`applyMod`) reads a track's own `motionMetrics` (agitation/speed) into glow/fade/displace knobs on a target; FEED delay-buffers a source's positions one frame back as a gentle, capped-hop flow field; FIELD (the track type, distinct from the FIELDS system above) applies inverse-square point forces between tracks. All three route through stable layer ids as of #457 — see [Layout & Accumulation §2](Domain-Layout#2-physical-inter-track-patching-glliveresolvemjs).

## TRANSITIONS — event tweens

Animation that fires only on an event, then settles: itemMorph (`engine/kernel/itemMorph.mjs`, #419) plans a once-off per-item position/scale/rotation/color tween for every chip-triggered change; Voice MIX crossfades layout params to t=1; `paletteMix.mjs`'s cut/start/mix state machine backs the Spine-E pixel dissolve, now scoped to manual voice-MIX scrubbing only; preset steppers and float-count spawn/death fades round out the set. Periodicity here is by design, not the LIFE drift problem — except for one now-fixed seam: itemMorph's landing frame used to flip from blend-order to raw resolver order in one frame, a visible z-fight at the end of every chip change (#444, fixed as #464 — see [Layout & Accumulation §3](Domain-Layout#3-chip-transitions-item-level-morph-superseded-spine-es-pixel-dissolve)).

---

## Conventions

1. **Prefix rule** — animation issues and PRs open their title with the system name: `LIFE: drift reads mechanical — swap sines for fBm time channels`, `TRANSITIONS: landing frame re-orders items (#444)`.
2. **`liveResolve.mjs` is the frame orchestrator** (and a one-writer file). It currently also *contains* LIFE's drift, FIELDS' noise instance, TRACKS' knob application, and the TRANSITIONS state machine — a proposed extraction target, not yet ordered, would thin it to a pipeline: `read CLOCK → LIFE.ambient → FIELDS.worldNoise → TRACKS.knobs → TRANSITIONS.morph → items`, each arrow its own import with its own selfcheck, extracted behavior-preserving (golden hashes + parity byte-identical, one PR per writer).

## Guardrails — decided (Matt, 2026-09-23)

Three tiers, all approved:

- **A · Assertions** — the per-brief selfcheck proposals: order-at-landing, resolver-time monotonicity, hop ≤ 4px, knob ranges, determinism goldens, freeze matrix, phase continuity, index identity, one-replan invariant, clock-domain table.
- **B · Runtime tripwires, existing infra only** — physics finite-throw surfaces as a labeled `renderFault` pill, NaN hardening at knob-application sites, `diagnosticsLog.record` notes. (`governorEventLog` is explicitly *not* a general log — it throws on non-shed event types, so it isn't reused for this.)
- **C · ORDER-CONTRACT tripwire** — a proposed generic z-fight diagnoser in `buildSceneContract`: flag any one-frame same-set item reorder via throttled `renderFault.noteExternalFault`. Aimed at the whole bug class #444/#451/#457 share, not just one instance of it.

Findings from this design pass: **#450–#458**, alongside the already-open #444, #441, #438, #422.
