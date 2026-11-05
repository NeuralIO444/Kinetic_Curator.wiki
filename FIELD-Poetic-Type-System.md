# FIELD — Poetic Type System

*A second field of constrained type, dealt by the Book shuffle. The poets write the words; the visuals are still the Director's. Epic #1901; S1–S4 shipped, S5 not built.*

## What it is

Beside the field of marks, the Director can arm a **field of type**: letters dealt onto the stage from a poet's deck, in that poet's form. The poem is not a caption and not a text block — since #1932, **the poem is formed by the stage's own letters**. When no type is in play, there is no poem: silence is the default state of the system, not an empty version of it.

## The four poets

Locked at four, chosen for form, not fame:

- **John Greenleaf Whittier** — held, plain lines.
- **Teijo Nakamura** — 5-7-5, concrete.
- **Amelia Rosselli** — quadro blocks.
- **William Gibson** — sparse fragments.

Letters are **baked stamps** (`typ_*`), never a live webfont: the charset is uppercase A–Z plus digits, 36 stamps. Expanding the charset is a font-ingest bake step, not a runtime font load — that ruling is final.

## How a deal works

- **Arming is genre-gated.** Type belongs to some rooms and not others: Swiss/Bauhaus looks and kanji contexts are type-native; organic, teamLab-style fields are not. Eligibility follows the look/voice/taste family, not a performer's whim.
- **Silence is the default.** A poet is armed at pick time by the Director's `choosePoet`; a null deal deals zero field stamps. A poem forms only once enough letters are on stage — the threshold is a named constant (`FIELD_POEM_MIN_STAMPS = 12`).
- **Room bias (S4, #1905).** The room's temperature — the Director's intensity scalar — biases the choice: cool rooms deal Whittier and Teijo, hot rooms deal Rosselli and Gibson. Measured on a seeded battery, not asserted.
- **Keep pressure.** When the room is holding a show it likes, keep pressure brakes the arming toward the cooler poets — without overriding a genuinely hot room.
- **The poem row.** FORM shows the current form's identity chip; KEEP holds it; HOLD passes it by; KINETIC re-deals. A spacing floor in placement keeps letters from colliding into mush.

## The stillborn gate

Before a dealt form reaches the stage, a pure gate (`gateFieldForm`) judges it on three counts — **charset** (every character has a stamp), **fit**, and **overlap** — against a legibility floor grounded in the measured deck (`FIELD_MIN_LEGIBLE_EM`). A form that fails is refused before it deals, and the refusal is banked as a `fieldGateRefusal` record. Nothing illegible reaches the stage silently; on the shipped decks, the gate refuses nothing.

## Honest state

S1–S4 are on main: decks and Director choice, the stamp path, the poem row, the poem-as-stage-material integration, room bias and the stillborn gate. **S5 — the quiet overlay / whisper channel (#1906) — is not built**; it is gated on Matt's feel check. One flag stands open for his ruling: `SLOW_DEBT_WINDOW` was moved 8 → 24 as a one-line reversible change and has not been settled.
