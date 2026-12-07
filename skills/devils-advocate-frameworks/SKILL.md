---
name: devils-advocate-frameworks
description: >
  Reference frameworks for a devil's-advocate pass over an existing review or assessment.
  Use when you want to challenge initial conclusions, surface blind spots, test alternative explanations,
  or pressure-test the strength of evidence in a code, architecture, or incident review; do not use it as
  a standalone first-pass review skill or for style-only cleanup.
metadata:
  version: 1.1.0
  category: review
  tags: [review, critical-thinking, devils-advocate, frameworks]
---

# Devil's Advocate Frameworks

Reference material for structured critical thinking during code reviews.

## Files

| File                        | Purpose                                                |
| --------------------------- | ------------------------------------------------------ |
| `questioning-frameworks.md` | Steel-manning, pre-mortem, inversion, Socratic probing |
| `blind-spots.md`            | 11 categories of engineering blind spots               |
| `ai-blind-spots.md`         | 12 AI/LLM-specific blind spots to check against        |

## Usage

Use this skill when:

- a review already has an initial assessment and you want a devil's-advocate pass
- you need structured prompts to challenge assumptions, evidence quality, and missed failure modes
- an AI or human reviewer should pause before finalizing findings

Do not use this skill when:

- the user wants a first-pass code review or bug triage
- the task is implementation, refactoring, or style cleanup

## Inputs

| Input                | Description                                                         |
| -------------------- | ------------------------------------------------------------------- |
| `initial assessment` | Existing findings, notes, or hypotheses to challenge                |
| `review scope`       | PR, repository, service, design doc, or incident being reconsidered |
| `available evidence` | Diff hunks, files, logs, docs, or comments the reviewer can cite    |

## How to Apply

1. List the findings under challenge (with their severity and evidence).
2. For each finding, use `questioning-frameworks.md` (steel-man, pre-mortem, inversion,
   Socratic probing) to test whether the evidence really supports the claim.
3. Scan `blind-spots.md` and, for AI-written or AI-reviewed changes, `ai-blind-spots.md` for
   anything the initial review missed.

## Output

Devil's Advocate has **no numeric score**. Produce prose notes with one verdict per finding:

- **Upheld** — evidence holds; keep the finding and its severity.
- **Downgraded** — real but overstated; give the new severity and why.
- **Overturned** — evidence does not support it; drop it and say why.

Then list any **new concerns** surfaced from the blind-spot catalogues, each with concrete
evidence. A new concern without evidence is a question for the author, not a finding.
