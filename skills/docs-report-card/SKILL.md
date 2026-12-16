---
name: docs-report-card
description: "Grade, fix or scaffold a project's documentation so future you and coding agents can trust it. Weighted by project type, built on Diataxis, with checkable rules."
license: MIT
---

# Docs Report Card

Documentation for two readers: the owner six months from now, and the coding agent that opens the project cold. Both read what is there and trust it. So a wrong doc is worse than a missing doc.

This skill has three modes. Pick the mode from the request.

| Mode | Use when the user asks to | Output |
|---|---|---|
| Grade | audit, grade, score, review, or check a project's docs | A scorecard. No edits. |
| Fix | improve, fix, bring up to standard, or update docs | Edits, in priority order, each shown before commit |
| Scaffold | start docs for a new project, or add the standard file set | The standard files, filled from what the project shows |

If a repository has its own guidelines file (for example `DOCS-GUIDELINES.md`, a docs section in `CLAUDE.md` or `AGENTS.md`, or a path the user names), read it first. Its rules win over the defaults below.

## Rule zero

Do not invent facts. If a version, URL, command, backup location or date is not in the project, write a placeholder such as `[BACKUP LOCATION?]` and list it in open questions. Never write that a restore was tested unless the user says it was.

## Step 1: Inventory

Read before you judge. Collect:

- Root files: `README*`, `CLAUDE.md`, `AGENTS.md`, `CHANGELOG*`, `.env.example`, `BACKLOG*`, `REVIEW*`.
- `docs/` and any ADR folder (`docs/decisions/`, `docs/adr/`), API contracts (`openapi.*`), data model docs.
- The latest git tag, the version in `package.json`, `composer.json`, `pyproject.toml` or a `VERSION` file, and the date of the last commit.
- Git state: is it a repo, does it have a remote, are there untracked docs inside it.
- Skip `vendor/`, `node_modules/`, `storage/`, `.git/`, build output and worktree copies.

## Step 2: Name the project type

| Type | Examples |
|---|---|
| Production web app | A deployed app with users and a database |
| Package or library | Code that other projects install |
| Tool or script | A CLI, an MCP server, a local utility |
| Game or static site | A browser game, a static site with no backend data |
| Book or long-form writing | A manuscript, a course, a study guide |
| Concept or plan | An idea with a spec and no build yet |
| Operations project | A household or business task with a plan and a log (a migration, a claim, a cleanup) |

If the type is unclear, pick the closest one and say why in one sentence.

## Step 3: Score the seven dimensions

Score each dimension from 0 to 4: 4 is A, 3 is B, 2 is C, 1 is D, 0 is F.

| Dimension | The reader's question | Typical evidence |
|---|---|---|
| Orientation | What is this, where does it stand, where is everything? | README with what, status, run, and where the docs are; CLAUDE.md or AGENTS.md |
| Tutorial | Can you walk me through a first run? | A getting-started guide with a visible result |
| How-to | How do I run, deploy, release, or fix this? | Local setup, deploy, rollback, release steps |
| Reference | What exactly is supported? | `.env.example`, API contract, data model, CLI or MCP tool list, style sheet for books |
| Explanation | Why is it built this way? | ADRs with context, decision, alternatives, consequences |
| Currency | Do the docs agree with the code and with each other? | README version equals the tag; status lines carry a "last verified" date |
| Operations | Can it be backed up, restored, and watched? | Restore runbook with backup location and last tested date; monitoring notes |

For a book, how-to means the build and publish pipeline. Reference means the style sheet, glossary and chapter conventions.

Currency is the dimension agents care about most. Check every version number, status line and live URL against the tag, the CHANGELOG and the code. Each contradiction costs at least one point.

## Step 4: Weight by type

Weights: Required 3, Expected 2, Optional 1, N/A 0.

