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
<!--   L15     1.0K  revit — Revit-CLI -->
<!--   L31     720B  Feedback loop (`revit feedback`) -->
<!-- ======================= END NAV INDEX ======================= -->

# revit — Revit-CLI

40 verbs across Ring 0 (offline, including `daemon`, `doctor`, `changelog`, SHA-256 cached `index-sync`/`index-query`, `export-doc`, and `export-bms`), Ring 1B (`--file` / `--headless`), and Ring 1C (live Revit 2027 add-in). Read `AGENTS.md` before the first call and always invoke via `revit` (or `pwsh scripts/revit.ps1`).

```powershell
revit help                          # verb list (JSON); `help VERB --schema` for input schema
revit env                           # installed Revit versions, add-in folders, and license status
revit file-info model.rvt           # format year, build, worksharing, without Revit
revit doc-info                      # live active document summary (Ring 1C)
revit elements --category Walls     # locale-independent elements by UniqueId
revit batch ops.json --file workspace/sample.rvt --headless  # unattended Ring 1B
revit export --format pdf --out workspace/out.pdf
revit building-build spec.json      # dry-run plan (--apply --out workspace/out.rvt)
```

<!-- BEGIN START-CLI FEEDBACK -->
## Feedback loop (`revit feedback`)

Log real CLI bugs, gaps, and workarounds in `workspace/feedback.md` while working, never agent typos, never interrupting. At the end of a block offer to send. When the user asks to send feedback (also from the trial e-mail): run `revit feedback --draft`, read the draft, drop false positives, add the user's own opinion in `## O`, then run `revit feedback --file workspace/feedback.md --archive --apply`. The request is the approval, unless the user asked to read it first: then show the preview text and wait. For one remark use `revit feedback --note "..."`. Never invent an opinion for the user; ask for it in one short question if they gave none.
<!-- END START-CLI FEEDBACK -->
