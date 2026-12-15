<!-- ====================== BEGIN NAV INDEX ====================== -->
<!-- NAV INDEX — auto-generated symbol map (refresh via the navindex skill: https://github.com/Codyte/navindex) -->
<!--   L17     822B  Revit-CLI commercial edition: installation runbook for the AI agent -->
<!--   L29     1.0K  Rules -->
<!--   L45     622B  1. Location -->
<!--   L61     547B  2. Unblock the download -->
<!--   L74     407B  3. Prerequisites -->
<!--   L85     243B  4. Diagnose (read-only) -->
<!--   L94     488B  5. Install -->
<!--   L108    1.5K  6. License -->
<!--   L139    418B  7. Verify the installation -->
<!--   L149    201B  8. Smoke test -->
<!--   L158    358B  9. Update -->
<!--   L167    549B  10. Uninstall -->
<!-- ======================= END NAV INDEX ======================= -->

# Revit-CLI commercial edition: installation runbook for the AI agent

You are the AI agent on the buyer's machine. Run this runbook top to bottom. **Do every step that
works. Stop only at a step that needs a human or fails, say exactly what is needed, and resume from
that step when it is done.** Never ask the user to do something you can run yourself.

**Zero-friction user-space install:** Revit-CLI requires **zero UAC / administrator elevation** and
**zero scheduled tasks**. A `.NET Framework 4.8` CLI (`rvt.exe` / `Rvt.Core.dll`) provides Ring 0
(offline `.rvt`/`.rfa`/`.rte` header inspection, IFC summary, and knowledge base — works even without
Revit installed), while `Rvt.Plugin.dll` runs inside the user's licensed Autodesk Revit 2027 for Ring 1B
(`--file`/`--headless`) and Ring 1C (live Revit session).

## Rules

- **Converge, do not track.** Every step has a *done when* check. Run the check first; if it holds,
  skip the step. After any interruption, restart at step 1: finished steps cost one command each.
- Reply to the user in their language. Keep commands, paths and error text verbatim.
- Do not install third-party software (such as `pwsh`) without telling the user first and getting a yes.
- Never run `--apply` or `--confirm` on production `.rvt` files or central workshared models during installation.
- Never edit, patch, rename, or re-sign `rvt.exe`, `Rvt.Core.dll`, `Rvt.Plugin.dll`, `rvt.build.json`, or `revit.lic`.
  A refused file means a wrong package or license: report it, do not work around it.
- Always invoke `revit` through the shim (`pwsh scripts/revit.ps1`, `%USERPROFILE%\.local\bin\revit.cmd`, or `revit` on User PATH).
- Report problems to the vendor, never to any public issue tracker.

**Vendor:** START Automação Industrial Ltda, `carlos@startautomation.com.br`.

`$repo` below is the folder that contains this file.

## 1. Location

First, compare the zip's SHA-256 hash (`(Get-FileHash <zip> -Algorithm SHA256).Hash`) with the hash
provided by the vendor. If they differ, stop and tell the user the file is corrupt or not the original.

*Done when:* `$repo` is under `%USERPROFILE%\.agents\skills\revit-cli`.

```powershell
$repo = '<folder holding this INSTALL.md>'
Test-Path "$repo\scripts\init.ps1"          # must be True
```

If the folder sits elsewhere (Downloads, Desktop), propose moving it to
`$HOME\.agents\skills\revit-cli`, and move it only after the user agrees. Never overwrite an existing
folder of that name; ask first.

## 2. Unblock the download

**Installed with the one-line bootstrap?** `irm https://startautomation.com.br/revit-cli/install.ps1 | iex`
already verified the hash, cleared the download mark on the zip, extracted to
`$HOME\.agents\skills\revit-cli`, and ran step 5. Skip to step 4 to read the gates, then step 6.
The user double-clicked `install.cmd` instead? Same result (`scripts\install-from-zip.ps1`).

If extracted manually from a browser download, clear `Zone.Identifier`:

```powershell
Get-ChildItem $repo -Recurse -File | Unblock-File
```

## 3. Prerequisites

*Done when:* PowerShell 7 is available on 64-bit Windows 10/11 (`.NET Framework 4.8` is included in Windows).

```powershell
pwsh -NoProfile -Command '$PSVersionTable.PSVersion.Major'    # 7 or higher
```

- **No `pwsh`:** offer `winget install --id Microsoft.PowerShell`. Needs the user's yes.
- **Autodesk Revit 2027 (Ring 1B / Ring 1C):** Ring 0 works even with no Revit installed.

## 4. Diagnose (read-only)

```powershell
pwsh -NoProfile -File "$repo\scripts\init.ps1" -Check -Json
```

Read the JSON by field name: `ok`, `workerIntegrity`, `addinInstalled`, `shimReady`, and `ring0Smoke`.
Exit 1 still prints valid JSON.

## 5. Install

*Done when:* `init.ps1 -Check -Json` returns `"ok": true`.

No UAC prompt will appear. Everything runs strictly in user space (sets `REVIT_CLI_HOME`, creates
`%USERPROFILE%\.local\bin\revit.cmd`, adds `%USERPROFILE%\.local\bin` to User `PATH`, and installs the
Revit 2027 user add-in manifest if Revit 2027 is installed):

```powershell
pwsh -NoProfile -File "$repo\scripts\init.ps1"
```

Run step 4 again to confirm `"ok": true`. `init.ps1` is idempotent and safe to re-run.

## 6. License

*Done when:* `revit licenses` reports `status` equal to `valid`.

- **14-day free trial (`revit.lic`):** requested at `https://startautomation.com.br/revit-cli/` with a
  verified corporate email. The first gated Ring 1B/1C verb activates it on this machine for **14 days**.
- **Perpetual license (`revit.lic`):** a paid license **never expires**; it activates online once, then
  needs no network (`activation: server`). Hardware replacement reissue is free up to twice per license year:
  email `machineId` from `revit licenses` to `carlos@startautomation.com.br`.

**A `machine=any` licence (trial or paid) is activated online once, then runs fully offline.** The first
gated verb sends one HTTPS `POST` to `https://startautomation.com.br/revit-cli/activate`:

```json
{ "v": 1, "machineId": "0123456789ABCDEF", "serial": "<licence serial>", "nonce": "<32 hex>", "board": "<16 hex>", "kind": "trial" }
```

`board` is a hash of the mainboard UUID and `kind` is `trial` or `perpetual`. That is the whole request: no
file name, path, user name, hostname, or BIM model content. The signed answer is stored in
`%LOCALAPPDATA%\revit-cli\activation.json`; while it is valid nothing else is sent. A trial asks again only
if its clock record is lost. Without one successful activation gated verbs do not run. A licence issued for
a listed machine id never makes a network call.

Check status:

```powershell
pwsh -NoProfile -File "$repo\scripts\revit.ps1" licenses
```

Place `revit.lic` unchanged in `$repo` (or set `REVIT_LICENSE_FILE` or `REVIT_LICENSE` to its full path).

## 7. Verify the installation

*Done when:* all three commands succeed (`ok: true`) and `revit licenses` shows `status: valid` (once `revit.lic` is activated).

```powershell
pwsh -NoProfile -File "$repo\scripts\init.ps1" -Check -Json     # "ok": true
pwsh -NoProfile -File "$repo\scripts\revit.ps1" licenses        # status: valid
pwsh -NoProfile -File "$repo\scripts\revit.ps1" env             # Ring 0 preflight
```

## 8. Smoke test

Run Ring-0 offline verification (requires no Revit):

```powershell
pwsh -NoProfile -File "$repo\scripts\revit.ps1" version
pwsh -NoProfile -File "$repo\scripts\revit.ps1" kb --list
```

## 9. Update

```powershell
revit update --check    # preview available version
revit update --apply    # verify SHA-256, update files, preserve revit.lic/workspace
```

For offline stations: `revit update --file <path-to-zip> --apply` (or `pwsh -NoProfile -File "$repo\scripts\revit-update.ps1" --file <path-to-zip> --apply`).

## 10. Uninstall

No terminal: double-click `uninstall.cmd` (next to `install.cmd`). It shows what will go, asks `S/N`, then runs the `-Apply` below. The folder and the license file stay, so `install.cmd` later finds the license in place.

```powershell
pwsh -NoProfile -File "$repo\scripts\uninstall.ps1"          # dry-run preview
pwsh -NoProfile -File "$repo\scripts\uninstall.ps1" -Apply   # user-space cleanup, zero UAC
```

Removes `%USERPROFILE%\.local\bin\revit.cmd`, `REVIT_CLI_HOME`, the Revit 2027 add-in manifest (`RevitCli.addin`),
skill junctions pointing here, and `workspace\telemetry.tsv` (unless `-KeepLogs`). Preserves the installation
folder, `revit.lic`, and the license clock witnesses (`HKCU:\Software\revit-cli`,
`%LOCALAPPDATA%\revit-cli\lastseen`).
