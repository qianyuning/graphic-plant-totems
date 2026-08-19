# Variation Library v1.0

The complete recipe is:

`layout / organ / structure / connection / pot / marks / organ-hue / lightness / structure-color / pot-color / mark-color`

Keep fixed Style Identity outside the recipe. Every output always uses the same reproduction treatment: **matte opaque flat shapes, a fine irregular warm contour, faint dry colored-pencil tooth, and restrained screen-print wear or slight misregistration, with no gradients, gloss, shadows, depth, or paper collage.**

Lock compatible user choices, select layout from plant traits, filter incompatible options, then weight the remaining choices. Prefer a recipe differing from recent outputs on at least two high-impact axes.

`layout / structure / connection / pot` form one constrained construction package. They remain explicit recipe fields for reliable assembly, but they are not independently randomized axes. The four meaningful variation levels are construction family, organ treatment, mark system, and color recipe.

## Layout Family

| ID | Layout | Construction | Best traits |
|---|---|---|---|
| LF1 | Paired axial rack | central or paired support with two or three mirrored tiers | compound leaves, paired pods, tiered foliage |
| LF2 | Centered crown | dominant upper organ with bilateral lower blades | one defining flower plus narrow leaves |
| LF3 | Three-part radial bouquet | three large organs around a thick radial fork | broad leaves or three dominant flowers |
| LF4 | One-way parallel fan | five to nine parallel curves from a side pot | long, split, narrow, trailing, comb-like organs |
| LF5 | Bilateral fountain fan | ten to fourteen mirrored drooping ribbons | dense long or compound foliage |
| LF6 | Dense tubular sweep | twelve to eighteen tubes toward an offset block | tubular, succulent, finger-like growth |
| LF7 | Branched bell cluster | six to ten repeated bells on rounded branches | flowers, pods, fruit clusters, branching vines |

Only LF1–LF7 are valid. A source photo supplies traits, never a new layout.

Layout-specific completeness geometry:

- LF4: keep the entire offset pot inside the lower-right corner with 3–5% bottom and right margins; extend the parallel fan toward the left until total subject width reaches 87–93%, while keeping every terminal organ 4–7% from the top and left edges.
- LF5: keep both fan tips 4–7% inside the side edges and cap the bounding-box area at 90%; widen by extending repeated ribbons, not by adding organs or enlarging the pot.

## Pot and Base

| ID | Form | Compatible layouts |
|---|---|---|
| P1 | small trapezoid or tapered cup | LF1–LF3 |
| P2 | tall ribbed cylinder or pedestal | LF1, LF2 |
| P3 | low grid-patterned block | LF4, LF5 |
| P4 | offset rectangular block | LF4, LF6 |
| P5 | offset tube with sparse marks | LF4, LF7 |

Keep pot width about 13–20% and height 16–28% of the frame. Use one dark opening or band and at most one mark system. Assign hue independently through CE-D so pot geometry never determines color.

## Stem System

| ID | Form | Construction |
|---|---|---|
| S1 | thick central ladder | vertical trunk with paired arms and visible nodes |
| S2 | paired loop or arch | two major supports linked or mirrored around center |
| S3 | thick radial fork | central support splitting into three to five heavy arms |
| S4 | parallel ribbon stems | five to fourteen similarly curved heavy lines from one base |
| S5 | rounded branch network | a few thick branches with explicit junctions |

Primary thickness is 2.5–4.0% of frame width; secondary thickness is 1.3–2.3%. Structure color comes from CE-C and may be warm, dark, cool, or organ-related.

## Leaf and Organ Master

| ID | Master shape | Repeatable mark logic |
|---|---|---|
| L1 | rounded double-lobed membrane | central rib plus sparse parallel curves |
| L2 | pointed oval capsule or pod | parallel hatches plus dot or seed cap |
| L3 | narrow pointed blade | central stripe or sparse side hatches |
| L4 | long curved ribbon | diagonal hatches or clean field |
| L5 | curved tube with flat cap | lengthwise lines plus contrasting cap |
| L6 | rounded bell or cup | dot cluster plus short fringe |
| F1 | broad scalloped corolla | radiating lines and sparse dots |
| F2 | round seed, fruit, or bud cap | repeated dots, rings, or paired marks |

Encode plant recognition inside the closest master as one repeated transformation: identical holes, fenestrations, edge cuts, lobes, leaflet bars, caps, fringes, bells, petals, or seed patterns.

Recommended combinations:

- LF1 with L1 or L2.
- LF2 with L3 plus F1.
- LF3 with L1 or F1.
- LF4–LF5 with L3 or L4.
- LF6 with L5.
- LF7 with L6 or F2.

Neutral combinations require clear assembly. Forbid combinations that require unique natural leaf maps.

### Repetition invariants

- Reuse one master path per organ family.
- Normally allow only mirroring, rotation, curvature, and ±5% scale drift; allow up to ±8% only when the selected layout explicitly uses a size family.
- Keep mark count, relative placement, outline thickness, and connection shape constant.
- Add a second master only for a genuinely different organ, such as flower versus leaf.

## Connection Grammar

| ID | Connection | Rule |
|---|---|---|
| C1 | circular node | place a contrasting disc where a branch leaves the main support |
| C2 | short socket | insert the organ base into a thick collar |
| C3 | central-rib insertion | continue the branch into the organ as its rib |
| C4 | rectangular joint | bridge a heavy branch to a flower or pot with a short block |
| C5 | pot insertion | insert the primary support visibly into the rim or neck; do not render soil |

Layout compatibility:

- LF1 recommends S1/S2 with C1/C2/C3.
- LF2–LF3 recommend S3 with C1/C3/C4.
- LF4–LF6 require S4 with C2/C5.
- LF7 requires S5 with C1/C2/C5.

Every recipe includes C5 pot insertion. Every adjacent part needs an explicit connection. Forbid invisible hairlines, floating organs, and natural twig systems.

## Mark System

Choose one primary and at most one secondary:

- M1 radial rays.
- M2 parallel vein or comb lines.
- M3 short diagonal hatches.
- M4 dot or seed cluster.
- M5 grid or stripes confined to a pot or high-lightness module.
- M6 contour bands.

One organ family repeats the same mark count and relative placement. Mark color comes from CE-E.

## Color Recipe

Select one option from every CE-A–CE-E axis in [color-engine.md](color-engine.md). Major-organ hue and lightness are the highest-impact dimensions. Recent-output memory changes weights toward underused valid recipes; it does not create bans.

## Completeness and Recipe Validity

- Show the complete pot bottom and all terminal organs.
- Correct a narrow subject by lengthening or spreading repeated modules inside the selected layout; never crop to create density.
- Use exactly one defined layout and map all organs into one or two true organ families.
- Include explicit structure, connection, and pot insertion plus all five Color Engine roles.
- Meet occupancy bounds and differ visibly from recent outputs through construction and/or major color state, not an accent alone.
