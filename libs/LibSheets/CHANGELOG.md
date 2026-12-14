# LibSheets Changelog

## v1.0.1 — 2026-12-14

Fixed: `ManagedSheet.formatSheet()` flushed pending rows with
`getRange(1, getLastRow(), getLastColumn)` (row/column swapped, `getLastColumn`
never called, no row count), which throws or writes the wrong range whenever
rows were pending. It now writes `getRange(1, 1, data.length, columns)`.
`ManagedSheet` is also exported under the Node dual-export guard so the class
can be tested with a mock Sheet. Bug was present in v1.0.0 and in the
Groups-Users copy it was seeded from (GApps-ix0).

## v1.0.0 — 2026-06-17

Initial canonical version, seeded from `GApps/apps/Groups-Users/scripts/libSheets.js`
(2026-06-14), the most mature copy found across all projects at the time GAS-Core
was established. Provides `SpreadsheetManager` / `ManagedSheet` with config-sheet
support and header aliasing.

Superseded copies (not canonical, left in place pending migration):
- `GApps/apps/F3Go30/script/libSheets.js`
- `GApps/apps/Group-Management/libSheets.js`
- `GApps/apps/BreezeContactImporter/libSheets.js`
- `GApps/apps/G-U-bkp/scripts/libSheets.js`
- `GApps/libraries/LibSheets/` (stale, multiple ad hoc copies)
- `GSlides/scripts/libSheets.js`
- Worship Tools Drive copies (`Calendar Sync`, `Calendar Sync 2`)
