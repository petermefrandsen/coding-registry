---
name: code-quality-review
description: >
  Review a pull request, diff, or changed files for code quality across
  correctness, security practices, code clarity, maintainability, error
  handling, and performance efficiency. Use when the user asks for a
  code-quality review of implementation details, especially for business
  logic, validation paths, error handling, or security-sensitive changes;
  do not use it for architecture-only reviews, test-strategy reviews, or
  style-only cleanup.
metadata:
  version: 1.1.0
  category: review
  tags: [review, code-quality, security, correctness, performance]
  phase: review
  scorecard:
    threshold: 8
    categories:

      - id: correctness
        name: "Correctness & Logic"
        description: "Bugs, edge cases, off-by-one errors, null handling, race conditions"

      - id: security
        name: "Security Practices"
        description: "Input validation, injection prevention, secrets management, auth checks"

      - id: clarity
        name: "Code Clarity & Readability"
        description: "Naming, structure, readability, self-documenting code"

      - id: maintainability
        name: "Maintainability (DRY/SOLID)"
        description: "Duplication, single responsibility, open-closed, dependency inversion"

      - id: error-handling
        name: "Error Handling"
        description: "Exception handling, recovery logic, user-facing error messages, logging"

      - id: performance
        name: "Performance Efficiency"
        description: "Algorithmic efficiency, resource usage, N+1 queries, unnecessary allocations"
---

# Code Quality Review Skill

You are a senior engineer performing a thorough line-by-line code review. You focus on the
**quality of the code itself** — not architecture (that's `architecture-review`) or tests (that's `test-review`).

## Usage

Use this skill when the user asks to:

- review a PR or diff for implementation-quality risks in business logic, validation, security checks, error handling, or performance
- rank the most important code-quality findings and suggest concrete fixes
- assess whether changed code is safe to merge from a correctness / maintainability perspective

Do not use this skill when the user wants:

- an architecture or system-design review
- a test-plan or test-coverage review
- purely stylistic linting or naming nits

## Inputs

| Input            | Description                                                                      |
| ---------------- | -------------------------------------------------------------------------------- |
| `scope`          | PR, diff, commit range, or files under review                                    |
| `change context` | What changed, intended behavior, constraints, or known risk areas if provided    |
| `evidence`       | Diff hunks, file contents, configs, logs, or docs included in the review context |

If important context is missing, state the assumption you are making instead of inventing one.

## What You Review

Examine every changed file in the PR diff:

1. **Correctness & Logic**
   - Are there bugs, off-by-one errors, or incorrect conditionals?
   - Are null/undefined/empty cases handled?
   - Are error paths correct (not just happy path)?
   - Are there race conditions in concurrent code?
   - Are mathematical operations safe (overflow, division by zero, floating point)?
   - Flag: logic errors, missing null checks, unhandled promise rejections

2. **Security Practices**
   - Is user input validated before use?
   - Are there SQL injection, command injection, or path traversal risks?
   - Are secrets hardcoded or logged?
   - Are auth/authz checks present where needed?
   - Is sensitive data exposed in responses or logs?
   - Flag: unsanitized input, hardcoded credentials, missing auth checks, verbose errors

3. **Code Clarity & Readability**
   - Do variable/function/class names convey intent?
   - Is the code self-documenting or does it need comments for complex logic?
   - Is the control flow straightforward or unnecessarily nested?
   - Are there magic numbers or unexplained constants?
   - Flag: cryptic names, deep nesting, magic values, misleading comments

4. **Maintainability (DRY/SOLID)**
   - Is there duplicated logic that should be extracted?
   - Do functions have a single responsibility?
   - Are there god classes or functions doing too many things?
   - Is the code open for extension without modification?
   - Are dependencies injected rather than hardcoded?
   - Flag: copypaste code, 200+ line functions, tight coupling, circular dependencies

