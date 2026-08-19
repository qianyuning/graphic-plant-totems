# Self-Contained Style Model and Measurement Baseline v1.0

This document is the complete runtime style specification. It intentionally contains no source-image link, work title, panel identifier, artist reference, or instruction to consult an original artwork. The Skill contains no original style image; generation and calibration operate only from the rules and fixed baselines below.

## One-Sentence Style Identity

Create a square, flat, frontal imaginary botanical emblem that nearly fills warm ivory paper, assembling a complete graphic pot, thick load-bearing supports, and stamp-like repeated organ modules with visible joints, limited role-based color, fine warm contour continuity, and restrained pencil-plus-screen-print wear.

## Fixed Composition Baseline

The baseline was frozen after source analysis. Do not recompute it during routine calibration.

| Measure | Frozen center | Frozen admissible range | Prompt target |
|---|---:|---:|---:|
| Subject width | 90.4% | 83.0–94.3% | 86–94% |
| Subject height | 91.6% | 87.0–95.0% | 88–95% |
| Bounding-box area | 83.0% | 73.3–89.3% | 78–89% |
| Filled foreground area | 46.1% | 31.8–58.5% | layout-dependent; do not force |
| Bounding-box fill ratio | 55.5% | derived from foreground ÷ bbox | 38–55%; wider 32–60% |

Operational margins:

- Top: 4–8%.
- Widest side: normally 3–7%.
- Bottom: 2–6%.
- Keep the complete pot bottom and every terminal organ inside the frame.
- Repair excessive whitespace by widening, lengthening, or spreading repeated modules inside the selected layout; never crop or add floating decoration.

## Shape and Silhouette Baseline

- Use one dominant plant emblem and one focal hierarchy; do not create competing objects or a scene.
- Keep the outer silhouette broad and legible at thumbnail size. Readability must come from two to five large rhythmic masses, not many natural botanical details.
- The pot is a compact secondary anchor: approximately 13–20% of frame width, 16–28% of frame height, and normally about 3–10% of foreground area.
- Preserve a stable mass hierarchy: repeated major organs form the largest area; thick support structure is secondary; pot is smaller; nodes and marks are accents.
- Allow bilateral balance, repeated parallel sweep, centered crown, radial grouping, or rounded branch cluster only through the defined construction families.
- Use flat frontal overlap only. Do not use perspective foreshortening, atmospheric depth, cast shadows, or photographic staging.

## Modular Repetition Baseline

- One organ family uses one master silhouette and one internal-mark map.
- Repeat the master with matching hole/notch/lobe/cap/fringe count and matching relative mark placement.
- Permit mirroring, rotation, and curvature changes. Keep normal scale drift within ±5%; permit up to ±8% only for an explicitly size-graded layout.
- A second master is valid only for a genuinely different organ such as flower versus leaf.
- Judge repetition at thumbnail scale: copies must read as the same stamped module before their orientation differences are noticed.
- Avoid biologically irregular leaf-by-leaf redesign, random vein maps, and uncontrolled count changes.

## Structural Geometry Baseline

- Primary stem or trunk thickness: 2.5–4.0% of frame width.
- Secondary branch or rail thickness: 1.3–2.3% of frame width.
- Organ neck or collar: visually substantial, normally at least half the secondary-branch thickness.
- Place a visible circular node, short socket, central-rib insertion, or rectangular joint at every structural transition.
- Make the primary support visibly enter the pot rim or neck; do not hide the connection in rendered soil.
- Keep branch curves smooth, few, and engineered. Forbid hairline twigs, natural branching noise, and floating parts.

## Abstraction Baseline

Translate a plant through three or four diagnostic traits rather than its full natural geometry:

- growth direction or habit;
- one repeated organ silhouette;
- one repeated diagnostic feature such as holes, deep cuts, lobes, leaflet bars, caps, bells, or fringes;
- one defining flower, fruit, bud, or tendril family when necessary.

For photo reconstruction:

- Give the written style system 60–65% decision priority and the user photo 35–40% morphology priority.
- Retain only three or four traits.
- Transform exact leaves, stems, flowers, and pot into defined modules.
- Discard source layout, exact counts, natural branch map, pot design, camera geometry, perspective, lighting, environment, hands, labels, and incidental props.
- Preserve no source placement unless the user explicitly requests composition preservation and it does not violate Style Identity.

## Color Baseline

