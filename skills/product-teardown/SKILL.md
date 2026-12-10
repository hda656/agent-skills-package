---
name: product-teardown
description: "Use when analyzing a product/app in depth (phân tích app, teardown)."
user-invocable: true
version: "1.0.0"
author: "Hermes Agent"
license: "MIT"
metadata:
  hermes:
    tags: [product, teardown, analysis, portfolio, ux]
    related_skills: [competitive-market-analysis, design-critique, ux-heuristics]
---

# Product Teardown

Use when dissecting an existing product or app with structure — for competitive review, UX critique, understanding a competitor's play, or building a portfolio case study. Produces a teardown doc covering strategy, UX, mechanics, and improvement opportunities. Pairs well with design-critique (visual/usability) and competitive-market-analysis (market position).

## When to use
- "Teardown app này xem làm sao"
- "Phân tích sản phẩm đối thủ"
- "Review một app/site có cấu trúc"
- "Làm case study portfolio từ một app"
- "Hiểu sản phẩm này hoạt động ra sao"
- "So sánh UX giữa các app"

## Workflow

### 1. Define the teardown lens (why are we looking?)
Pick the purpose up front — it changes what you emphasize:
- **Competitive**: focus on differentiation, moat, positioning, pricing.
- **UX critique**: focus on flows, hierarchy, usability, accessibility.
- **Portfolio case study**: focus on user problem, UX decisions, and a concrete improvement you'd make and why.

### 2. Gather ground truth (don't rely on memory)
- Open the product (web/desktop/mobile) and walk the core journey from first open → value → (optional) return.
- Capture screenshots / flow steps with real observations.
- Use web_search / web_extract for pricing, positioning, updates, reviews — cite sources. Never invent facts about the product.

### 3. Analyze strategy layer
- Problem it solves + target user.
- Value proposition (see positioning template in competitive-market-analysis).
- Business model / monetization + how the UX serves it.
- Core loop (Trigger → Action → Reward → Investment, see hooked-ux).

### 4. Analyze UX layer
- Information architecture / navigation structure.
- Key flows: onboarding, primary action, retention hooks.
- Visual hierarchy, consistency, component usage, accessibility (WCAG).
- What works well + what breaks — quote concrete screens/steps.

### 5. Improve (recommend, don't just criticize)
Give 3–5 prioritized improvements: each = the problem, a proposed change, and the expected impact (tie to a metric). Rank by effort vs impact. This is the value a teardown adds — a diagnosis without a fix is incomplete.

## Output artifacts
- `teardown.md` — structured analysis: strategy → UX → improvements, with real observations and cited facts.
- `teardown-improvements.md` (optional) — prioritized fixes with problem → change → expected impact → effort rank.

## Pitfalls
- Don't critique from memory — ground every claim in what you actually observed or fetched.
- Don't compare a product to a fictional ideal; compare it to its stated goals and its real competitors.
- Don't list every flaw — prioritize the few that matter to its core loop.
- A teardown is not complete without improvement recommendations (tie to metrics).

## Verification checklist
- [ ] Lens/purpose chosen and stated up front.
- [ ] Core journey walked with real observations; sources cited for external facts.
- [ ] Strategy layer: problem, value prop, business model, core loop covered.
- [ ] UX layer: IA, key flows, hierarchy, consistency, accessibility covered.
- [ ] 3–5 prioritized, metric-tied improvements included.