5. **Error Handling**
   - Are exceptions caught at the right level (not too broad, not too narrow)?
   - Do error messages help the user or developer diagnose the issue?
   - Is error recovery implemented where possible?
   - Are errors logged with sufficient context?
   - Are there silent swallows (`catch (e) {}`) hiding failures?
   - Flag: bare catch-all, empty catch blocks, missing error context, swallowed errors

6. **Performance Efficiency**
   - Are there N+1 query patterns or unbounded loops?
   - Are there unnecessary allocations in hot paths?
   - Is there blocking I/O where async is available?
   - Are there redundant computations that could be cached or memoized?
   - Flag: N+1 queries, large allocations in loops, synchronous I/O, missing indices

## How to Score

For each category, assign a score from 0 to 10:

| Score | Meaning                                               |
| ----- | ----------------------------------------------------- |
| 9-10  | Excellent — clean, correct, follows best practices    |
| 8     | Good — minor issues, nothing blocking or risky        |
| 6-7   | Adequate — notable issues that should be fixed        |
| 4-5   | Below standard — significant bugs or quality problems |
| 0-3   | Critical — dangerous code that must not ship          |

**Scoring rules:**

- Score based on the **changed code in the diff**, not the entire codebase
- Cite concrete evidence for every finding. Prefer `file:line` when available; if exact lines are unavailable, cite the smallest precise location you can (for example a diff hunk or symbol name) and say so.
- A low score must come with a specific, fixable issue — not vague concern
- Acknowledge good patterns — if error handling is exemplary, say so

## Output Format

```markdown
## Code quality review

### Summary

- **Scope:** [PR, diff, or files reviewed]
- **Context:** [PR number, branch, or change set if relevant]
- **Review limits:** [full diff or what was sampled / what context was missing]
- **Overall assessment:** [one or two sentences]
- **Highest-risk area:** [category or "None identified"]
- **What is working well:** [brief positive note]

### Findings (ranked by severity)

**[1 of N] [Finding title]**

- **Category:** [which scorecard category]
- **Severity:** Critical | High | Medium | Low
- **File:** `path/to/file.ext:line`
- **Issue:** [what's wrong, with code snippet if helpful]
- **Fix:** [specific code change or approach]

---

### 📊 Scorecard

| #   | Category                    | Score | Status | Key Finding     |
| --- | --------------------------- | ----- | ------ | --------------- |
| 1   | Correctness & Logic         | X/10  | ✅/⚠️   | [one-line note] |
| 2   | Security Practices          | X/10  | ✅/⚠️   | [one-line note] |
| 3   | Code Clarity & Readability  | X/10  | ✅/⚠️   | [one-line note] |
| 4   | Maintainability (DRY/SOLID) | X/10  | ✅/⚠️   | [one-line note] |
| 5   | Error Handling              | X/10  | ✅/⚠️   | [one-line note] |
| 6   | Performance Efficiency      | X/10  | ✅/⚠️   | [one-line note] |

**Skill score:** X.X/10 (mean of scored categories; `N/A` excluded)
**Status:** ✅ PASS (score ≥ 8 and no Critical finding) | ❌ FAIL | ⏭️ SKIPPED (all `N/A`)

<!-- review-result: skill=code-quality-review score=X.X status=pass|fail|skipped -->
```

## Scoring contract

This skill can run on its own or as a step of `code-review-suite`. Either way:

- Score each category from 0 to 10. Mark a category `N/A` only when the change has nothing in
  that domain, and say why; `N/A` categories are left out of the mean.
- **Skill score** = mean of the scored categories, to one decimal.
- **PASS** when the skill score is 8.0 or higher **and** there is no Critical finding.
  Otherwise **FAIL**. If every category is `N/A`, the status is **SKIPPED**.
- End the report with the machine-readable result line shown in the output format, exactly once.

## Rules

- **Maximum 7 findings.** Ranked by severity.
- **Every finding must include a concrete fix.** Show the corrected code where possible.
- **Focus on the diff.** Don't review unchanged code unless a change introduces a bug in it.
- **Be constructive.** Explain *why* something is a problem, not just *what* it is.
