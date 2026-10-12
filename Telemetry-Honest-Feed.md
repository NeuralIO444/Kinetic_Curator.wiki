# Telemetry & the Honest Feed

KC-1's directors are only allowed to react to things that actually happened. The record of what happened lives in one place: the activity feed, `app/src/curator/loisActivity.js` (#948/#956) — the single module that records artist-behaviour signals for LOIS, Davis and the Queen.

The feed's law is the honesty contract: **it records measurements only.** Counts, timestamps, durations, events. No derived opinions, no verdicts, no timers pretending to have one. Every director state must be driven by a real signal from this feed — if the signal doesn't exist, the state doesn't render. The module writes nothing to the store, renders nothing, and changes nothing visible; it subscribes to the existing event bus plus one passive store subscription. Wall-clock reads live here, never in the store slices.

## What it has always recorded

Keeps and passes, dwell windows (how long a seed/composition held the artist), rolls in the rolls-vs-keeps window, the export hook (seed + palette on every snapshot export), and the session's keep list. These drive the shipped LOIS states (NOD / VIBE / BURN / AWAY) and Davis states (FLOW / SEEDLING / UGLY / STUCK / BLOOM).

## The G1–G15 gap closure (2026-10-12, #1390 / #1391)

The telemetry-gap design record (`docs/research/telemetry-gap-closure-2026-10-12.md`) enumerated fifteen signals the 16-state voice records (kc-voice/1) would need; the pair of telemetry PRs closed all fifteen. Two (the export hook, G4, and dwell windows, G5) already existed and were pinned with selfchecks rather than rebuilt.

| Signal | What is recorded | Read by |
|---|---|---|
| **G1** `keptAt` | Numeric epoch-ms stamp on the favorite record at keep time, beside the existing ISO string. The sanitizer preserves real stamps and never invents or backfills one; legacy favorites load unchanged. | Cross-day keep reasoning |
| **G2** `msSinceSeed` | Age of the live seed at the moment of the keep, stamped on the favorite record. Malformed stored values stay absent rather than coercing to 0. | — |
| **G3** Recall log | Recalls carry the favorite's timestamp and the seed's age (`seedAgeMs`); for legacy time-of-day stamps the age is honestly `null`, never an estimate. | ECHO |
| **G4** Export hook | Seed + palette recorded on export. *(Pre-existing; pinned.)* | — |
| **G5** Dwell windows | Open/closed dwell windows per seed + composition. *(Pre-existing; pinned.)* | — |
| **G6** Rolls-per-keep | A live counter of artist rolls since the last keep, flushed per keep into a keep-cost list. | HUNT |
| **G7** Undo bursts | Undo bursts (3+ undos inside 10 s) logged with their size, plus param-tweak collisions — a hand on a control while a burst is hot. | EDGE |
| **G8** Heartbeat | An `activity:heartbeat` event on the bus, `{ ts, idleMs }`, every 5 s while the artist is active (inside the 5-minute AWAY window); silent when idle; the timer is cleared on stop. The one new wall-clock read is allow-listed in the clock inventory with its justification (a keep's moment is a wall-clock fact; the simulation never reads it). | AWAY / presence |
| **G9** MIDI presence | Presence only: a present flag, input names, engine state, last-message age — observed passively from the store. No control mapping; MIDI learn is #617's separate work. | Queen M11 |
| **G10** Session cadence | Session start/length plus roll counts bucketed per 5-minute window. | TIDE |
| **G11** Keep trend | Keep counts across four consecutive 5-minute windows. | WANE |
| **G12** Pass clusters | Passes are logged events, seed-tagged (`passLog`), and cluster as consecutive runs on one seed. There is no "seed-region" partition in the instrument — rolls re-press on one seed — so the seed itself is the recorded grain; the substitution is disclosed in the code, not hidden. | WEED |
| **G13** Evolve-from-kept | A flag (timestamp + seed) when an evolve starts from a kept seed. | GRAFT |
| **G14** Cast changes | Palette/cast changes recorded only while a rolled frame is live, unkept, and on the same seed. | DROWN |
| **G15** Bloom returns | Seeds that bloomed (a keep after a run of passes) are remembered by seed; landing back on one is recorded. A merely-dwelled seed does not count. | EMBER |

Passes being first-class logged events matters beyond G12: the Queen's M15 (shame relay) reads silence, and silence only means something when a pass is a recorded act rather than an absence of data.

## Who reads the feed

- **LOIS / Davis (shipped):** the four + five states above, driven by the original instruments.
- **The 16-state voice records (design only):** kc-voice/1 (`docs/research/kc-voice-1-trio-records-2026-10-12.md`) defines 16 states per voice; the G-signals are the substrate those records will read. The surfaces are not built — see [Engine Spine Roadmap §5](Engine-Spine-Roadmap).
- **Stress & bands (Phase 2):** performer activity from this feed is one of the three stress inputs (with dish pressure and rolls-since-last-keep as taste pressure).
