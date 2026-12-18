# Web QA Testing (Dogfood)

Systematic exploratory QA testing of web applications using the browser toolset. Navigate the application, interact with elements, capture evidence, and produce a structured bug report.

## When to Use

- User asks to "test this website" or "find bugs" in a web app
- Before a release or after significant UI changes
- Need a structured, reproducible QA process

## Prerequisites

- Browser toolset (browser_navigate, browser_snapshot, browser_click, browser_type, browser_vision, browser_console, browser_scroll, browser_back, browser_press)

## 5-Phase Workflow

### Phase 1: Plan

1. Create output directory: `{output_dir}/screenshots/` and `{output_dir}/report.md`
2. Identify testing scope based on user input
3. Build a rough sitemap:
   - Landing/home page
   - Navigation links (header, footer, sidebar)
   - Key user flows (sign up, login, search, checkout)
   - Forms and interactive elements
   - Edge cases (empty states, error pages, 404s)

### Phase 2: Explore

For each page or feature:

1. **Navigate:** `browser_navigate(url)`
2. **Snapshot:** `browser_snapshot()` to understand DOM structure
3. **Console check:** `browser_console(clear=true)` — do this after every navigation and interaction
4. **Visual assessment:** `browser_vision(question="Describe layout, visual issues, accessibility concerns", annotate=true)` — `annotate=true` overlays numbered labels on interactive elements
5. **Test interactive elements:** click buttons, fill forms, test keyboard navigation, scroll
6. **After each interaction:** check console errors, visual changes, expected vs actual behavior

### Phase 3: Collect Evidence

For every issue found:
1. Screenshot: `browser_vision(question="Capture the issue")` — save the screenshot_path
2. Record: URL, steps to reproduce, expected behavior, actual behavior, console errors, screenshot path
3. Classify by:
   - **Severity:** Critical / High / Medium / Low
   - **Category:** Functional / Visual / Accessibility / Console / UX / Content

### Phase 4: Categorize

1. Review all collected issues
2. Deduplicate — merge same bugs manifesting in different places
3. Assign final severity and category
4. Sort by severity (Critical first)
5. Count by severity and category for executive summary

### Phase 5: Report

Generate structured report using the template below:

```markdown
# QA Report: [App Name]

## Executive Summary
- Total issues found: N
- By severity: Critical N, High N, Medium N, Low N
- Testing scope: [what was tested]

## Issues

### Issue #1: [Title]
- **Severity:** [Critical/High/Medium/Low]
- **Category:** [Functional/Visual/Accessibility/UX]
- **URL:** [where observed]
- **Description:** [what's wrong]
- **Steps to Reproduce:**
  1. ...
  2. ...
- **Expected:** [what should happen]
- **Actual:** [what actually happens]
- **Screenshot:** MEDIA:<path>
- **Console errors:** [any JS errors]

### Issue #2: ...
```

## Issue Severity Quick Reference

| Severity | Definition |
|----------|------------|
| Critical | Blocks core functionality, data loss, security vulnerability |
| High | Major feature broken, significant UX degradation |
| Medium | Non-critical bug, affects secondary flows |
| Low | Cosmetic issue, minor visual glitch, enhancement |

## Issue Category Reference

| Category | Examples |
|----------|----------|
| Functional | Feature doesn't work, wrong behavior, broken links |
| Visual | Layout broken, wrong colors, overlapping elements |
| Accessibility | Missing alt text, low contrast, no keyboard nav |
| Console | JavaScript errors, API failures |
| UX | Confusing flow, unclear labels, poor feedback |
| Content | Typos, wrong copy, missing translations |

## QA Tips

- **Always check `browser_console()` after navigating and after significant interactions** — silent JS errors are high-value findings
- **Use `annotate=true`** when you need to reason about interactive element positions
- **Test with both valid and invalid inputs** — form validation bugs are common
- **Scroll through long pages** — content below the fold may have rendering issues
- **Test navigation flows** — click through multi-step processes end-to-end
- **Check responsive behavior** — note any layout issues visible in screenshots
- **Don't forget edge cases:** empty states, very long text, special characters, rapid clicking
