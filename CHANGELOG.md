# Changelog

All notable changes to OpennessLLM are recorded in this file.

## Unreleased

- New `hmi-compile` command: compiles only the HMI target through its own
  `CompileProvider` (dry-run unless `--apply`), without recompiling PLC software.
  Does not save the project.

- New `plc-tagtable-import` command: imports one PLC tag table XML into the open
  project (dry-run unless `--apply`; an existing table with the same name is
  replaced only with `--force`, via `ImportOptions.Override`). Does not save the
  project.

- New `plc-tag-create` command: creates one PLC tag in an existing tag table from
  `--table`, `--name`, `--data-type` and `--address` (dry-run unless `--apply`).
  Existing tags can already be changed with `set-attribute`.

- `inspect` now also prints the PLC tag table group, tag table composition and
  tag composition, including `Create`/`Import` methods.

- New `hmi-textlist-import` command: imports one HMI text list XML into the open
  project (dry-run unless `--apply`; an existing list with the same name is
  replaced only with `--force`, via `ImportOptions.Override`). Does not save the
  project.

- New `hmi-tagtable-import` command: imports one HMI tag table XML into the open
  project (dry-run unless `--apply`; an existing table with the same name is
  replaced only with `--force`, via `ImportOptions.Override`). Mirrors the
  existing `hmi-screen-import` flow and does not save the project.

- Block collection now skips the safety settings OB `FOB_RTG1` by name: TIA
  forbids its export and it is configuration rather than code, so it no longer
  shows up as an export error in inventory, clone and status reports. Extra block
  names can be excluded with the `TIA_IGNORE_BLOCKS` environment variable
  (comma- or semicolon-separated, case-insensitive).

- `hmi-export-xml` and `hmi-inventory` now honor `--hmi-target-path`. Both
  commands previously collected every HMI target, and export file names are
  built from the object index and name only, so two targets with screens of the
  same name overwrote each other's XML. On the five-HMI `MCC16100` project this
  turned 234 exported objects into 85 files while the export report still listed
  every row as `ok`. Export one target at a time (`--hmi-target-path ... --out
  <dir>`) to keep files separate; without the flag behavior is unchanged.

- Source-blocker write classification is now a single shared helper
  (`SourceBlockedStatusBlocksWrite` / `BlockingSourceBlockedRows` /
  `BlockingSourceBlockerCount`) used by every pre-write gate, the after-write
  verification, the formatting-reconciliation pass, `status` / `check-all`,
  `init-workspace`, and `clone-check-source-blockers.csv`. These paths can no
  longer disagree about whether the project is writable.
- A `source-blocked-*` row blocks `apply-clone` / `sync-clone` unless it is
  `source-blocked-current-only` **and** (a) no `removed` clone row could be the
  same block by number or name, **and** (b) no `removed` clone row the clone
  actually tracked (new `CloneProvenance` column: `manifest` vs `file-scan`)
  shares its block number space. (b) fails closed on a tracked block that
  changed both name and number before conversion. `source-blocked-language-converted`,
  `source-blocked-export-error`, and any unknown `source-blocked-*` status always
  block. A `removed` row for a loose hand-placed `_root` file (`file-scan`) is a
  new clone-only block and does not by itself make an unrelated visual block
  blocking.
- `clone-check-blocks.csv` gains a `CloneProvenance` column.
- `BlockingSourceBlockerCount` recomputes from the full block report AND
  cross-checks `clone-check-source-blockers.csv` (`Severity=error` rows; older
  reports without the column fail closed), taking the max — a partial or stale
  main report can no longer hide a blocker.
- `clone-check-source-blockers.csv` emits `Severity=warning` for a non-blocking
  `source-blocked-current-only` row and `Severity=error` for blocking rows.
- `status` / `check-all` report a separate `informationalSourceBlockers` count
  and no longer mark `ReadyForApply=no` for non-blocking source blockers.
- Added offline regression tests `source-blocker-classification-shared`,
  `source-blocker-report-severity`, `source-blocker-after-write-and-sync`,
  `source-blocker-tracked-identity-change` (incl. both-name-and-number change),
  and `source-blocker-report-cross-check`.
- Verification result: `self-test` passed `33/33`.
- Field-validated end-to-end (`check-clone` / `apply-clone` / `compile-block` /
  `sync-clone`) against TIA Portal V18 Update 5 on a real multi-week production
  engineering project (PLC + HMI). The README's stated PublicAPI support
  (primarily V21, also recognizes V20 layouts) predates this; V18 resolves via
  the existing `default-project-version-legacy` path without extra configuration.

## 0.12.3 - 2026-08-27

- Prepared a sanitized public distribution without project-specific network,
  DB, field, equipment, or filesystem identifiers.
- Generalized the 24-bit `CommandMask` / `AllowedOutputMask` runtime write guard
  so it no longer depends on a project-specific DB name.
- Added an offline regression test for the generalized DWORD output-mask guard.
- Added a public-facing README, MIT license, security policy, contribution guide,
  and Windows CI workflow.
- Verification result: `self-test` passed `28/28`.

## 0.12.2 - 2026-06-27

- Fixed `sync-clone` acceptance of blocks added in TIA Portal.
- New accepted block rows now keep `SoftwarePath` in both `plc-blocks.csv` and
  `CLONE_PROJECT\_metadata\blocks.jsonl`.
- Updated the portable and internal documentation for the metadata fix.
- Verification result: `self-test` passed `27/27`.

## 0.12.1 - 2026-06-27

- Extended `plc-runtime-map` to classic non-optimized Global DBs declared as
  `DATA_BLOCK ... STRUCT ... END_STRUCT`.
- Kept Instance DB mapping through referenced FB declarations.
- Added support for quoted Global DB field names.
- Runtime-map source discovery works recursively under `CLONE_PROJECT\_root`.

## 0.12.0

- Added read-only PLC runtime snapshots in CSV, Markdown, JSON, raw HEX, and
  read-range report formats.

## 0.11.0

- Added direct PLC runtime access over S7comm / ISO-on-TCP.
- Added read-only DB probes, runtime maps, variable reads by name, and guarded
  runtime writes with dry-run behavior by default.

## 0.10.6

- Added TIA Portal V20-compatible PublicAPI resolution.
- Supported both `PublicAPI\VXX\net48\Siemens.Engineering.Base.dll` and the
  legacy `PublicAPI\VXX\Siemens.Engineering.dll` layout.
