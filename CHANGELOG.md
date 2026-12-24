# Changelog

All notable changes to this pack are documented here. Format follows Keep a
Changelog, loosely.

## [1.2.1] - 2026-12-24

- README now shows how to call a skill by name with `$`. Codex now starts with skill names only, so a plain request can miss the right skill.

## [1.2.0] - 2026-10-12

Refresh.

### Changed
- 6 skills: stub examples replaced with labelled illustrative examples; tagged decision rules added. Homes: 2x target CPA floor in `ad-budget-leak-finder`, count-gap bands in `tracking-signal-health-check`.
- Fixed an example: 8 conversions on $900 is a CPA of $112.50, not $113.
- README: paste note added.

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
