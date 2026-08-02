# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A single **Claude Code plugin** holding one skill, `independent-review`, intended to be indexed by a Skills-Marketplace (which references this repo via a `github` plugin `source`). There is no application, build system, or test suite — the deliverable is the skill itself.

The skill lives as a plain `SKILL.md`: Markdown with a YAML frontmatter block (`name`, `description`) followed by the instruction body. The `description` is what a Claude agent matches against to decide when to invoke the skill, so it is written as a trigger-phrase-rich summary, not marketing prose.

```
.claude-plugin/plugin.json                # plugin manifest (name, version)
skills/independent-review/SKILL.md        # the skill — edit here
skills/independent-review/CHANGELOG.md    # per-skill changelog
```

The skill under `skills/` is auto-discovered — it is not listed in `plugin.json`.

## What the skill does

`independent-review` is a **read-only, advisory codebase reviewer**. It analyzes the provided code across six areas — code quality, architecture & design, performance, security, testing, and documentation — and emits a fixed-structure report: Executive Summary, Strengths, Findings (Title / Category / Severity / Location / Description / Why it matters / Potential impact / Recommendation), Priority Recommendations (ranked by ROI with effort estimates), and Overall Assessment.

**This skill is strictly read-only against the codebase.** It must **never** modify, rewrite, refactor, or generate replacement code. Code may appear only as short illustrative snippets that support a recommendation — never a full-file rewrite. It also must not speculate beyond the available code; missing information is stated as a limitation rather than assumed. Keep this analysis-only boundary explicit and intact when editing the skill.

## Conventions to preserve when editing the skill

### Versioning

The skill carries a SemVer version as a bracketed prefix at the very start of its `SKILL.md` frontmatter `description`:

```
[vMAJOR.MINOR.PATCH] <existing trigger-phrase description…>
```

**Every edit to `SKILL.md` bumps the version — no silent changes.** Bump by impact:

| Part | Bump when… |
| --- | --- |
| **MAJOR** | A breaking behavior change — the read-only boundary moves, the report structure changes incompatibly, or a review area is removed/renamed. |
| **MINOR** | A backward-compatible capability, new review dimension, or new trigger phrases are added. |
| **PATCH** | Wording, clarifications, or instruction fixes with no behavioral change. |

**Keep `plugin.json` `version` in lockstep with the description tag**, using the description version as the single source of truth: on every skill edit, set both the `SKILL.md` `[vX.Y.Z]` and `plugin.json` `version` to the same bumped SemVer. This repo is one skill per plugin, so one honest number is clearer than two, the `/plugin` picker shows the version the skill advertises, and — because a static unchanged `plugin.json` `version` means installers don't receive the update — tying the plugin bump to the mandatory description bump guarantees a skill change can't ship without moving the version that gates delivery.

### Changelog

`skills/independent-review/CHANGELOG.md` follows [Keep a Changelog](https://keepachangelog.com/) style, newest first. **Every version bump adds an entry in the same commit as the `SKILL.md`/`plugin.json` change** — no version moves without one:

```markdown
## [X.Y.Z] — YYYY-MM-DD
- **Changed/Added/Removed/Fixed:** <one line per change>
```

- The heading version must equal the new `[vX.Y.Z]` description tag and `plugin.json` `version` — all three move together.
- MAJOR changes go under **Changed**/**Removed**, MINOR under **Added**/**Changed**, PATCH under **Fixed**/**Changed**.
- Keep entries user-facing: describe what the skill now does differently, not the wording diff.

### Triggering surface

The `description` frontmatter is a triggering surface: when adding capabilities, **extend** its trigger phrases rather than shortening it.
