---
name: product-okr-goals
description: "Use when setting product OKRs, goals, targets (OKR, mục tiêu)."
user-invocable: true
version: "1.0.0"
author: "Hermes Agent"
license: "MIT"
metadata:
  hermes:
    tags: [product, okr, goals, targets, planning]
    related_skills: [product-roadmap-backlog, product-metrics-analytics]
---

# Product OKR & Goals

Use when defining or reviewing product OKRs (Objectives and Key Results), company-to-team goal alignment, or quarterly targets. Bridges strategic goals (what we want to be) to measurable outcomes (how we prove it). Complements product-metrics-analytics (which defines the metric itself) by framing the goal hierarchy.

## When to use
- "Lập OKR cho team/quý này"
- "Objective và Key Results thế nào?"
- "Nối mục tiêu công ty xuống team"
- "Target/chỉ tiêu cho product"
- "OKR của mình có ổn không?"
- "Đặt mục tiêu thật đo lường được"

## Workflow

### 1. Frame the hierarchy (top-down)
OKRs propagate top-down. Confirm context in this order:
- **Company/strategy objective** (what the org must achieve this period).
- **Supporting org inputs** (budget, dependencies, constraints) — an OKR disconnected from these is fantasy.
- **Product Objective**: 2–3 max. Each is a qualitative, inspirational statement of direction ("Become the fastest way to …").

### 2. Write Key Results (the measurable part)
For each Objective, define 2–4 KRs. Test each KR with these criteria:
- **Specific**: has a number/event — "increase activation to 40%" not "improve activation".
- **Outcome-based**: measures the result, not effort/activity (avoid "ship X feature" as a KR — that's an input, not an outcome).
- **Attainable but ambitious**: ~50-70% confidence, not guaranteed.
- **Observable**: data exists or can be set up to measure it.

### 3. Check outcome vs input balance
A healthy OKR set mixes outcome KRs with a small number of input/leading KRs. If ALL KRs are outcomes you can't see yet, add leading indicators. If ALL are inputs, you're tracking activity, not results.

### 4. Cascade to team-level OKRs (optional)
Break the product OKR into aligned team KRs — every team KR must trace up to a product Objective and ultimately to a company goal (traceability chain). Mark the parent for each.

### 5. Define the cadence
- **Quarterly** cadence default. Set a review checkpoint (weekly/2-week) against measurable progress.
- Flag any KR that cannot be answered by a real number at review time as a data gap — resolve it before the quarter ends.

## Output artifacts
- `okr.md` — Objective(s) → KRs with target numbers, outcome-vs-input labels.
- `okr-alignment.md` — cascade map: company → product → team, with traceability chain.

## Pitfalls
- Don't make an Objective that's already measurable — objectives are direction; KRs are the measure.
- Don't accept unmeasurable KRs ("much better", "best-in-class") — force a number or an event.
- Don't let a KR equal "build/launch X" — a launch is not a result unless it moves a metric.
- Don't set more than 3 Objectives — focus beats coverage.

## Verification checklist
- [ ] ≤3 Objectives, each with 2–4 KRs.
- [ ] Every KR has a target number or measurable event.
- [ ] Balance of outcome vs input KRs noted.
- [ ] Team KRs trace up to a product Objective and company goal.
- [ ] Data source identified for each KR (no KR you can't measure).
