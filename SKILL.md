---
name: graphic-plant-totems
description: Generate a complete square graphic plant totem and its actual ImageGen prompt from a concrete plant name, observable plant behavior, or user-supplied plant photo. Create frontal emblem-like botanicals from repeated organ modules, robust visible joints, geometric pots, bold counter-colors, warm ivory paper, dry-pencil tooth, and restrained print variation. Use Abstract Mode by default for strong modular reconstruction, or Concrete Mode only when explicitly requested for greater botanical fidelity. Use for requests such as 植物插画, 植物图腾, 图形化植物, 抽象植物插画, 具象植物插画, graphic plant totem, folk-modern botanical, plant portrait, or turning a plant photo into a stylized illustration. Do not use for emotion-only themes, non-plant subjects, naturalistic botanical rendering, or requests to reproduce a particular artist's work.
---

# Graphic Plant Totems

Turn a concrete plant identity or user plant photo into one finished 1:1 graphic plant totem: a frontal, emblem-like botanical construction with repeated organs, bold structural rhythm, geometric containment, counter-colored details, and tactile dry-print character. Diagnose the plant, select a mode, choose a valid recipe, compile the actual prompt, generate, inspect, and save the accepted image.

## First Steps

1. Confirm that the input names an identifiable plant or includes a plant photo. Ask for one only when neither is present.
2. Select the mode before writing the prompt:
   - **Abstract Mode — default:** strongly reconstruct anatomy as repeated graphic modules. Read [style-model.md](references/style-model.md), [variation-library.md](references/variation-library.md), and [color-engine.md](references/color-engine.md).
   - **Concrete Mode — explicit opt-in:** preserve more diagnostic anatomy and native growth while retaining the same constructed print identity. Activate only for `具象模式`, `Concrete Mode`, or an unmistakable request for greater botanical fidelity. Read [concrete-mode.md](references/concrete-mode.md), [variation-library.md](references/variation-library.md), and [color-engine.md](references/color-engine.md).
3. Treat a supplied image as morphology reference, not as a scene to edit. Pass only the user's plant photo to ImageGen. Never request or attach an original style image.
4. Skip image generation only when the user explicitly asks for a prompt-only result.

## Mode Contracts

### Abstract Mode

- Use the written style system at 100% for name input.
- For photo input, give the written style system 60–65% decision priority and the photo 35–40% morphology priority.
- Retain three or four recognition-critical traits, then map them into one LF1–LF7 construction family, one master per organ family, explicit joints, and one geometric pot.
- Allow mirror, rotation, curvature, and normally no more than ±5% scale drift among repeated organs.
- Follow the Abstract composition, structure, density, surface, and Anti-Identity gates in [style-model.md](references/style-model.md).

### Concrete Mode

- Apply separate visual authority by domain: anatomy 70% plant / 30% system; construction 55–60% native habit / 40–45% system; color 50% botanical anchor / 50% Color Engine; surface 100% system.
- Use one primary organ master and, only when anatomy or growth stage requires it, one secondary master.
- Preserve recognizable diagnostic anatomy and growth direction while regularizing them through a compatible LF scaffold, robust supports, explicit joints, and a geometric pot.
- Follow the full compiler and numeric gate in [concrete-mode.md](references/concrete-mode.md).

Never silently switch modes. Apply only the selected mode's rules.

## Variation Engine

Use [variation-library.md](references/variation-library.md) as the sole construction and organ vocabulary. Use [color-engine.md](references/color-engine.md) as the sole color-selection system.

Record one complete recipe before prompt compilation:

- **Abstract:** `layout / organ / structure / connection / pot / marks / organ hue / lightness / structure color / pot color / mark color`
- **Concrete:** `native habit / LF scaffold / organ master(s) / diagnostic anatomy / structure / connection / geometric pot / marks / botanical anchor / style hue / structure color / pot color`

Select layout from plant traits, filter incompatible construction combinations, and choose one primary mark system with at most one secondary system. Lock compatible user choices. Otherwise reweight underused valid high-impact states so successive images vary through construction or major color identity, not through incidental accents.

Do not place recipe IDs, evidence language, percentages, file paths, QA terms, or analysis prose in the ImageGen prompt. Translate every selection into visible shape, proportion, color, texture, or spatial instructions.

## Prompt Compiler

Compile the final ImageGen prompt in four compact blocks:

1. **Frame and attention:** selected mode, plant identity, native habit or selected LF construction, square frontal canvas, occupancy and margins, complete pot and terminal organs.
2. **Botanical construction:** retained diagnostic traits, organ master(s), counts and permitted variation, support thickness, visible connections, pot insertion, geometric pot, and photo retain/transform/discard rules when applicable.
3. **Color and reproduction:** the complete visible color recipe, chromatic-area balance required by the mode, warm ivory paper, matte opaque fields, fine warm contour, repeated internal marks, faint dry-pencil tooth, and restrained screen-print variation.
4. **Space and Anti-Identity:** forbid literal photo layout, natural twig noise, uncontrolled leaf variation, realistic pot, crop, perspective, modeled light, shadow, gradient, gloss, environment, collage, text, label, signature, watermark, and border; request one finished 1:1 image.

Use ImageGen with the `stylized-concept` intent. For name input use no image. For photo input label the user's image as morphology reference and state that its room, support hardware, hand, pot, camera geometry, light, and exact placement must be discarded.

## Workflow

1. Normalize the plant identity and diagnose three to five visible recognition traits.
2. Select Abstract Mode by default or Concrete Mode only by explicit request.
3. Select and record the complete compatible Variation Recipe.
4. Compile the four-block prompt entirely as renderable instructions.
5. Return the diagnosis, mode, recipe, and actual prompt before generation.
6. Generate one image. Inspect it at thumbnail and detail scale against the selected mode's gate.
7. If one causal failure is visible, revise only that rule and regenerate at most twice. Repair empty space by changing organ scale, spread, support length, or internal gaps—never by cropping or adding decoration.
8. Save the accepted result in the project and return its path and a concise validation note.

## Quality Gate

- The named or photographed plant remains identifiable through the selected mode's permitted abstraction.
- The result is a single complete frontal plant-and-pot emblem on uniform warm ivory paper, with no cropped terminal organ or pot bottom.
- The chosen LF construction, coherent organ master(s), robust supports, visible connections, geometric pot, mark system, and color roles are visible.
- Major-organ hue and lightness match the selected recipe; the pot and internal marks supply the chosen counterpoint.
- Repeated modules share their intended silhouette and mark logic. Concrete Mode variation remains controlled by anatomy or growth stage.
- Subject occupancy and bounding-box fill ratio pass [style-model.md](references/style-model.md) for Abstract Mode or [concrete-mode.md](references/concrete-mode.md) for Concrete Mode.
- The image uses flat matte color, fine warm contour, faint dry-pencil tooth, and restrained screen-print wear without light, depth, or photographic texture.
- No Anti-Identity feature is visible. If a bound fails, report it honestly and correct one causal rule at a time.

## Default Output

~~~~markdown
### 植物诊断
[identity + retained traits]

### 模式
[Abstract Mode or Concrete Mode]

### Variation Recipe
[complete selected recipe + one-sentence visible interpretation]

### 完整 ImageGen Prompt
```text
[actual four-block prompt]
```

### 生成结果
![generated image](/absolute/path.png)

### 验证
[selected mode's concise Quality Gate result]
[saved path]
~~~~
