---
name: revit
description: >-
  Drive Autodesk Revit 2027 from the command line — the `revit` CLI reads .rvt/.rfa/.rte/.ifc files
  offline (Ring 0) and operates live Revit sessions via Rvt.Plugin (Ring 1C) with strict JSON
  output (<= 9 KB inline cap), transactional dry-run safety, and UniqueId addressing.
---

> **Reference mirror** — Operating manual shipped inside the official Revit-CLI installer package (https://startautomation.com.br/revit-cli/). Do not run commands from this showcase repository without installing Revit-CLI first.

<!-- ====================== BEGIN NAV INDEX ====================== -->
<!-- NAV INDEX — auto-generated symbol map (refresh via the navindex skill: https://github.com/Codyte/navindex) -->
<!--   L15    1009B  rvt — Revit-CLI (v0.3.0) -->
<!--   L30     528B  Continuous CLI feedback loop -->
<!-- ======================= END NAV INDEX ======================= -->

# revit — Revit-CLI

40 verbs across Ring 0 (offline, including `daemon`, `doctor`, `changelog`, SHA-256 cached `index-sync`/`index-query`, `export-doc`, and `export-bms`), Ring 1B (`--file` / `--headless`), and Ring 1C (live Revit 2027 add-in). Read `AGENTS.md` before the first call and always invoke via `revit` (or `pwsh scripts/revit.ps1`).

```powershell
revit help                          # verb list (JSON)
revit env                           # installed Revit versions and add-in folders
revit file-info model.rvt           # format year, build, worksharing, without Revit
revit doc-info                      # live active document summary (Ring 1C)
revit elements --category Walls     # locale-independent elements by UniqueId
revit batch ops.json --file workspace/sample.rvt --headless  # unattended Ring 1B
revit export --format pdf --out workspace/out.pdf
revit building-build spec.json      # dry-run plan (--apply --out workspace/out.rvt)
```

## Continuous CLI feedback loop

Accumulate real CLI bugs, missing capabilities, or workarounds locally in `workspace/feedback.md` across a work block (never agent typos, never interrupting the task) and offer to send at the end of the block. When the user asks, fill `references/feedback-template.md` (no `{{...}}` left) or run `revit feedback --draft`, then send directly with `revit feedback --file workspace/feedback.md --apply` (the request is the approval: no preview, no second confirmation) and archive/clear the sent file.
