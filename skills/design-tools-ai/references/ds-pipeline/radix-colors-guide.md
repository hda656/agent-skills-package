# Radix Colors Guide for Design Systems

## Overview

Radix Colors provides a 12-step accessibility-first color system. Steps 1-12 map to specific UI roles:

| Step | Role | Usage |
|------|------|-------|
| 1 | App background | Page/surface background |
| 2 | Subtle background | Card, sidebar background |
| 3 | UI element background | Input, button default |
| 4 | Hovered UI | Button hover, selected item |
| 5 | Active/Selected UI | Active tab, selected state |
| 6 | Subtle borders | Divider, disabled border |
| 7 | UI border | Input border, card border |
| 8 | Solid hover | Button hover for solid variant |
| 9 | Solid default | **Brand color slot** — accent/solid |
| 10 | Solid hover | Hover state of step 9 |
| 11 | Low-contrast text | Secondary text, muted |
| 12 | High-contrast text | Primary text, headings |

## Custom Palette Generation

To create a custom palette from a brand color:

1. Go to https://www.radix-ui.com/colors/custom
2. Enter brand color as "Accent"
3. Choose gray scale (recommended: Slate for red, Mauve for purple, Sand for warm tones)
4. The tool generates light + dark 12-step scales automatically

### Programmatic access (npm)

```bash
npm install @radix-ui/colors@latest
```

```js
const { red, redDark, slate, slateDark } = require('@radix-ui/colors');
// Access individual steps: red.red9, slate.slate1, etc.
```

## Recommended Gray Pairings

| Accent Hue | Best Gray | Why |
|-----------|-----------|-----|
| Red, Ruby, Crimson | Slate | Cool neutral balances warm red |
| Blue, Sky, Cyan | Slate | Matching cool undertones |
| Green, Grass, Jade | Sage or Olive | Natural green undertone |
| Purple, Violet, Iris | Mauve | Shared cool-purple base |
| Orange, Amber, Yellow | Sand | Warm sandy neutral |

## Semantic Color Recommendations

| Purpose | Radix Scale | Notes |
|---------|-------------|-------|
| Success | Green (#30a46c) | Standard green |
| Warning | Amber (#f5a623) | Yellow-amber |
| Error | Red (#e5484d) | Standard red |
| Info | Blue (#3b82f6) | Standard blue |

## Format Conversion

Radix outputs hex values. For CSS variables, convert to OKLCH for better theming:

```css
/* Hex (source of truth in token.json) */
--accent-9: #D80822;

/* OKLCH (for CSS variables, enables better interpolation) */
--accent-9: oklch(0.45 0.25 25);
```

## Notes

- Radix scales are designed for **accessibility** — do not manually adjust individual steps
- If you need a different brand color, add custom scales alongside Radix scales (don't modify existing ones)
- The 12-step scale covers: backgrounds(1-2), interactive(3-5), borders(6-7), solid(8-10), text(11-12)