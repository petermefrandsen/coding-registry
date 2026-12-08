# Code review suite

Runs every review skill above in a fixed order and returns one 0-10 verdict. `full` mode runs everything; `gated` mode stops at the first sub-review that fails. 8 or higher passes.

## Usage

- Source definition: `skills/code-review-suite/SKILL.md`
- APM-compatible clients deploy that source file into their own target-specific skill directories when installed.
