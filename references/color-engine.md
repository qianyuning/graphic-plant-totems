# Role-Based Color Engine v1.0

Select color after geometry. The engine preserves series identity through role relationships while allowing the major organ—the largest colored area—to change across images.

## Evidence targets

- Three to six matte colors plus warm ivory paper.
- Chromatic saturation: P25 about 32%, median about 46%, P75 about 73%.
- Chromatic lightness: P25 about 44%, median about 56%, P75 about 72%.
- Major-organ area: roughly 44–67% of foreground.
- Warm contour/node marks recur across the series but are not required to be the largest fill.

## CE-A — Major-organ hue

| ID | Family | Typical H | Weight | Lightness compatibility |
|---|---|---:|---:|---|
| A1 | deep green | 120–155° | 1 | deep, middle, layered |
| A2 | teal | 165–195° | 2 | middle, layered |
| A3 | pink/coral | 5–22° or 335–355° | 2 | middle, high, layered |
| A4 | pale yellow | 38–58° | 1 | high, layered |
| A5 | olive | 58–92° | 1 | middle, layered |
| A6 | lavender | 270–300° | 1 | middle, high, layered |
| A7 | near-neutral cream/gray-brown | low chroma | 1 | high, layered |

Weights reproduce evidence frequency, but recent-output diversity may temporarily increase underused valid options. Do not choose hue from real plant color by default.

## CE-B — Major-organ lightness

| ID | Profile | Visible target | Weight |
|---|---|---|---:|
| B1 | deep | dominant fill L 20–35% | 1 |
| B2 | middle | dominant fill L 40–60% | 2 |
| B3 | high | dominant fill L 65–83% | 2 |
| B4 | layered | repeat a consistent two-level fill or inset across all modules | 1 |

High-lightness pale yellow or near-neutral modules need a warm contour and darker internal mark for legibility. Deep states need a lighter mark or cap so the image does not collapse into one dark mass.

## CE-C — Structure relationship

| ID | Relationship | Renderable instruction | Weight |
|---|---|---|---:|
| C1 | warm structure + warm nodes | coral/orange-red stem fill and related junction discs | 5 |
| C2 | dark structure + warm nodes | black-brown or deep green support with coral junctions | 2 |
| C3 | cool structure + warm nodes | blue/teal support with coral junctions or contour | 1 |
| C4 | organ-related structure + warm contour | support uses an adjacent/darker organ hue while coral contour preserves continuity | 1 |

This axis prevents the evidence frequency of warm stems from becoming an absolute rule.

## CE-D — Pot counterpoint

| ID | Role | Families | Weight |
|---|---|---|---:|
| D1 | cool | cobalt, dusty blue, blue-violet | 2 |
| D2 | warm | coral, terracotta, dusty orange | 2 |
| D3 | green/olive | muted green, olive, yellow-green | 4 |
| D4 | dark neutral | black-brown, charcoal | 1 |

Prefer a pot hue that differs from the major organ in hue, lightness, or both. Pot pattern color may echo the contour or mark role.

## CE-E — Internal-mark role

| ID | Role | Best use | Weight |
|---|---|---|---:|
| E1 | ochre rhythm | dots, hatches, seed rows | 3 |
| E2 | pale caps | dark/middle tubes, pods, tips | 2 |
| E3 | blue tips | warm, yellow, olive, or neutral organs | 1 |
| E4 | coral linework | cool, green, lavender, or neutral organs | 3 |
| E5 | dark grid/stripe | high-lightness organ or pot fields | 1 |

Choose for visible contrast and repeat the same mark count/placement across copies. Do not introduce an unrelated sixth accent when an active recipe color can serve the role.

## Selection and inspection

1. Select CE-A and CE-B first; these determine the image's main color identity.
2. Select CE-C to preserve warm linear continuity without forcing every stem to coral.
3. Select CE-D as a small counterpoint and CE-E for local contrast.
4. Compile the five roles in visible language and return their IDs.
5. Compare the rendered major-organ hue/lightness, pot counterpoint, and marks to the recipe.
6. Across recent outputs, reweight toward underused valid A/B combinations; do not enforce diversity through negative batch rules.

Do not accept a render whose visible largest organ field contradicts CE-A/CE-B, even if minor accents match the recipe.
