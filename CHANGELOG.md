# Changelog

All notable changes to this site are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## 2026-11-30

### Fixed

- Set `timezone: America/Los_Angeles` in `_config.yml`. GitHub Pages was building in UTC, so posts timestamped in the Pacific evening were published under the next day's date and URL.

### Changed

- Pinned the Claude Managed Agents post to its already-published URL (`/2026/11/24/claude-managed-agents.html`) with an explicit `permalink`, so existing links keep working after the timezone fix.
- Excluded `CHANGELOG.md` from the published site.
