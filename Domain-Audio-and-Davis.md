# Audio & Davis Engine

Designed for live performance and reactive motion design.

## Audio

- **Real-time audio bands.** Low-end kicks drive positional displacement; high-frequency shimmers drive rapid scaling. Silence is a true no-op — the engine warns on missing/malformed audio and renders normally.
- **Honest permission handling.** A denied mic prompt turns `audioEnabled` back off and shows a MasterBar pill immediately — never a console-only failure.
- **Offline envelope (Mac Studio).** The audio-envelope plan (`docs` / PR #236) extracts `t`, `rms`, `flux`, `beat_phase` + beat timestamps + `tempo_bpm` offline (librosa 1.0.0, schema `kc-audio-envelope/1`) into sidecars the live app reads. Missing/malformed values resolve to zero/no-op.

## The Davis / Evolve engine

- **Beat arbiter.** A BEAT router: PHRASE / EVOLVE / BOTH. Phrase is the clock, evolve is the gate.
- **Phrase-loop modes + beat collisions.** The performance surface itself — phrase as a clock, evolve as a gate, hits as the archive. Dead controls were killed: a control that does nothing is disabled or gone.
- **Morph transitions** for seamless setlist switches. A morph pushes exactly one undo entry for the whole transition (not one per frame), and an in-flight morph is cancelled if you undo mid-transition.
- **Hits setlist.** Ordered favorites, 1–9 recall, Enter advances, morph layout A→B.
- **Continuous LFO life** keeps the stage breathing between gestures.

MIDI/OSC external control is a proposal only (#228, parked) — decided once PLAY is defined and Matt wants hands on hardware.
