---
name: user-research-discovery
description: "Use when planning user research, interviews, or personas (phỏng vấn)."
user-invocable: true
version: "1.0.0"
author: "Hermes Agent"
license: "MIT"
metadata:
  hermes:
    tags: [product, research, discovery, personas, jtbd, interviews]
    related_skills: [bmad-product-brief, competitive-market-analysis, product-metrics-analytics]
---

# User Research & Discovery

Use when planning or running user research and product discovery: defining the problem, interviewing users, building personas, and applying JTBD (Jobs To Be Done). Produces research plans, interview guides, synthesized findings, personas, and JTBD statements. Feeds downstream skills (bmad-product-brief, bmad-prd).

## When to use
- "Tìm hiểu người dùng"
- "Chuẩn bị phỏng vấn user"
- "Xây persona"
- "JTBD / jobs to be done"
- "Câu hỏi nào nên hỏi user?"
- "Tổng hợp insight từ phỏng vấn"
- "Product discovery cho tính năng mới"

## Workflow

### 1. Frame the research question (before any questions)
State the decision the research must inform. A good question: "Should we invest in feature X?" Not "what do users think about X?". Every interview question must trace back to this decision — drop anything that doesn't.

### 2. Write the interview guide (not a survey)
- **Recruiting screen**: 3–5 disqualifiers + who we exclude (non-purchaser, existing customer, etc.).
- **Journey-first questions**: ask about the LAST time they did the task — concrete > hypothetical. "Tell me about the last time you..." beats "would you use...".
- **JTBD probing**: progress sought, emotional outcome, forces pulling them (push/pull/anxiety/habit).
- **No leading questions**, no feature wish-list questions, no "would you pay for X".
- 6–8 questions max for a 30-min interview; 8–10 for 45–60 min.

### 3. Run interviews (recommended 5–8 users per segment for themes)
- One researcher asks, one takes raw notes (or record with consent).
- Capture quotes VERBATIM — themes come from quotes, not summaries.
- Stay silent after follow-ups; let the user fill pauses.

### 4. Synthesize → themes, not votes
- Cluster quotes into themes (workshop or affinity mapping). A theme needs ≥2 independent users OR one very strong quote with context — note which.
- Do NOT report "X% wanted feature Y" from 6 interviews — that's noise.

### 5. Personas & JTBD
- **Persona**: goal, behaviors, pain points, context, current workaround — grounded in quotes, no invented demographics.
- **JTBD** template: "When **[situation]**, I want to **[motivation/action]**, so I can **[expected outcome]**."
- Mark which evidence is direct (user said) vs inferred.

## Output artifacts
- `research-plan.md` — research question, recruitment screen, method, sample size, timeline.
- `interview-guide.md` — approved question script.
- `research-findings.md` — themes with verbatim quotes + evidence strength.
- `personas.md` — grounded personas.
- `jtbd.md` — synthesized Jobs To Be Done statements.

## Pitfalls
- Don't ask users to design features or predict future behavior — they can't reliably.
- Don't cherry-pick one dramatic quote; triangulate themes.
- Don't let researcher bias leak into question wording ("don't you agree...").
- Small n ≠ statistics; label research as directional insight, not proof.

## Verification checklist
- [ ] Research question is a decision, not a topic.
- [ ] Interview guide has concrete journey questions + no leading/wish-list items.
- [ ] Findings are themes backed by verbatim quotes, with evidence strength marked.
- [ ] JTBD statements follow the When/Want/So-that template.
