> **Reference mirror** — Operating manual shipped inside the official Revit-CLI installer package (https://startautomation.com.br/revit-cli/). Do not run commands from this showcase repository without installing Revit-CLI first.

<!-- ====================== BEGIN NAV INDEX ====================== -->
<!-- NAV INDEX — auto-generated symbol map (refresh via the navindex skill: https://github.com/Codyte/navindex) -->
<!--   L10      96B  Revit-CLI — operation -->
<!--   L14     202B  1. Always call the shim -->
<!--   L19     269B  2. Output contract -->
<!--   L25     843B  3. Rings -->
<!--   L32     845B  4. Invariants -->
<!-- ======================= END NAV INDEX ======================= -->

# Revit-CLI — operation

`revit` drives Autodesk Revit from the command line with JSON output.

## 1. Always call the shim

`revit <verb> [args]` (or `pwsh scripts/revit.ps1 <verb> [args]`), never `runtime\rvt.exe` directly. The shim will own the
session 0/1 crossing once the live add-in exists (same reason as `tia`/`cad`).

## 2. Output contract

One line of JSON on stdout: `{"ok":true,"verb":...,"data":...}` or
`{"ok":false,"verb":...,"error":{"code":...,"message":...}}`. Exit 0 = ok, 1 = runtime failure,
2 = usage or safety refusal. `revit help` lists verbs; `revit help VERB` gives usage.

## 3. Rings

- **Ring 0** (no Revit needed, 35 verbs): `help`, `version`, `env`, `daemon`, `doctor`, `file-info`, `licenses`, `feedback`, `changelog`, `ifc-summary`, `kb`, `index-sync`, `index-query`, `export-doc`, `export-bms`, `ifc-levels`, `ifc-spaces`, `ifc-types`, `ifc-elements`, `ifc-psets`, `ifc-materials`, `ifc-systems`, `ifc-bom`, `ifc-diff`, `ifc-qa`, `ifc-search`, `rvt-streams`, `rvt-preview`, `rvt-scan`, `index-stats`, `index-diff`, `bms-diff`, `rules-list`, `spec-validate`, `rooms-summary`.
- **Ring 1B** (unattended `--file` + `--headless`): `--file PATH` operates on background models via `OpenDocumentFile`; `--headless` auto-launches minimized `Revit.exe /nosplash` when no session is running and closes it cleanly after the call.
- **Ring 1C** (live Revit 2027 add-in, 25 verbs — 60 total): `status`, `doc-info`, `levels`, `views`, `sheets`, `categories`, `elements`, `params`, `warnings`, `links`, `worksets`, `families`, `schedules`, `param-set`, `type-set`, `sheet-create`, `view-place`, `schedule-export`, `export`, `purge`, `batch`, `rules-check`, `preview`, `building-build`, `building-extract`.
- There is no Ring 1A: Revit has no out-of-process API.

## 4. Invariants

1. Address elements by `UniqueId`, never by `ElementId` or list index.
2. Write verbs default to a dry run: a real `Transaction` rolled back. `--apply` commits.
3. Worksharing: never synchronize with central or relinquish without `--confirm`.
4. One live call at a time per `Revit.exe` (single API thread).
5. `rvt.exe` and `Revit.exe` run as the same user and elevation.
6. Zero Autodesk DLLs in the tree or the package.
7. Revit modal dialogs block the API thread: the add-in handles `DialogBoxShowing` and
   `FailuresProcessing` and reports them in the envelope.
8. Never return personal data from file headers (`BasicFileInfo` `Username` is dropped).
9. Test models should be copies (`workspace/test_*.rvt`) of sample models, never production client models; never
   Design Automation (it uploads the model to the cloud).
