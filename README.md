# Docs Report Card

A Claude skill that grades, fixes and scaffolds a project's documentation for the two readers who matter most today: you, six months from now, and the coding agent that opens your repo cold.

By Ryan Grissinger, [Polaris Pixels](https://polarispixels.com).

## Why this one

Good skills already exist that write Diátaxis docs or flag doc drift. This one grades. It tells you how far each project's docs are from what that kind of project needs, and what to fix first.

Most documentation advice uses one bar for everything. A browser game and a production app with a database do not need the same docs. This skill names the project type first, then weights seven dimensions by what that type needs.

1. **Built on Diátaxis, extended for real projects.** Tutorial, how-to, reference and explanation, plus orientation (README and CLAUDE.md or AGENTS.md) and operations (backup, restore, monitoring).
2. **Weighted by project type.** Seven types, from production web app to book to concept, each with Required, Expected, Optional and N/A dimensions.
3. **Currency first.** An agent trusts what it reads, so a stale README is worse than none. The skill checks every version, status line and URL against the git tag, the CHANGELOG and the code, and quotes each contradiction.
4. **Hard gates.** A production web app cannot grade above C without a restore runbook that records when the restore was last tested.
5. **Never invents facts.** Missing versions, backup locations and dates become placeholders such as `[BACKUP LOCATION?]` and open questions.

It came out of grading 59 real projects. The most common gap by far: production apps with no documented way to restore their database.

## Install

### Claude Code (plugin)

```
/plugin marketplace add polarispixels/docs-report-card
/plugin install docs-report-card@polarispixels
```

### Claude Code (manual)

```bash
git clone https://github.com/polarispixels/docs-report-card.git
mkdir -p ~/.claude/skills
cp -r docs-report-card/skills/docs-report-card ~/.claude/skills/
```

Use `.claude/skills/` inside a repository instead to share it with your team.

### Claude.ai and the Claude desktop app

1. Download `docs-report-card.zip` from the [latest release](https://github.com/polarispixels/docs-report-card/releases/latest).
2. Go to **Settings > Capabilities** and make sure Skills are turned on.
3. Under **Skills**, choose **Upload skill** and select the zip.

## Use

- "Grade the docs in this repo."
- "Fix the docs here to the standard. Start with the contradictions."
- "Scaffold docs for this new project."
- "Grade every project in ~/code and give me one table."

Grade mode never edits. Fix mode shows each change before it commits. See [examples/sample-grade-report.md](examples/sample-grade-report.md).

## Your own rules win

If your repo has its own guidelines (a `DOCS-GUIDELINES.md`, a docs section in `CLAUDE.md` or `AGENTS.md`, or a path you name), the skill reads it first and follows it over the defaults.

## Pairs well with

[ste-ears-writing](https://github.com/polarispixels/ste-ears-writing): this skill decides which docs exist and what job each does; STE + EARS decides how each sentence and requirement reads.

## Credits

The four documentation forms come from [Diátaxis](https://diataxis.fr/) by Daniele Procida. No affiliation or endorsement is implied.

## License

MIT
