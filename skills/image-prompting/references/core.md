# Prompt Core — principles, camera, lighting, model picks

Load for any image-generation task before composing a prompt.

## Subject — be concrete

Name the object/material/color exactly. Prefer specifics over abstraction:

- Good: `a matte-black ceramic coffee mug, smooth unglazed finish`
- Weak: `a nice mug`

For products, include the finish and the exact shade (hex is best when branding matters).

## Camera & lens

- **Shot type:** extreme wide / wide / establishing / medium / medium-close / close-up /
  extreme close-up / macro / full body / three-quarter / headshot.
- **Angle:** eye-level, low-angle, high-angle, bird's-eye, Dutch/tilted, over-the-shoulder,
  top-down (flat lay).
- **Lens + aperture:** 35mm (reportage/perspective), 50mm (natural, human eye), 85mm/100mm
  (portraits, flattering compression), 24mm (wide, environmental), macro lens for close detail.
  Aperture: `f/1.4`–`f/2.8` shallow DoF, `f/8`–`f/11` everything sharp.
- **Depth & focus:** `shallow depth of field`, `bokeh background`, `sharp focus on…`.

## Lighting

- **Natural:** golden hour / blue hour / soft overcast / window light / backlit silhouette /
  harsh midday sun / long shadows.
- **Studio:** softbox key light / rim light / hair light / fill / hard single source /
  high-key (bright, low contrast) / low-key (dark, dramatic, high contrast).
- **Direction:** front, 45-degree, side, back (rim), top.
- **Texture:** soft diffused, specular highlights, dramatic sidelight revealing texture.

## Composition

One clear subject; space to breathe; rule of thirds or centered (product symmetry);
negative space / copy space for commercial; leading lines; framing.

## Mood & style words

- **Mood:** serene, cozy, dramatic, cinematic, ethereal, moody, vibrant, minimalist,
  premium, warm, cold, nostalgic, futuristic, playful, luxurious, editorial.
- **Style:** photorealistic, product-photography, editorial, minimal, flat-design,
  vector, isometric, 3D-render, clay, illustration, watercolor, film-grain, HDR,
  duotone, vaporwave, brutalism, glassmorphism.

## Text-in-image rules

- Text is unreliable on most models. If text matters, GPT-4o image and FLUX.1
  (Pro/Dev) render text best.
- State exact wording in quotes, keep it short (a word or a few words).
- Set style explicitly: `typographic poster`, `bold sans-serif headline`, etc.
- If you do NOT want text: add negative `no text`, `no watermark`, `no letters`.

## Negative prompt (where supported)

`blurry, distorted, extra fingers, deformed, watermark, text, logo, oversaturated,
low resolution, cropped, duplicate`

## Model guidance (rough)

- **GPT-4o image:** best text rendering + natural language following + edits/image input.
- **FLUX.1 Pro / Dev / Training:** strong photorealism, twice the prompt length limit (1200 chars).
- **SDXL:** follow positive/negative prompts, needs prompts tuned for SDXL weighting.
- **Midjourney:** `--ar`, `--v`, style refs, supports aspect + chaos/switching params,
  shorter punchy prompts, `--no` for negatives.

## Aspect ratios

`1:1` square · `4:3` / `3:2` photo · `16:9` banner/landscape · `9:16` story/reel ·
`2:3` / `3:4` portrait · `21:9` ultrawide · `9:21` vertical billboard.