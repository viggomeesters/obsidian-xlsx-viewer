# Changelog

## [0.2.2] - 2026-12-15

- Fix: the filter field no longer loses focus after each keystroke; typing now redraws only the table below the header (#13, reported by @tranpbui).
- Update the bundled-dependency tree: `unzipper` 0.12.5 (outside the advisory range flagged by the community scan); dev tooling audit fixes.

## 0.2.1 - 2026-11-16

- Maintenance verification for Obsidian 1.15.1 on macOS desktop.
- Add reproducible official Obsidian lint checks; no runtime code change.

## 0.2.0 - 2026-11-10

- Add read-only OpenDocument Spreadsheet (.ods) viewing with bounded parsing and preview warnings.

## 0.1.1 - 2026-10-25

- Cross-platform production build.
- Current Community installation documentation.


All notable changes to XLSX Viewer are documented here.

## 0.1.0 - 2026-06-07

- Initial local release.
- Add read-only `.xlsx` workbook view.
- Add sheet tabs, sticky headers, row numbers, search/filter, and workbook summary.
- Add empty sheet, malformed workbook, and large-file render-cap states.
- Show cached/formatted cell values without evaluating formulas or writing files.
