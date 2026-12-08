# Changelog

All notable changes to this project are documented in this file.

## [Unreleased]

## [1.0.8] - 2026-12-08

### Fixed

- Sync no longer overwrites an unrelated note that shares an OpenWhispr id. Ids
  restart at 1 when you switch OpenWhispr account or backend, so a new note
  used to replace an older synced note with the same id, keeping the old
  filename. A synced file now matches only when `created_at` also agrees;
  otherwise the note is written to a new file.

## [1.0.7] - 2026-07-19

- Changes based on Obsidian plugin submission review

## [1.0.6] - 2026-07-19

- Changes based on Obsidian plugin submission review

## [1.0.5] - 2026-07-19

Initial release.

### Added

- Initial release of OpenWhispr Sync plugin
- Basic sync functionality for OpenWhispr notes
- Frontmatter with metadata support