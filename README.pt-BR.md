# Revit-CLI (`rvt`)

Automação por linha de comando para o **Autodesk Revit 2027** com entrada e saída em JSON, modo simulação (*dry-run*) por padrão, endereçamento por `UniqueId` e zero binários da Autodesk redistribuídos.

- **Página do produto:** [startautomation.com.br/revit-cli/](https://startautomation.com.br/revit-cli/) · [English](README.md)
- **Instalação rápida (PowerShell 7, sem UAC):**

```powershell
irm https://startautomation.com.br/revit-cli/install.ps1 | iex
```

## Anéis de Execução (32 Verbos)

- **Ring 0 (offline, sem abrir o Revit — 8 verbos):** `help` (`--json`, `--schema`), `version`, `env`, `file-info` (lê versão e build de `.rvt`/`.rfa`/`.rte` sem o Revit), `licenses`, `feedback`, `ifc-summary`, `kb`.
- **Ring 1B (desassistido `--file` + `--headless`):** `--file PATH` opera modelos em segundo plano via `OpenDocumentFile`; `--headless` abre o `Revit.exe /nosplash` minimizado quando não há sessão ativa e encerra ao concluir.
- **Ring 1C (add-in ao vivo no Revit 2027 — 24 verbos):** `status`, `doc-info`, `levels`, `views`, `sheets`, `categories`, `elements`, `params`, `warnings`, `links`, `worksets`, `families`, `schedules`, `param-set`, `type-set`, `sheet-create`, `view-place`, `schedule-export`, `export` (`pdf|ifc|dwg|png`), `purge`, `batch` (`TransactionGroup`), `rules-check`, `preview`, `building-build` (compilador declarativo `cad-building/v1` com níveis, eixos, paredes, lajes e aberturas).

Consulte [docs/VERBS.md](docs/VERBS.md) para a referência completa dos verbos.

## Segurança e Requisitos

- Windows 10/11 x64, PowerShell 7 (`pwsh`) e **Autodesk Revit 2027** licenciado pelo próprio usuário para Ring 1B/1C (Ring 0 funciona sem o Revit).
- **Zero UAC:** instalação integral no espaço do usuário.
- **Simulação por padrão:** verbos de escrita executam uma `Transaction` real e revertem automaticamente sem `--apply`.

## Documentação Técnica

- [Referência de Verbos](docs/VERBS.md) — catálogo completo de verbos e schemas da CLI
- [Manual de Operação (AGENTS.md)](docs/AGENTS.md) — anéis de execução, contratos e invariantes
- [Guia de Skill para Agentes (SKILL.md)](docs/SKILL.md) — integração com agentes de IA e fluxo rápido
- [Guia de Instalação](docs/INSTALL.md) — instalação no espaço do usuário, add-in e solução de problemas
- [EULA](docs/EULA.md) — contrato de licença de usuário final

## Licença

Software comercial proprietário da **START Automação Industrial Ltda** (`contato@startautomation.com.br`). Consulte [LICENSE](LICENSE) e a [EULA](https://startautomation.com.br/revit-cli/eula).