Use three to six matte colors plus warm ivory paper. Treat organ, structure, pot, contour, and internal marks as separate roles.

Frozen chromatic foreground ranges, calculated with saturation above 12%:

| Metric | Frozen P25 | Frozen median | Frozen P75 |
|---|---:|---:|---:|
| Saturation | 31.6% | 45.6% | 73.0% |
| Lightness | 44.3% | 56.3% | 72.4% |

Role proportions and relations:

- Major-organ fill normally occupies about 44–67% of foreground, with a center near 59%; its hue and lightness define the image identity.
- Warm red/coral/orange contour, node, or connection marks recur as a small-to-medium continuity role; they need not fill every stem or dominate area.
- Structure fill may be warm, dark, cool, or related to the major organ while retaining a warm continuity mark.
- Pot normally occupies about 3–10% of foreground and serves as a counterpoint rather than automatically repeating the organ hue.
- Internal marks occupy a small area and use the clearest active contrast: ochre/yellow, blue, coral, pale cap, or dark pattern.
- Maintain broad palette capacity: near-neutral, deep green, teal, pink/coral, pale yellow, olive, and lavender are all valid major-organ families.
- Do not bind leaf geometry to green or teal. Do not bind every support to coral.

Use [color-engine.md](color-engine.md) to select a complete positive color recipe.

## Contour and Edge Baseline

- Use a fine warm contour around most major shapes, visually around 0.15–0.45% of frame width.
- Allow subtle hand-drawn contour wobble: approximately 1–3 contour widths of local deviation, never enough to deform the master silhouette.
- Keep contour weight substantially thinner than secondary supports and clearly thinner than nodes.
- Permit slight colored-edge misregistration no greater than roughly one contour width.
- Avoid vector-perfect sterile edges, heavy comic outlines, fuzzy watercolor bleeding, torn-paper edges, or collage shadows.

## Surface and Reproduction Baseline

Always use the same reproduction treatment:

- Matte opaque flat fields with no tonal modeling.
- Faint dry colored-pencil tooth inside fills; texture remains subordinate to color and shape.
- Restrained screen-print wear: small local ink-density variation and occasional slight registration drift, not large missing patches.
- Warm ivory paper remains nearly uniform; allow fine low-contrast grain but no stains, folds, torn edges, or dramatic aging.
- At thumbnail size, texture should disappear before silhouette, rhythm, color roles, or joints disappear.

Prompt-visible formulation:

> matte opaque flat shapes on uniform warm ivory paper; a fine slightly irregular warm contour; faint dry colored-pencil tooth within fills; restrained screen-print ink variation and slight edge misregistration; no gradients, cast shadows, glossy volume, watercolor bleed, collage, or photographic paper texture

## Spatial and Lighting Baseline

- Use no directional light, highlight, shading, ambient occlusion, or cast shadow.
- Show no room, ground plane, tabletop, wall, horizon, depth cue, camera blur, or lens effect.
- Allow overlaps only to explain assembly and hierarchy, not physical depth.
- Keep the plant readable as a designed symbol rather than an illustrated scene.

## Fixed Calibration Protocol

Routine calibration must not reload the original style image. Compare each generated result to this frozen baseline:

1. Measure subject width, height, bounding-box area, filled foreground area, bounding-box fill ratio, and completeness. Never use bounding-box area as a substitute for internal density.
2. Inspect one-master repetition, diagnostic-feature consistency, and normal scale drift.
3. Estimate primary and secondary structural thickness and verify every joint and pot insertion.
4. Measure chromatic HSL percentiles and dominant hue-family area from the generated output only.
5. Confirm the selected Color Recipe is visible in the largest organ field, structure, pot, and internal marks.
6. Inspect flatness, contour hierarchy, subtle texture, absence of light/depth, and source-photo abstraction.
7. Correct one causal rule at a time, with at most two retries.

The fixed numeric baseline is the sole calibration authority. Do not request or reconstruct an original style image for generation, calibration, or revision of ordinary outputs.

## Anti-Identity

- Thin natural twigs or individually redesigned leaves.
- Small centered specimen surrounded by broad unused paper.
- Source-photo composition, camera geometry, exact natural branch map, or realistic pot.
- Layout outside the defined construction families.
- Uniformly dark saturated green/teal as a habitual default.
- Realistic veins, lighting, shading, perspective, depth, gloss, watercolor, collage, environment, hands, furniture, labels, signatures, or borders.
