---
name: software-development-workflows
description: "Complete development workflow methodology — spiking, debugging, TDD, and code review. Four complementary process skills under one umbrella: validate ideas before building, find root causes before fixing, write tests before code, and verify before committing. Each section is a standalone method; combine them for a full lifecycle."
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [development, workflow, methodology, tdd, debugging, code-review, spike, testing]
    related_skills: [plan]
---

# Software Development Workflows

Four complementary development methodologies that work together as a full lifecycle:

```
SPIKE → TDD → DEBUGGING → CODE REVIEW
  │        │        │           │
  │   validate   build    fix   verify
  │   ideas   correctly   bugs   quality
  │        │        │           │
  └────────┴────────┴───────────┘
```

Use the right section for the task at hand. For a complete project, use all four in sequence.

---

## Section A: Spike — Throwaway Experiments

**When to use:** User wants to try an idea before committing, validate feasibility, compare approaches, or surface unknowns.

**When NOT to use:** The answer is knowable from docs (just do research), the work is production path (use `plan`), or the idea is already validated.

### Core Method

Every spike follows this loop:

```
decompose → research → build → verdict
   ↑_________________________________↓
              iterate on findings
```

### 1. Decompose

Break the idea into **2-5 independent feasibility questions**, each as one spike. Present as a table:

| # | Spike | Validates (Given/When/Then) | Risk |
|---|-------|----------------------------|------|
| 001 | websocket-streaming | Given a WS connection, when LLM streams tokens, then client receives chunks < 100ms | High |
| 002a | pdf-parse-lib-a | Given a multi-page PDF, when parsed with lib-a, then structured text is extractable | Medium |
| 002b | pdf-parse-lib-b | Given a multi-page PDF, when parsed with lib-b, then structured text is extractable | Medium |

**Good spike questions:** specific feasibility with observable output.
**Bad spike questions:** too broad, no observable output, or just "read the docs."

**Order by risk.** The spike most likely to kill the idea runs first.

### 2. Research (per spike, before building)

1. Brief it (2-3 sentences)
2. Surface competing approaches with pros/cons/status
3. Pick one and state why
4. Use Hermes tools: `web_search`, `terminal`, `read_file`

### 3. Build

One directory per spike, standalone:

```
spikes/
├── 001-websocket-streaming/
│   ├── README.md
│   └── main.py
├── 002a-pdf-parse-a/
│   └── parse.js
└── 002b-pdf-parse-b/
    └── parse.py
```

**Bias toward something the user can interact with.** Default choices:
1. A runnable CLI
2. A minimal HTML page
3. A small web server with one endpoint
4. A unit test with recognizable assertions

**Depth over speed.** Never declare "it works" after one happy-path run. Test edge cases.

### 4. Verdict

Each spike's README closes with:

```
## Verdict: VALIDATED | PARTIAL | INVALIDATED
### What worked
### What didn't
### Surprises
### Recommendation for the real build
```

**VALIDATED** = core question answered yes with evidence.
**PARTIAL** = works under constraints X, Y, Z.
**INVALIDATED** = doesn't work. This is a successful spike.

### Comparison Spikes

When two approaches answer the same question (002a / 002b), build them back to back, then do a head-to-head:

| Dimension | Approach A | Approach B |
|-----------|-----------|-----------|
| Quality | 9/10 | 7/10 |
| Setup | npm install | pip + ghostscript |
| Perf | 3s | 18s |

**Winner:** Approach A for our use case.

**Parallel comparison spikes:** Fan out with `delegate_task` for independent approaches.

---

## Section B: Systematic Debugging — Root Cause Investigation

**When to use:** ANY technical issue — test failures, bugs, unexpected behavior, performance problems, build failures, integration issues.

**The Iron Law:** NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST.

### Phase 1: Root Cause Investigation

BEFORE attempting any fix:

1. **Read error messages carefully** — line numbers, file paths, error codes
2. **Reproduce consistently** — can you trigger it reliably? Exact steps?
3. **Check recent changes** — `git log -oneline -10`, `git diff`, `git log -p --follow`
4. **Gather evidence in multi-component systems** — add diagnostic instrumentation at each component boundary BEFORE fixing
5. **Trace data flow** — where does the bad value originate? Fix at the source, not the symptom

