# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`independent-review` is a **Claude skill** that reviews codebases and reports
findings. It is content, not an application — there is no build step, no
dependencies, and no test suite.

- `skilltext.md` — the core prompt/skill definition. This is the substance of
  the project: it instructs a reviewer persona to analyze a codebase across six
  areas (Code Quality, Architecture & Design, Performance, Security, Testing,
  Documentation) and emit a structured report.
- `README.md` — one-line description of the skill.

## The skill's own contract

`skilltext.md` defines a reviewer that is strictly **read-only and advisory**:

- Analyze the provided codebase only; do not modify, rewrite, or refactor it.
- Code snippets are allowed only as short illustrative examples supporting a
  recommendation — never full-file rewrites.
- Output follows a fixed structure: Executive Summary, Strengths, Findings
  (Title / Category / Severity / Location / Description / Why it matters /
  Potential impact / Recommendation), Priority Recommendations, Overall
  Assessment.
- State limitations explicitly rather than speculating beyond the available code.

If you edit `skilltext.md`, preserve this read-only, structured-report contract
unless the user explicitly asks to change it.

## Working here

- This is a documentation/prompt repo — changes are almost always edits to
  Markdown files. Keep prose clear and consistent with the existing style.
- There is nothing to build, run, or test. Do not add tooling, dependencies, or
  CI unless the user asks for it.
- Commit or push only when the user requests it.
