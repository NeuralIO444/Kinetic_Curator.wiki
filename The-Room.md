# The Room

*The ROOM codec (#1560) — the directors' room as a live, shipped system. Design docs lived in `docs/research/`; the code lives in `app/src/curator/` and `app/src/panels/directors/`. Fully shipped 2026-10-24 in four slices (PRs #1727–#1730).*

## What the Room is

LOIS, Davis, and the Queen argue about your show in the DIRECTORS panel. The Room is how that argument is carried: a codec that turns the show's state into faces and speech the room can perform — and turns what the room says back into a transcript you can read. It is not a chat box bolted onto the instrument; it rides the same honest feed as everything else, so a face never claims a state the feed can't back.

## The four slices, as shipped

**S1 — Face windows + bus transcript (PR #1727).** Each director gets a face window in the panel, and everything the room exchanges travels on a bus whose transcript is kept and readable. The room's utterances are events, not vibes: they are logged as they happen, in order.

**S2 — Generative faces (PR #1728).** The faces are generated, not drawn sprites. Davis renders in colour through a Bayer dither; LOIS renders as glyph dither (`roomDither`). Same face machinery, two materials — discrete signals in glyphs, continuous ones in colour, per the design system's oldest rule.

**S3 — The story machine (PR #1729).** Under the faces sits a small narrative engine: a relationship model between the directors, a story generator that composes the room's beats from the show's actual state, and a suspicion arc — the room can warm to a show or cool on it over time, and the arc is state, not a script.

**S4 — The lore bank (PR #1730).** A bank of lore curated offline into `lore.json` (`loreBank`), so the room's memory of the instrument's world ships as data. Cold opens — the first thing the room says when a show starts — are drawn from the bank and run through the story machine, so even the room's small talk is composed, not canned.

## Where it lives

- Engine and state: `app/src/curator/` — `directorRoom`, `roomFeed`, `roomDither`, `storyLive` / `storyState`, `loreBank` + `lore.json`, and the face generators (`mindFace`, `loisFace`).
- Panel surface: `app/src/panels/directors/RoomCodec.jsx` and `RoomFaces.jsx`.
- Hooks: `useRoomFeed`, `useMindFaces`.

## Honest state

The codec itself is **done** — all four slices merged. What remains open nearby is not Room work: the band pair's closer (#1635) still waits on five real sessions and its band-edge verdict, and MegaMind — the deferred expansion that would put a heavier model behind the same room — stays parked by ruling. The Mind trio's first live stages (spectrum summary, LOIS judging the spectrum) are a separate line; see the [Home](Home) what's-new list.
