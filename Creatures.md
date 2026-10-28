# Creatures

*The skeleton creature system — one seeded, mirrored skeleton that draws every creature in the instrument. Spec: `docs/design/creatures-spec.md` in the repo. Engine: `app/src/engine/creature*.js` and the dish modules beside them.*

## One skeleton, four body plans

Creatures are not four separate drawings. A single seeded skeleton system — mirrored by construction, assembled from many layered parts, finished with engraving — draws all four types:

1. **The moth** — the field-formed line: layered wings and body from the part pool.
2. **Robots** — angles limited to 0° / 45° / 90° detents; the machine in the family.
3. **L-system growths** — bodies that are literally grown by the grammar, born on screen.
4. **The glitch** — an asset-formed body whose material corrupts as its band response.

Slime is deliberately **not** a type: it is a substance — a wearable material, and the body language of the dish family. The visual bar is Haeckel density: dozens of layered, textured parts, symmetry as construction, ornamental weight. The old three-flat-asset moth is the floor, not the target.

## How a creature is made

**Skeleton first (S1–S8, PRs #1657–#1662).** Spine × wing-chain × ornament plans (4×4×4) over a seeded part pool and colour pool; the engraving finish, band poses (open · neutral · withered · Relax flourish), the robot detents, the L-system type, and the glitch all landed as slices of the one system.

**The artist designates; the dish decides (Creature MVP #1634, PRs #1688–#1691).**

- **H/L markers.** In the Wet Lab attach editor, head and limb points are artist-designated: tap cycles a point plain → H → L → gone. One H per asset — promoting a point demotes any other. Markers are data first (slice 1), the editor second.
- **Dish body.** The dish-contact line grows its body where the field touches the dish; slime debuts here, as the body's material.
- **Limb growth.** Whether and how much a limb grows is decided by dish pressure at the marked point — the marker says *where*, the dish says *how much*.
- **Band material reaction.** The band leads with material: under Tighten the body starves and withers; under Relax it flourishes. The pose set carries the same story.

**Citizens, not exhibits (#1694).** Creatures spawn through the normal asset path — a creature is a citizen of the same pool as every other mark, dealt and placed like one. A finishing look pass (#1723) closed the engraving seams and layered the part art.

## ALife underneath (PR #1757)

The loot landed as engine, beneath the drawings:

- **Bounds** — creatures respect a bounded world.
- **Facing** — dot-product facing (#1732), with reflection (#1731) beside it.
- **Genome, chemistry, drives** — `creatureGenome`, `creatureChem`: heredity and a drive economy under the behaviour.
- **Dreaming / consolidation** — `creatureDream`: offline consolidation, the terrarium's sleep.
- **Policy** — `creaturePolicy`: drive-reduction choices, learned from what the room keeps.

## Honest state

The creature system is **complete as specified**: skeleton S1–S8, MVP slices 1–4, citizen spawn, and the finishing pass are all merged, and the ALife set (#1734–#1738) is in the engine. What is *not* claimed: the band pair's final verdict — #1635 still waits on five real play sessions and the 0.28 / 0.72 edge call, collectible from normal play. The evidence tooling for that verdict landed separately (#1758).
