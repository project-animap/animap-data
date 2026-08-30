# Changelog

This file tracks dataset-wide changes, including schema version bumps and
notable data changes. Per-snapshot counts belong in the corresponding GitHub
release notes.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Schema versions use the integer value in `meta.schema_version`.

## [Unreleased]

### Added

- `locations[].source_name` (optional): contributor credit
  `<username>@animap` for locations created by Animap users.
- `scene_references[].source_name` may now be `<username>@animap` for
  user-contributed scene references that have no external source; an
  external source keeps precedence. A deleted account degrades to the bare
  `animap`. Additive only — `meta.schema_version` stays `1`.

### Fixed

- `schema/v1.schema.json` now declares `scene_references[].page`, which
  snapshots have carried since the page-number export; validators that
  rejected it as an unknown property will pass again.

## schema v1 - Initial release

Initial public schema release.

- Six single-language JSON files: `en`, `ja`, `zh-Hans`, `zh-Hant`, `fr`,
  `ko`. No cross-language fallback.
- Subjects, episodes, locations and scene references, with stable
  identifiers and attribution preserved.
