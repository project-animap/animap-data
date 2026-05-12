# Changelog

This file tracks dataset-wide changes, including schema version bumps and
notable data changes. Per-snapshot counts belong in the corresponding GitHub
release notes.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Schema versions use the integer value in `meta.schema_version`.

## [Unreleased]

## schema v1 - Initial release

Initial public schema release.

- Six single-language JSON files: `en`, `ja`, `zh-Hans`, `zh-Hant`, `fr`,
  `ko`. No cross-language fallback.
- Subjects, episodes, locations and scene references, with stable
  identifiers and attribution preserved.
