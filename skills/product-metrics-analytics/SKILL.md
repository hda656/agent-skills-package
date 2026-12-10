---
name: product-metrics-analytics
description: "Use when defining/diagnosing product metrics or funnels (metrics, chuỗi)."
user-invocable: true
version: "1.0.0"
author: "Hermes Agent"
license: "MIT"
metadata:
  hermes:
    tags: [product, metrics, analytics, north-star, aarrr, funnel]
    related_skills: [product-roadmap-backlog, competitive-market-analysis, user-research-discovery]
---

# Product Metrics & Analytics

Use when defining, tracking, or diagnosing product metrics: north-star metric, the AARRR ("pirate") funnel, activation/retention loops, and data-informed product decisions. Produces a metrics framework, funnel analysis, and data questions to answer. Complements qualitative discovery (user-research-discovery) with the quantitative view.

## When to use
- "North star metric của tôi là gì?"
- "Dựng AARRR / pirate funnel"
- "Activation / retention giảm, làm sao phân tích?"
- "Metrics nào đáng đo cho tính năng này?"
- "Đọc số liệu sản phẩm và quyết định"
- "Dashboard cần track cái gì?"

## Workflow

### 1. Define outcomes before metrics
State the desired user outcome the product enables (e.g. "user regularly gets a job match"). Every metric must trace to an outcome — a metric with no outcome is vanity.

### 2. Pick a North-Star metric
A strong north-star metric: reflects true value delivered, simple enough to understand, action-driving, NOT a vanity count (avoid raw MAU/DAU as the star — they hide value).
- Candidate test: "Does this metric move when a real user succeeds?" If yes → likely the right star. One primary, at most two supporting counter-metrics (to avoid gaming it).

### 3. Build the AARRR funnel (with guard rails)
| Stage | Question it answers |
|-------|---------------------|
| **Acquisition** | How do users find us? (channels, CAC) |
| **Activation** | Did they reach the AHA moment in their first session? |
| **Retention** | Do they come back? (D1/D7/D30 cohort) |
| **Revenue** | Do they pay / drive value? (LTV, ARPU) |
| **Referral** | Do they bring others? (K-factor) |

Define each conversion step's event + funnel step in a table with target rates. Guard rail: never let north-star improvement come from degrading retention or support quality.

### 4. Retention/cohort analysis
- Compute cohort retention (users by signup week/month, % active in each subsequent period).
- Diagnosis: a deep V (fast drop) → activation/habit-loop problem; gentle decay with a flat tail → healthy core.
- Use active-per-cohort (retention) over raw "active users" for real diagnosis.

### 5. Frame data questions (metrics answer decisions)
Convert a business concern into a measurable question, e.g. "activation drop" → "which funnel step loses the most % and what did those users do differently?" Provide the event definitions + counters needed.

## Output artifacts
- `metrics-framework.md` — outcome(s), north-star + counter-metrics, rationale.
- `funnel.md` — AARRR table: stage, event, definition, target.
- `diagnosis.md` — funnel/retention findings with the data evidence (real numbers, not invented).

## Pitfalls
- Never invent product numbers — use real fetched data (analytics export, SQL, web extraction); label missing data as missing.
- Don't use raw MAU/DAU as the north star; don't drift metrics over time without logging the change.
- One number in isolation proves nothing — always pair with a trend or a cohort.
- Guard the north star: sub-metrics (counter-metrics) prevent optimizing the star by harming quality.

## Verification checklist
- [ ] Outcome stated, metrics trace to it.
- [ ] North-star + ≤2 counter-metrics chosen with rationale.
- [ ] AARRR funnel has event + definition + target per stage.
- [ ] Retention/cohort section uses real numbers with a stated diagnosis.
- [ ] No invented metrics — data gap flagged honestly.
