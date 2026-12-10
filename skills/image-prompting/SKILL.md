---
name: image-prompting
description: Write high-quality image generation prompts for GPT-4o image, FLUX, SDXL, Midjourney, etc. Use when the user wants to generate an image, a product photo, a poster, a banner, an edit (background swap), or any visual asset, or asks how to describe a scene for an image model.
version: 1.0.0
platforms: [macos, linux, windows]
---

# Image Prompting

Craft image-gen prompts that reliably produce the look the user wants. Works for
GPT-4o image, FLUX, SDXL, Midjourney, Seart, and other text-to-image / image-edit
models. Structured, narrative prompting beats keyword-stuffing on modern models.

## When to Use

- User asks to generate / describe an image, poster, banner, product shot, illustration, or scene.
- User wants to swap a product's background or edit an existing photo.
- User asks "how should I prompt this?" or wants a reusable prompt saved for later.

## Golden Rules

1. **Narrative over keywords.** Write the scene as a short natural sentence; the
   model fills plausible detail. Don't dump comma-separated tags.
2. **Name the full grammar of a shot:** SUBJECT + ACTION/POSE + SCENE/LOCATION +
   CAMERA + LIGHTING + MOOD + (optional) STYLE + ARTISTIC REFERENCES + TEXT(req. rendering).
3. **Be explicit about what you DON'T want** (e.g. "no text", "no watermark", "a single product").
4. **Text in image** is unreliable — state exact wording in quotes if text matters,
   keep it short, and set the model that renders text best (GPT-4o image / FLUX.1 Pro).
5. **Products / logos:** name material, finish, exact color (hex), lighting for the
   surface, and whether to keep the original graphic intact.
6. **Aspect ratio** always — 1:1, 4:3, 3:2, 16:9, 9:16, etc.
7. **One clear subject.** Too many elements = mush.

## Quick Prompt Formula

```
[Subject + action/pose]. [Scene/location]. [Camera + lens + aperture].
[Lighting]. [Composition]. [Mood/atmosphere]. [Style/reference].
[Aspect ratio]. [Style modifiers]. Negative: ...
```

## Routing — load the reference that matches the task

| If the user wants…                      | Load |
|------------------------------------------|----------------------------------|
| A product shot / hero / commercial image | `references/categories.md` → product/commercial |
| A poster / banner / social / ad          | `references/categories.md` + `references/platforms.md` |
| A background swap / edit of an existing photo | `references/editing.md` |
| Core principles, camera/lens/lighting vocab, model picks | `references/core.md` |

## Workflow

1. Ask the essential unknowns ONLY if genuinely not inferable (subject, use-case,
   aspect ratio, style, whether text is required). Prefer sensible defaults.
2. Compose the prompt using the formula + the matching category template.
3. Return the full prompt in a fenced block so it can be copied/pasted.
4. If this is a reusable asset, offer to save it (e.g. `artifacts/<name>.prompt.md`).

## Verification

- Prompt names: subject, scene, camera, lighting, mood, style, ratio, negative space.
- If you must reproduce existing branding/text, the words and hex colors are exact.
- Chosen template (category/platform/edit) actually matches the job.

## Pitfalls

- Don't over-specify to the point of contradicting (e.g. both macro and wide shot).
- Don't rely on the prompt for accurate long text — state it, keep short, prefer GPT-4o image.
- For product cutouts/background swap, describe the NEW scene fully; the product
  itself usually stays untouched by the model, so "keep the product as-is" is often implied.