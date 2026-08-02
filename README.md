# independent-review

A [Claude Code](https://docs.claude.com/en/docs/claude-code) plugin holding a single skill: a **read-only codebase reviewer**. It analyzes a project across code quality, architecture & design, performance, security, testing, and documentation, then produces a structured findings report ranked by severity and ROI. It **never modifies, refactors, or rewrites the code** — code appears only as short illustrative snippets supporting a recommendation.

## Install

Install through the marketplace (not by cloning this repo directly):

```bash
/plugin marketplace add HappypsychoX/Skills-Marketplace
/plugin install independent-review@skills-marketplace
```

## Usage

Once installed, the skill triggers when you ask for a code review, codebase audit, architecture or security assessment, technical-debt analysis, or production-readiness check. It reports findings; it does not change your code.

## Layout

```
.claude-plugin/plugin.json                # plugin manifest (name, version)
skills/independent-review/SKILL.md        # the skill (frontmatter + instructions)
skills/independent-review/CHANGELOG.md    # per-skill changelog
```

## Versioning & changelog

The skill carries a SemVer version as a bracketed `[vMAJOR.MINOR.PATCH]` prefix at the start of its `SKILL.md` frontmatter `description`. **Every edit to `SKILL.md` bumps the version**, and `plugin.json` `version` is kept in **lockstep** with that description tag (the description version is the single source of truth). Each bump adds an entry to the [changelog](skills/independent-review/CHANGELOG.md) in the same commit. See [CLAUDE.md](CLAUDE.md) for the full conventions.
