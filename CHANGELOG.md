# Changelog

This file tracks dataset-wide changes, including schema version bumps and
notable data changes. Per-snapshot counts belong in the corresponding GitHub
release notes.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Schema versions use the integer value in `meta.schema_version`.

## [Unreleased]

## schema v1 - Initial release

Initial public schema release.

- Six per-language JSON files: `en`, `ja`, `zh-Hans`, `zh-Hant`, `fr`, `ko`
- Stable identifiers: `bangumi_id` for subjects, 8-char string `id` for
  locations, composite `<bangumi>:<type>[:vol<N>]:<number>` for episodes
- Images: flat `{size -> storage_key}` map relative to `meta.cdn_base_url`
- Attribution preserved on scene references via `source_name` /
  `source_url`
