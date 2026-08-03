# Changelog

All notable changes to this pack are documented here. Format follows Keep a
Changelog, loosely.

## [1.1.0] - 2026-08-03

### Fixed
- Install command now also copies `references/`, which every skill reads via
  `../references/` relative paths. Before this fix the documented install left
  those paths dangling.
- Install command note states what lands on disk: 9 folders (7 skills, the
  `parallel-marketing-sweep` orchestrator, and `references/`).

### Added
- This changelog.

## [1.0.0] - 2026-07-22

### Added
- Initial public release: 7 marketing skills for GPT-5.6 Sol plus the
  `parallel-marketing-sweep` orchestrator, with shared `references/` and a
  validator script.
