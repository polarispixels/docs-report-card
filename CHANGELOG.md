# Changelog

All notable changes to this project are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses [Semantic Versioning](https://semver.org/).

## [1.0.1] - 2026-12-16

### Changed

- The release zip is now a full plugin (`.claude-plugin/plugin.json` plus the skill), so claude.ai shows the plugin's own version number instead of its upload counter.
- The plugin shows as "Docs Report Card" in Claude's UI (`displayName` in `plugin.json`).
- The marketplace manifest now has a description.
- README: claude.ai install steps now point to **Settings > Plugins > Add > Upload plugin**.

### Added

- `.gitignore` ignores `*.zip` so a release build is never committed.

## [1.0.0] - 2026-12-16

### Added

- First public release.

[1.0.1]: https://github.com/polarispixels/docs-report-card/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/polarispixels/docs-report-card/releases/tag/v1.0.0
