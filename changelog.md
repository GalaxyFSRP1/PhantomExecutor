# Changelog

All notable changes to Phantom Executor. Versions match `versions.txt` + GitHub Releases.

## [1.4.0] - 2026-12-01

### Added
- Feature batch 2: `copy script`, `reload file`, `goto line` (Ctrl+G), `exec on attach`, `always on top`.
- Script stats line (lines / words / chars / comment lines / font).
- Output **filter** (substring, case-insensitive) + reworked log retention; output prefs kept.
- `ClearLog` clears retained entries too.
- Custom `InputDialog`.

## [1.3.0] - 2026-12-01

### Added
- Fully custom non-AI UI: hand-painted sharp controls (`Theme`, `PhantomButton`, `PhantomPanel`,
  `PhantomListBox`, `SectionLabel`, `PhantomMenuRenderer`), custom sidebar shell, warm-black + amber
  palette, monospace accents, no stock WinForms chrome / no generic dark-SaaS look.
- `run (attach+exec)` one-click attach-if-needed + execute.
- `exec selection` + **Ctrl+Shift+Enter**; falls back to whole script when no selection.
- Find & Replace bar: find, replace one, **replace all** (case-insensitive); **Ctrl+F / Ctrl+H**.
- `recent` files menu (persisted `phantom-recent.txt`; add on open/save).
- `script hub`: local library of `*.lua/*.luau` in `workspace`, `autoexec`, `scripts`, `workspace\scripts`; reload + open folder.
- `save snippet`: save selection or whole script into snippets.
- `wrap` word-wrap toggle; `a-` / `a+` editor font size (7-24, remembered).
- `auto-attach` toggle -> `SetAutoAttach`.
- Output controls: `ts` timestamps, `copy`, `scroll` autoscroll toggle, `clear`, `save output`; prefs remembered.
- Session persistence `phantom.settings`: word-wrap, font size, ts, scroll, auto-attach, last script (base64).
- GitHub: `GitHubUpdater` self-update on `GalaxyFSRP1/PhantomExecutor`; silent startup check;
  `check update`; `apply update`; reads `versions.txt` (fallback Releases `tag_name`); downloads `PhantomExecutor.exe`;
  `apply-update.cmd` swap + restart. `github repo` button.
- GitHub **automatic Releases** workflow `.github/workflows/release.yml`.
- `check update` / `apply update` buttons.

### Fixed
- Status bar previously hardcoded `elevated`; now reports real `IsElevated()`, attached/roblox/fluxusz honestly.
- `Execute` routed through `PhantomApi.ExecuteAsync` (consistent prelude) instead of raw `ExecuteScript`.
- `ExecuteOnSelected` removed dead `wrapped`; output honors state; async-void client refresh guarded.
- `csproj` `EnableDefaultCompileItems=false` was dropping new files; all `Gui\*.cs` included.
- Save dialog extension ordering; async handling.

## [1.2.0] - 2026-12-01

### Added
- Custom UI rework (v1.2.0), `GitHubUpdater`, FluxusZ restore, `PhantomApi` honesty.

## [1.1.0]

### Added
- Phantom Executor baseline: WinForms app on Quorum API + FluxusZ; custom `PhantomApi`; honest backend
  repair + diagnostics; sUNC prelude + `Phantom.*` Lua API; injected popup; clients; publish script.
