# coding-registry

A registry of reusable agent skills.

## Layout

```
skills/<skill-name>/SKILL.md   # skill definition (frontmatter + instructions)
skills/<skill-name>/README.md  # one-paragraph summary
skills/<skill-name>/*.md       # optional reference files the skill loads
```

## Review skills

| Skill                                                                  | What it does                                                                 |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| [`code-review-suite`](skills/code-review-suite/SKILL.md)               | Runs all review skills below; `full` or `gated` mode; one 0-10 verdict.       |
| [`architecture-review`](skills/architecture-review/SKILL.md)           | Structure, scalability, security design, APIs, dependencies, operations.      |
| [`code-quality-review`](skills/code-quality-review/SKILL.md)           | Correctness, security, clarity, maintainability, error handling, performance. |
| [`test-review`](skills/test-review/SKILL.md)                           | Coverage, assertions, test design, mocking, edge cases, CI readiness.         |
| [`code-stress-review`](skills/code-stress-review/SKILL.md)             | Load, concurrency, resources, failure recovery, degradation, backpressure.    |
| [`documentation-review`](skills/documentation-review/SKILL.md)         | API docs, why-comments, setup guides, change notes, design rationale.         |
| [`devils-advocate-frameworks`](skills/devils-advocate-frameworks/SKILL.md) | Unscored challenge pass over findings (upheld / downgraded / overturned). |

### Scoring

Every scored review uses the same contract: categories 0-10, skill score = mean of scored
categories (one decimal, `N/A` excluded), **pass = score ≥ 8 and no Critical finding**. The
suite's overall score is the mean of the sub-skills that ran, and it passes only if every
sub-skill that ran passed. Each report ends with a machine-readable HTML comment
(`review-result` per skill, `code-review-suite` for the suite) for CI to parse.

### Modes

- **Full** — run every sub-review, challenge all findings, report everything.
  _"Run a full code review of this PR."_
- **Gated** — run sub-reviews in order and stop at the first confirmed failure.
  _"Gate this branch with the code review suite."_

Gated order: architecture → code quality → tests → stress → documentation. Architecture
goes first because a design rework changes the code every later review looks at; then
severe, diff-local checks; documentation last. A failing step gets a devil's-advocate
challenge before the gate stops, so it does not stop on a false positive.
