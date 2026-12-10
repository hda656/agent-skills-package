---
name: product-roadmap-backlog
description: "Use when building or prioritizing a roadmap/backlog (roadmap, ưu tiên)."
user-invocable: true
author: "Hermes Agent"
---

# Product Roadmap & Backlog

Use when building, prioritizing, or organizing a product roadmap or product backlog. Covers feature prioritization frameworks (RICE, WSJF, MoSCoW, Effort-Impact), phase/timebox planning, backlog hygiene, and release planning. Complements bmad-prd (defines WHAT) by deciding ORDER.

## When to use
- "Sắp xếp ưu tiên các feature"
- "Lập roadmap theo phase/quý"
- "Quản lý product backlog"
- "Chia giai đoạn phát hành (MVP → V1 → V2)"
- "WSJF / RICE score đám feature này"

## Inputs needed
- Existing feature/epic list (from `bmad-epics-and-stories`) or a PRD outline.
- Go-to-market constraints (launch date, capacity, dependencies).
- Success metric(s) the roadmap must serve.

## Workflow

### 1. Gather & sanity-check the candidate list
Pull every known feature/epic/problem into one flat list. Flag items missing a clear problem statement or owner — resolve before scoring.

### 2. Prioritize with a framework (pick by context)
Do not default blindly — choose the tool that fits data availability:

| Framework | Inputs | Best for |
|-----------|--------|----------|
| **RICE** | Reach, Impact(d), Confidence(%), Effort(week) → (R*I*C)/E | Quantitative scoring of many discrete features |
| **WSJF** | (User value + Time criticality + Risk reduction)/Job size | Value-stream / Kanban sequencing |
| **MoSCoW** | Must/Should/Could/Won't (no math) | Hard contractual scope, fast consensus |
| **Effort-Impact** | 2x2 (effort vs impact) | Quick visual triage, stakeholder discussion |

Record scores for EVERY item. Show arithmetic — never finalize priority from intuition alone. If an item scores top but feels wrong, question the input numbers, not the math.

### 3. Build the roadmap (phase/timebox, not just priority order)
Cluster prioritized items into phases respecting dependencies and capacity:
- **MVP**: only Must-haves that prove the core value hypothesis.
- **V1 / V2 / ...**: add Should-haves, de-scope Could-haves into backlog.
- Each phase: a theme, an exit criterion (metric or capability), and a notional timebox.
- Mark dependencies explicitly (X blocks Y); never schedule Y before X on the same date.

### 4. Backlog hygiene (if maintaining a backlog)
- Assign priority rank, estimate, and a stale-review date to ticket items.
- Prune items with no recent demand and no clear value.
- Keep "ready for dev" items sized to one dev-day (aligns with bmad-epics-and-stories).

## Output artifacts
- `roadmap.md` — themed phases, exit criteria, dependencies, timeboxes, deferred/backlog section.
- `backlog.md` (optional) — prioritized ticket list: framework score, estimate, status.

## Pitfalls
- Don't blend frameworks mid-list — pick one, apply consistently.
- Don't let "urgent stakeholder ask" silently reorder the roadmap; log it as a new input and re-score.
- Don't produce a roadmap with no exit criteria — phases must be verifiable.
- Estimates are effort (days/weeks), not deadline promises.

## Verification checklist
- [ ] Every candidate feature is scored/classified (no unscored item).
- [ ] Phases have exit criteria and dependency-safe ordering.
- [ ] Backlog has rank + estimate + review date.
- [ ] Deferred/Won't items are captured, not lost.
