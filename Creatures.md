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

## Assembled creatures (Oct–Nov 2026, #1848)

The direction changed: creatures are no longer only drawn by the skeleton system — they are **assembled**. KC-1 is an instrument, not a content library, so the WetLab builds creature records from basic asset shapes:

- **The assembler (#1929)** — pick a shape, mark its ATTACH points (tap cycles plain → H → L → gone; H = head, L = limbs), and the shape becomes a creature record with a genome: FORM / LOOK / VOICE / MATERIAL / DRIVE.
- **Citizens, not stickers (#1933)** — assembled creatures enter stages through the normal asset path, as pool tiles, and dress for the room: a stage running a different Look/Voice overrides the creature's own.
- **The rig (#1937)** — invisible bones under the body; parts are dealt from the stage's own pool, and Lois's gait walks it. Lois's and Davis's live moods reach the rig (#1952).
- **Breeding (#1939)** — parents are creatures or asset+Look+Voice assemblies only; a whole stage is never a parent. Discrete genes are inherited whole, never averaged; mutation runs at ~1 gene in 8, a named constant.
- **Lineage on stage (#1948)** — kin resemble each other and breathe together: the lineage shimmer makes family visible in the picture, not just in a panel.

## The Beast (#1863)

A Strandbeest lives in the same system: Theo Jansen's linkage, measured as genes. The linkage solver shipped first (#1888), then the drawn beast — stamp-rendered, walking in place (#1913). The linkage became a creature rig (#1961), and **ASSEMBLE A BEAST** in the WetLab turns a beast into a pool tile like any other creature (#1963). It **roams** the dish by its own stance — pause, turn, straight, integrated as arcs, a pure function of the seed (#1964) — and its **signature curve**, the foot's one closed path per crank turn, is the family-resemblance readout: kin, cousin, or stranger by Fréchet distance (#1965).

## Honest state

The skeleton system is **complete as specified**: S1–S8, MVP slices 1–4, citizen spawn, the finishing pass, and the ALife set (#1734–#1738) are all merged. The assembled-creature epic (#1848) has likewise shipped end to end — assembler, pool tiles, rig, breeding, lineage — and the Beast walks and roams. What is *not* claimed: the Beast's S4 feel verdict is Matt's to call (#1867 stays open for his eyes), and S5's dish writing — the roaming beast's feet writing a fading trace — is not built yet (#1868). The band pair's verdict, open when this page was last written, has since been settled on session evidence: Relax 0.28 kept, Tighten retuned to 0.52, #1635 closed.
