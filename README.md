# Revit-CLI (`rvt`)

Command-line automation for **Autodesk Revit 2027** with structured JSON input and output, dry-run safety by default, `UniqueId` element addressing, and zero redistributed Autodesk binaries.

- **Product page:** [startautomation.com.br/en/revit-cli/](https://startautomation.com.br/en/revit-cli/) · [Português](README.pt-BR.md)
- **Quick install (PowerShell 7, zero UAC):**

```powershell
irm https://startautomation.com.br/revit-cli/install.ps1 | iex
```

## Execution Rings (32 Verbs)

- **Ring 0 (offline, no Revit needed — 8 verbs):** `help` (`--json`, `--schema`), `version`, `env`, `file-info` (reads `.rvt`/`.rfa`/`.rte` format & build without Revit), `licenses`, `feedback`, `ifc-summary` (STEP parser), `kb` (domain topics).
- **Ring 1B (unattended `--file` + `--headless`):** `--file PATH` operates on background models via `OpenDocumentFile`; `--headless` launches minimized `Revit.exe /nosplash` when no session is open and closes it cleanly.
- **Ring 1C (live Revit 2027 add-in — 24 verbs):** `status`, `doc-info`, `levels`, `views`, `sheets`, `categories`, `elements`, `params`, `warnings`, `links`, `worksets`, `families`, `schedules`, `param-set`, `type-set`, `sheet-create`, `view-place`, `schedule-export`, `export` (`pdf|ifc|dwg|png`), `purge`, `batch` (`TransactionGroup`), `rules-check`, `preview`, `building-build` (declarative `cad-building/v1` compiler with levels, grids, walls, slabs, and openings).

See [docs/VERBS.md](docs/VERBS.md) for the complete verb reference.

## Safety & Requirements

- Windows 10/11 x64, PowerShell 7 (`pwsh`), and your own licensed **Autodesk Revit 2027** for Ring 1B/1C (Ring 0 works without Revit).
- **Zero UAC:** installs in user space (`%USERPROFILE%\.agents\skills\revit-cli` and `%APPDATA%\Autodesk\Revit\Addins\2027\`).
- **Dry-run by default:** write verbs execute a real Revit `Transaction` and roll back unless `--apply` is passed.

## Technical Documentation

- [Verb Reference](docs/VERBS.md) — complete CLI verb catalog and schemas
- [Operating Manual (AGENTS.md)](docs/AGENTS.md) — execution rings, contracts, and invariants
- [Agent Skill Guide (SKILL.md)](docs/SKILL.md) — AI agent integration and quick workflow
- [Installation Guide](docs/INSTALL.md) — user-space setup, add-in registration, and troubleshooting
- [EULA](docs/EULA.md) — end-user license agreement

## License

Proprietary commercial software by **START Automação Industrial Ltda** (`contato@startautomation.com.br`). See [LICENSE](LICENSE) and the [EULA](https://startautomation.com.br/revit-cli/eula).