**Phase 1 completion:**
- [ ] Error messages fully read and understood
- [ ] Issue reproduced consistently
- [ ] Recent changes identified and reviewed
- [ ] Evidence gathered (logs, state, data flow)
- [ ] Problem isolated to specific component
- [ ] Root cause hypothesis formed

### Phase 2: Pattern Analysis

1. Find working examples in the same codebase
2. Compare against reference implementations — read every line
3. Identify differences between working and broken
4. Understand dependencies and assumptions

### Phase 3: Hypothesis and Testing

1. State clearly: "I think X is the root cause because Y"
2. Make the SMALLEST possible change to test the hypothesis
3. One variable at a time — don't fix multiple things
4. Did it work? → Phase 4. Didn't work? → Form NEW hypothesis

**When you don't know:** Say "I don't understand X." Ask the user. Research more.

### Phase 4: Implementation

1. Create a failing test case (simplest possible reproduction)
2. Implement a SINGLE fix addressing the root cause
3. Verify fix, run full suite
4. **The Rule of Three:** If 3+ fixes failed, STOP and question the architecture
   - Pattern indicating architectural problem: each fix reveals new shared state, fixes require massive refactoring, each fix creates new symptoms
   - Discuss with the user before attempting more fixes

### Red Flags — STOP and Follow Process

If you catch yourself thinking:
- "Quick fix for now, investigate later"
- "Just try changing X and see if it works"
- "Add multiple changes, run tests"
- "Skip the test, I'll manually verify"
- "One more fix attempt" (when already tried 2+)

**ALL of these mean: STOP. Return to Phase 1.**

### Tool-Specific Debugging

For detailed debugging references, see:
- `references/node-inspect-debugger.md` — Node.js debugger, breakpoints, CDP scripting
- `references/web-qa-testing.md` — Systematic web QA: navigate, interact, screenshot, report

---

## Section C: Test-Driven Development — RED-GREEN-REFACTOR

**When to use:** Always for new features, bug fixes, refactoring, behavior changes.
**Exceptions (ask the user first):** Throwaway prototypes, generated code, configuration files.

**The Iron Law:** NO PRODUCTION CODE WITHOUT A FAILING TEST FIRST.

### The Cycle

#### RED — Write Failing Test

Write one minimal test showing what should happen:

```python
def test_retries_failed_operations_3_times():
    attempts = 0
    def operation():
        nonlocal attempts
        attempts += 1
        if attempts < 3:
            raise Exception('fail')
        return 'success'
    result = retry_operation(operation)
    assert result == 'success'
    assert attempts == 3
```

**Good test:** Clear name, tests real behavior, one thing.
**Bad test:** Vague name, tests mock not real code.

**Requirements:**
- One behavior per test
- Clear descriptive name (if "and" in name, split it)
- Real code, not mocks (unless truly unavoidable)

#### Verify RED — Watch It Fail

**MANDATORY. Never skip.**

```bash
pytest tests/test_feature.py::test_specific_behavior -v
```

Confirm:
- Test fails (not errors from typos)
- Failure because the feature is missing

**Test passes immediately?** You're testing existing behavior. Fix the test.

#### GREEN — Minimal Code

Write the simplest code to pass the test. Nothing more.

**Cheating is OK in GREEN:** Hardcode return values, copy-paste, duplicate code, skip edge cases. Fix in REFACTOR.

#### Verify GREEN — Watch It Pass

**MANDATORY.**

```bash
pytest tests/test_feature.py::test_specific_behavior -v
pytest tests/ -q   # Full suite for regressions
```

#### REFACTOR — Clean Up

After green only:
- Remove duplication, improve names, extract helpers, simplify expressions
- Keep tests green throughout
- If tests fail during refactor, undo immediately. Take smaller steps.

### Why Order Matters

- **"Tests after"** pass immediately, proving nothing — might test the wrong thing
- **"Manual testing"** is ad-hoc with no record, can't re-run
- **"Deleting work is wasteful"** — sunk cost fallacy. Keep unverified code = technical debt
- **TDD IS pragmatic** — finds bugs before commit, prevents regressions, documents behavior, enables safe refactoring

### Red Flags — STOP and Start Over

If you catch yourself:
- Code before test, test after implementation, test passes immediately on first run
- Rationalizing "just this once"
- "Keep as reference" or "adapt existing code"

