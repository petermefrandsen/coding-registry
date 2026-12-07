# coding-registry

A registry of reusable agent skills and GitHub agentic workflows (gh-aw).

## Layout

```
skills/<skill-name>/SKILL.md   # skill definition (frontmatter + instructions)
skills/<skill-name>/README.md  # one-paragraph summary
skills/<skill-name>/*.md       # optional reference files the skill loads
gh-aw/<workflow>.md            # gh-aw workflow source
```

## Review skills

| Skill                                                                  | What it does                                                                 |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| [`code-review-suite`](skills/code-review-suite/SKILL.md)               | Runs all review skills below; `full` or `gated` mode; one 0-10 verdict.       |
| [`code-quality-review`](skills/code-quality-review/SKILL.md)           | Correctness, security, clarity, maintainability, error handling, performance. |
| [`test-review`](skills/test-review/SKILL.md)                           | Coverage, assertions, test design, mocking, edge cases, CI readiness.         |
| [`code-stress-review`](skills/code-stress-review/SKILL.md)             | Load, concurrency, resources, failure recovery, degradation, backpressure.    |
| [`architecture-review`](skills/architecture-review/SKILL.md)           | Structure, scalability, security design, APIs, dependencies, operations.      |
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

Gated order: code quality → tests → stress → architecture → documentation. Severe, cheap,
diff-local checks run first so the gate fails fast on what matters most; broad, costlier,
lower-severity checks run last. A failing step gets a devil's-advocate challenge before the
gate stops, so it does not stop on a false positive.

## Workflows

| Workflow                                  | What it does                                                                                       |
| ----------------------------------------- | -------------------------------------------------------------------------------------------------- |
| [`daily-review`](gh-aw/daily-review.md)   | Weekdays: runs `code-review-suite` in full mode over the last 24h of default-branch commits and opens at most one validated fix PR. |

To use a workflow, copy it to `.github/workflows/` in the target repository, install the
skills it lists under `.agents/skills/`, and run `gh aw compile` to produce the `.lock.yml`.
