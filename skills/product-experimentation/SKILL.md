---
name: product-experimentation
description: "Use when designing A/B tests or experiments (A/B test, thử nghiệm)."
user-invocable: true
version: "1.0.0"
author: "Hermes Agent"
license: "MIT"
metadata:
  hermes:
    tags: [product, experimentation, ab-test, hypothesis, analytics]
    related_skills: [product-metrics-analytics, product-roadmap-backlog]
---

# Product Experimentation

Use when designing, running, or reading product experiments — A/B tests, feature flags rollouts, and hypothesis-driven product decisions. Complements product-metrics-analytics (which defines what to measure) by teaching how to run a valid experiment and interpret the result honestly.

## When to use
- "Design A/B test cho tính năng này"
- "Hypothesis experiment thế nào?"
- "Kết quả A/B test này có ý nghĩa không?"
- "Mẫu (sample size) cần bao nhiêu?"
- "Test biến thể nút/trang nào?"
- "Split test / feature flag rollout"

## Workflow

### 1. Start with a hypothesis (not a hunch to "test everything")
Write it as: "If we **[change]**, then **[metric]** will **[direction/amount]**, because **[mechanism]**."
- One change, one primary metric per experiment (a second as a guard rail is fine).
- The "because" (mechanism) forces you to think about why — a missing mechanism means you don't understand the bet.

### 2. Choose the experiment type
| Context | Recommended |
|---------|-------------|
| Compare web/mobile variants | A/B or multivariate (one change) |
| New pricing/tier | Conjoint or price A/B |
| Feature with risk | Feature flag + gradual rollout with guard-rail metrics |
| Qualitative "why" | Session replays / surveys (NOT a numbers test) |

Don't run an A/B test to answer "why" and don't run surveys to answer "how much".

### 3. Design for validity (the critical part)
- **Randomization**: users split evenly; no self-selection bias when choosing variant.
- **Sample size / power**: estimate the Minimum Detectable Effect (MDE) and required N BEFORE launching. Small sample + tiny effect = statistically meaningless result.
- **Duration**: run at least one full week (to cover weekend/weekday behavior); avoid deciding mid-experiment (peeking inflates false positives). Set a fixed stop rule up front.
- **Guard rail metrics**: also track a counter-metric (e.g. if net +5% but retention drops, that's not a win).

### 4. Run & monitor
- Launch behind a feature flag where possible; monitor guard rails, not just the primary metric.
- Log the stable assignment + start/end dates + version of the variant (reproducibility).

### 5. Interpret honestly (never fabricate)
- Report the observed change, confidence/interval, and sample size.
- **Statistical significance ≠ practical significance**: a "win" below your MDE is not worth shipping.
- A null/negative result is still a result — it kills a hypothesis cheaply; record it as learning.
- Never invent test numbers — use real experiment output; label missing data as missing.

## Output artifacts
- `experiment-plan.md` — hypothesis, primary metric, guard rail, type, MDE, sample size, duration, stop rule.
- `experiment-results.md` — observed change, confidence/interval, sample, decision (ship / kill / iterate), learning.

## Pitfalls
- Don't run without a precomputed sample size — you'll be tempted to peek.
- Don't stop on an early positive spike; keep the fixed duration.
- Don't change the metric definition mid-test.
- Don't ignore guard-rail degradation.
- Don't report "statistically significant" when the effect is below practical relevance.

## Verification checklist
- [ ] Hypothesis in If/Then/Because form with one primary metric.
- [ ] Sample size + MDE + fixed duration/stop rule determined before launch.
- [ ] Guard-rail metric defined.
- [ ] Results report real numbers with confidence/interval and a decision.
- [ ] No fabricated test data — gaps flagged.