**All of these mean: Delete code. Start over with TDD.**

### Verification Checklist

- [ ] Every new function/method has a test
- [ ] Watched each test fail before implementing
- [ ] Each test failed for expected reason
- [ ] Wrote minimal code to pass each test
- [ ] All tests pass, output pristine
- [ ] Tests use real code (mocks only if unavoidable)
- [ ] Edge cases and errors covered

---

## Section D: Pre-Commit Code Review

**When to use:** After implementing a feature or bug fix, before `git commit` or `git push`.
**Skip for:** Documentation-only changes, pure config tweaks, or user says "skip verification."

**Core principle:** No agent should verify its own work. Fresh context finds what you miss.

### Step 1 — Get the Diff

```bash
git diff --cached
```

If empty, try `git diff` then `git diff HEAD~1 HEAD`. If diff > 15K chars, split by file:
```bash
git diff --name-only
git diff HEAD -- specific_file.py
```

### Step 2 — Static Security Scan

```bash
# Hardcoded secrets
git diff --cached | grep "^+" | grep -iE "(api_key|secret|password|token)\s*=\s*['\"][^'\"]{6,}['\"]"
# Shell injection
git diff --cached | grep "^+" | grep -E "os\.system\(|subprocess.*shell=True"
# Dangerous eval/exec
git diff --cached | grep "^+" | grep -E "\beval\(|\bexec\("
# SQL injection
git diff --cached | grep "^+" | grep -E "execute\(f\"|\.format\(.*SELECT|\.format\(.*INSERT"
```

### Step 3 — Baseline Tests and Linting

Detect project language, capture baseline failures (stash changes → run → pop), then only NEW failures block the commit.

### Step 4 — Self-Review Checklist

- [ ] No hardcoded secrets, API keys, or credentials
- [ ] Input validation on user-provided data
- [ ] SQL queries use parameterized statements
- [ ] File operations validate paths (no traversal)
- [ ] External calls have error handling
- [ ] No debug print/console.log left behind
- [ ] No commented-out code
- [ ] New code has tests

### Step 5 — Independent Reviewer Subagent

Dispatch a `delegate_task` with the diff and static scan results. The reviewer gets ONLY the diff — no shared context with the implementer:

```python
delegate_task(
    goal="""Independent code review. Return ONLY valid JSON.
    FAIL-CLOSED: security_concerns non-empty → passed=false
    logic_errors non-empty → passed=false
    {
      "passed": true/false,
      "security_concerns": [],
      "logic_errors": [],
      "suggestions": [],
      "summary": "one sentence verdict"
    }""",
    context="Independent code review. Return only JSON verdict.",
    toolsets=["terminal"]
)
```

### Step 6-7 — Evaluate and Auto-Fix

- **All passed:** Proceed to commit
- **Any failures:** Fix agent (max 2 cycles) — spawns a THIRD agent context to fix ONLY reported issues
- **Failed after 2 attempts:** Escalate to user

### Step 8 — Commit

```bash
git add -A && git commit -m "[verified] <description>"
```

### Integration with Other Skills

- **TDD (Section C):** This pipeline verifies TDD discipline — tests exist, tests pass, no regressions
- **Spike (Section A):** Run verification after spike implementation
- **delegate_task:** Use for the independent reviewer phase

---

## Putting It All Together: Full Lifecycle

```
Problem → SPIKE (validate approach) → TDD (build correctly)
    → DEBUGGING (if bugs found) → CODE REVIEW (verify quality) → Commit
```

Each section can be used standalone. When used together, they form a complete quality-assured development pipeline.

## References

- `references/node-inspect-debugger.md` — Node.js debugging with breakpoints, CDP scripting
- `references/web-qa-testing.md` — Systematic web QA methodology

## Pitfalls

- **Spike:** Don't skip decomposition. Don't declare "it works" after one happy-path run. Don't spend time on cleanup — spikes are throwaway.
- **Debugging:** NEVER propose fixes without Phase 1 investigation. The "quick fix" is the most dangerous trap.
- **TDD:** NEVER write production code without a failing test first. "Just this once" is the death of TDD discipline.
- **Code Review:** Always use an independent reviewer subagent. The implementer should not verify their own work.
- **Cross-contamination:** When using all four in sequence, each phase is a fresh mindset. Don't carry implementation bias into review.