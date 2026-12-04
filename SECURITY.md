# Security Policy

## Scope

This repository (`Codyte/Revit-CLI`) is the **public showcase and documentation repository** for **Revit-CLI**, a proprietary commercial product by **START Automação Industrial Ltda** (CNPJ `67.756.261/0001-07`). Source code is private and is not hosted here.

This policy covers security issues affecting:

- Public documentation and distribution links published in this repository;
- The commercial Revit-CLI Windows x64 package (`rvt.exe`, `scripts/rvt.ps1`, installers, and update mechanisms);
- License verification and the activation endpoint at `startautomation.com.br`.

## Trust Boundaries

The following behaviors are explicit security and safety boundaries in Revit-CLI. Any verified bypass of these boundaries is treated as a security vulnerability:

1. **Dry-run default on every write verb:** No write verb may commit changes to a `.rvt` model unless `--apply` is explicitly passed (without `--apply`, transactions roll back).
2. **Sandbox guard:** Writing outside `workspace/` requires `--confirm`.
3. **Zero Autodesk binary redistribution:** No `RevitAPI*.dll`, `AdWindows.dll`, or Autodesk binaries are ever bundled in the commercial package.
4. **Offline-first privacy:** Revit models, families, and schedules never leave the user's workstation. Only one-time license activation communicates with `startautomation.com.br`.

## Reporting a Vulnerability

Please report security issues privately to `contato@startautomation.com.br` (or `carlos@startautomation.com.br`) with steps to reproduce. Do not open public GitHub issues for undisclosed vulnerabilities.
