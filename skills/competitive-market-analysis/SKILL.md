---
name: competitive-market-analysis
description: "Use when analyzing competitors, positioning, or pricing (đối thủ, định giá)."
user-invocable: true
version: "1.0.0"
author: "Hermes Agent"
license: "MIT"
metadata:
  hermes:
    tags: [product, market, competition, positioning, pricing]
    related_skills: [bmad-product-brief, user-research-discovery, product-metrics-analytics]
---

# Competitive & Market Analysis

Use when analyzing competitors, positioning a product, defining pricing, or scouting a market (TAM/SAM/SOM, trends, gaps). Produces a competitive analysis doc + positioning statement + pricing/value levers. Complements bmad-product-brief (problem/goals) by adding the external market view.

## When to use
- "Phân tích đối thủ"
- "Positioning sản phẩm của tôi thế nào"
- "Định giá (pricing) như thế nào?"
- "TAM/SAM/SOM, quy mô thị trường"
- "Sản phẩm nào đang cạnh tranh trực tiếp?"
- "Điểm khác biệt so với đối thủ?"

## Workflow

### 1. Define the market boundary (before listing competitors)
Write the problem + target user in one line. Only then define:
- **TAM** (total addressable): revenue opportunity if EVERYONE reached.
- **SAM** (serviceable available): portion TAM you can actually serve with current model/geography.
- **SOM** (serviceable obtainable): realistic share you can win near-term.

Label assumptions for each number — they are estimates, not facts.

### 2. Identify segments (not "all competitors at once")
- **Direct**: solve the same problem for the same user.
- **Indirect**: solve the problem differently (manual, substitute).
- **Adjacent**: will likely move into your space.

List 3–8 direct competitors max; anything beyond is noise.

### 3. Build a comparison matrix
For each direct competitor capture: positioning statement, target segment, pricing model, key features, strengths, weaknesses, moat, GTM channel. Use a table; highlight the 2–3 dimensions that actually matter to the user, not every feature.

### 4. Positioning statement
Fill the template (one or two sentences):
> For **[target user]** who **[need]**, **[product]** is a **[category]** that **[key benefit]**. Unlike **[alternatives]**, it **[primary differentiator]**.

The differentiator must be one thing the user verifiably cares about — not "AI-powered" or "easy to use" alone.

### 5. Pricing value levers (pricing is positioning)
Map value levers from the market data:
- Willingness-to-pay signals (competitor tiers, segment budget).
- Feature-differentiated tiers vs seat-based vs usage-based.
- Anchor/pricing reference points from the matrix.

Deliver a recommended tier structure with stated assumptions, not just a number.

## Output artifacts
- `market-analysis.md` — market boundary, TAM/SAM/SOM with assumptions.
- `competitive-matrix.md` — comparison table + strengths/weaknesses/moat.
- `positioning.md` — positioning statement + differentiator rationale.
- `pricing.md` — recommended tiers + value levers + assumptions.

## Pitfalls
- Don't write TAM/SAM/SOM without stating the assumption that produces each number.
- Don't compare on 15 features — focus on the 2–3 decision-driving dimensions.
- Don't invent competitor data from memory — use web_search / web_extract to verify features and pricing, and cite sources.
- A differentiator the user wouldn't notice is not a differentiator.

## Verification checklist
- [ ] Market boundary + TAM/SAM/SOM stated with assumptions.
- [ ] Competitors segmented (direct/indirect/adjacent) and matrix has 3–8 direct.
- [ ] Positioning statement filled with a user-verifiable differentiator.
- [ ] Pricing tiers with value levers and assumptions.
- [ ] Claims about competitors grounded in fetched sources.
