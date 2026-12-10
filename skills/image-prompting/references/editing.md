# Prompt Editing — background swap & image-to-image changes

Use when the user wants to change the background of an existing image (e.g. product
photo onto a new scene) or edit an image.

## Model note

Image-**edit** (input image + instruction) is most reliable with GPT-4o image or
img2img / inpainting in FLUX / SDXL. Do NOT rebuild the product from scratch — the
model keeps the input; your prompt describes the NEW scene.

## Background-swap formula

Provide the input image (product cutout) + a prompt that fully describes the new
background/scene. Keep subject-identity language minimal (it's preserved by the edit):

```
Replace the background with: [FULL SCENE — location, surface, lighting, mood, style,
depth/DoF]. Keep the [PRODUCT] centered, sharp, and unchanged in [material/color].
[Lighting matches product so it doesn't look pasted: same light direction + color
temp]. [Ratio]. 
```

## Made-to-match (so it doesn't look photoshopped)

- Match light direction & color temperature between subject and new background.
- Give the subject a matching shadow / contact shadow on the new surface.
- Match focal length / perspective: wide scene → product must sit in it convincingly.
- Add subtle environmental reflections if the surface is glossy.

## Edit verbs & strength

| Wanted change              | Phrase                                             | Denoise (SDXL) |
|----------------------------|----------------------------------------------------|----------------|
| Full scene swap            | `Replace the entire background with…`              | ~0.75–0.85     |
| Light change only          | `Change the lighting to warm golden hour`          | ~0.4–0.6       |
| Small tweak / color        | `Recolor the wall to sage green`                   | ~0.3–0.5       |
| Retain everything          | `Keep everything; only…`                           | lower          |
| Add/remove an element      | `Add a coffee cup beside the book` / remove a prop | ~0.5–0.7       |

## Example — product on new background

`Change the background to a sunlit oak workbench with a small green plant and
window light from the upper left. Keep the black leather notebook centered, sharp,
and unchanged. Add a soft contact shadow under it. Same warmth as the scene, shallow
depth of field. 4:3 ratio.`

## Pitfalls

- Don't re-describe the product's appearance fully — drift can distort it.
- If the product is the anchor, keep it CENTERED and SIMILAR-SCALE to the original.
- Never invent props that would overlap/obscure the main subject unless asked.