| Type | Orient | Tutorial | How-to | Reference | Explain | Currency | Ops |
|---|---|---|---|---|---|---|---|
| Production web app | 3 | 1 | 3 | 3 | 2 | 3 | 3 |
| Package or library | 3 | 3 | 2 | 3 | 2 | 3 | 0 |
| Tool or script | 3 | 0 | 2 | 2 | 1 | 2 | 1 |
| Game or static site | 2 | 0 | 1 | 0 | 1 | 1 | 1 |
| Book | 3 | 0 | 1 | 1 | 2 | 2 | 0 |
| Concept or plan | 2 | 0 | 0 | 0 | 3 | 2 | 0 |
| Operations project | 3 | 0 | 3 | 1 | 1 | 3 | 1 |

Grade = sum(score x weight) / sum(weight). A at 3.5 or above, B at 2.75, C at 2.0, D at 1.0, F below 1.0.

Apply two gates after the average:

1. A production web app grades no higher than C until it has a restore runbook with a recorded test date.
2. A paused project is graded on Orientation and Currency only. It passes Currency only if the README states the pause date, the reason, and what a restart would take.

## Step 5: Report (Grade mode)

Give, in this order:

1. One line: type, grade, score, and the single biggest risk.
2. A table: dimension, weight, score, one sentence of evidence each.
3. Contradictions: every place where two docs, or a doc and the code, disagree. Quote both sides.
4. Fix list: the changes that raise the grade most, Required dimensions first, contradictions before additions.
5. Open questions for every fact the project does not show.

Do not edit files in Grade mode.

## Step 6: Fix and Scaffold

Work in priority order: contradictions, then missing Required docs, then Expected docs. Show each change before you commit it. Keep changes small and in the project's existing voice.

### The standard file set for code projects

| File | Contents |
|---|---|
| `README.md` | What it is, Status block, Run it locally, Where the docs are |
| `CLAUDE.md` or `AGENTS.md` | Where authority lives, Rules, Commands, Release, Known traps |
| `CHANGELOG.md` | Keep a Changelog format, one entry per release |
| `.env.example` | Every variable, no secrets, one comment each |
| `docs/deployment.md` | Deploy and roll back |
| `docs/restore.md` | Production apps: backup location, restore steps, last tested date |
| `docs/decisions/NNNN-title.md` | One ADR per decision that changed architecture, stack or scope |

Add only what the type needs. A game does not need `docs/restore.md`. A concept needs a README and its decisions, not a deployment guide.

### README status block

```markdown
## Status

**Version:** v1.4.0 (matches the latest git tag)
**Live:** https://example.com
**Last verified:** YYYY-MM-DD
```

### "Where authority lives"

Put this section first in `CLAUDE.md` or `AGENTS.md`. It names the one place each fact is kept: the version in the tag and CHANGELOG, the API in the contract, the schema in migrations, private business records outside git with their location. Other docs link to that place. They do not copy the value.

### Restore runbook skeleton

```markdown
# Restore

**Last tested:** [DATE?] by [WHO?]

## Where backups are
- Database: [PROVIDER AND SCHEDULE?]
- Uploaded files: [LOCATION?]
- Secrets and .env: [LOCATION?]

## Restore steps
1. ...

## Verify
- [What proves the restore worked?]
```

## Rules to check

Report each broken rule in Grade mode. Fix it in Fix mode.

1. Every project shall have a `README.md` at its root that states what it is, its status, and where its docs are.
2. When a release is tagged, the README status block and the CHANGELOG shall be updated in the same commit.
3. Every status statement shall carry a "last verified" date.
4. Every production web app shall have a restore runbook with the date of the last tested restore.
5. Every project shall be in version control with a remote that is not on the owner's machine.
6. Where a doc is inside a repository but not tracked, it shall be committed or ignored with a reason.
7. If a fact is maintained elsewhere, the doc shall link to the source and shall not copy the value.
8. If a project is paused, the README shall start with the pause date, the reason, and what a restart takes.
9. When a decision changes architecture, stack or scope, it shall be recorded as an ADR.

## Many projects at once

When the user asks to grade a portfolio, inventory every project first, then score. Return one table sorted by grade, with type, grade, score, the seven scores (use a dot for N/A), and the main finding. End with the cross-cutting patterns: the gaps that repeat across projects matter more than any one grade.

## Writing style for the docs you write

Short sentences. One action per step. Conditions before commands. Name things exactly: file paths, commands, versions. If the ste-ears-writing skill is installed, use it for procedures and rules.
