# Operations

> **Type:** Runbook · **Audience:** Build engineers, release operators · **Version:** `v0.11.0-alpha.1` · **Time:** ~12 min full pipeline run

Complete build-to-package pipeline for MCOS: cmake configure, MSBuild compilation, ctest, Forsetti compliance, cmake install staging, and WiX 5 MSI packaging. All steps run from the repo root in an **elevated PowerShell session**. The current release artifact is `MasterControlOrchestrationServer-v0.11.0-alpha.1-win-x64.msi` (23 MB), built from tip `94cad65`.

---

## Full pipeline flowchart

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart LR
    classDef core fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef gov fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;
    classDef bad fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;

    A["cmake --preset release\nconfigure + version stamp"]:::core
    B["cmake --build build\\release\nMSBuild Release config"]:::core
    C["ctest --test-dir build\\release\n--output-on-failure"]:::core
    D["check-mastercontrol-forsetti.ps1\ncompliance gate"]:::gov
    E["cmake --install build\\release\n--prefix dist\\release\nstaging tree"]:::core
    F["Package-MasterControl\nOrchestrationServer.ps1\n-Preset release -Version ver"]:::core
    G["installer\\Build-Msi.ps1\nWiX 5.0.2 build"]:::core
    H["dist\\packages\\release\\\n*.msi + *.zip"]:::pool

    FAIL1["Fix test regression\nnever retry to manufacture pass"]:::bad
    FAIL2["Fix manifests or\nactivation list"]:::bad

    A --> B --> C
    C -->|fail| FAIL1
    C -->|pass| D
    D -->|fail| FAIL2
    D -->|pass| E --> F --> G --> H
```

---

## 1. Prerequisites

| Requirement | Details |
|-------------|---------|
| Visual Studio 18 2026 (VS18) | Generator `Visual Studio 18 2026`; MSVC v145 toolset |
| `VCPKG_ROOT` set | `CMakeLists.txt` throws at configure time if unset |
| WiX 5.0.2 | `dotnet tool install --global wix --version 5.0.2` |
| WiX extensions | `WixToolset.UI.wixext` + `WixToolset.Util.wixext` at 5.0.2 |
| Elevated PowerShell | Required for cmake install and service operations |

```powershell
# Verify toolchain
& "C:\Program Files (x86)\Microsoft Visual Studio\Installer\vswhere.exe" `
    -latest -property installationVersion
# Expect: 18.x

# Verify WiX
wix --version
# Expect: 5.0.2
```

`Resolve-MasterControlToolchain.ps1` performs vswhere-based VS18 discovery. It accepts Community, BuildTools, and Enterprise editions. Paths are never hardcoded.

---

## 2. Configure

```powershell
cmake --preset release     # for packaging / release gate
cmake --preset debug       # for development
```

Presets live in `CMakePresets.json`. They pin the generator (`Visual Studio 18 2026`), the MSVC v145 toolset, and the binary-cache directory. `CMakeLists.txt` reads `VERSION.json` at configure time and writes `MasterControlVersion.h`. Running configure without a clean build directory is safe — cmake detects changed inputs.

---

## 3. Build

```powershell
cmake --build build\release --config Release

# Development hot-patch via cmake target
cmake --build --preset debug --target DEPLOY_LOCAL_LIVE

# Or the PowerShell helper directly
scripts\Deploy-LocalLive.ps1 -RelaunchShell
```

`DEPLOY_LOCAL_LIVE` / `Deploy-LocalLive.ps1 -RelaunchShell` both stop the service, copy new binaries to the live install path (`C:\Program Files\Master Control Orchestration Server\`), restart the service, and relaunch the WinUI shell. Both require Admin.

---

## 4. Test

```powershell
ctest --test-dir build\release -C Release --output-on-failure
```

The suite runs `MasterControlOrchestrationServerTests`. If any test fails, fix the regression — **do not retry to manufacture a pass**. The CI gate requires natural success on the build commit. The current suite has 4 test cases covering JSON strictness and query-param parsing.

---

## 5. Forsetti compliance check

```powershell
powershell -NoProfile -ExecutionPolicy Bypass `
    -File scripts\check-mastercontrol-forsetti.ps1
```

Validates module manifests, protected-set entries, default activation list, contract registrations, and CLU profile schema. Required before every release. Wired into CI as `forsetti-compliance.yml`.

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart LR
    classDef core fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef bad fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;

    F["check-mastercontrol-forsetti.ps1"]:::core
    F -->|"zero violations"| OK["Ready to package"]:::pool
    F -->|"violations"| FIX["Fix manifests or activation list\nthen re-run"]:::bad
```

Forsetti module IDs checked: `com.mastercontrol.environment-discovery`, `com.mastercontrol.host-telemetry`, `com.mastercontrol.runtime-inventory`, `com.mastercontrol.configuration`, `com.mastercontrol.command-logic-unit`, `com.mastercontrol.gateway-windows`, `com.mastercontrol.governance-windows`, `com.mastercontrol.beacon-gateway`, `com.mastercontrol.dashboard-ui` and others. Full list in the script.

---

## 6. Stage installable payload

```powershell
cmake --install build\release --config Release --prefix dist\release
```

Output: bootstrapper, service host, WinUI shell, browser dashboard assets (`resources/web/`), Forsetti manifests, CLU profile, platform gateway descriptors, and the `share\claude-plugins\mcos-control\` plugin tree.

> **Path note:** `cmake --install` writes to `dist\release\` (the CMake install prefix). The live service path is `C:\Program Files\Master Control Orchestration Server\`. These do not auto-reconcile. Use `DEPLOY_LOCAL_LIVE` for development hot-patching, and the MSI for production deployment.

---

## 7. Package MSI and ZIP

```powershell
powershell -NoProfile -ExecutionPolicy Bypass `
    -File scripts\Package-MasterControlOrchestrationServer.ps1 `
    -Preset release `
    -Version 0.11.0-alpha.1
```

This script drives the full packaging chain in order:

1. cmake build (if `-SkipBuild` not set)
2. ctest (if `-SkipTests` not set)
3. cmake install to staging tree
4. Bootstrapper preflight on the staged payload
5. WiX 5.0.2 build via `installer\Build-Msi.ps1`
6. ZIP assembly
7. Output to `dist\packages\release\`

Output artifacts:

| Artifact | Description |
|----------|-------------|
| `MasterControlOrchestrationServer-v0.11.0-alpha.1-win-x64.msi` | Standard installer (23 MB) |
| `MasterControlOrchestrationServer-v0.11.0-alpha.1-win-x64.zip` | Portable payload |
| `bundle\` | Unpacked staging tree |
| `MasterControlBootstrapper.exe` | Lifecycle engine |
| `START-HERE.txt`, `INSTALL.txt` | Operator guidance |

### ConvertTo-MsiProductVersion semantics

`installer\Build-Msi.ps1` converts semver tags to the four-part Windows Installer `ProductVersion` format. The script's regex matches two patterns:

| Input format | Output `ProductVersion` |
|---|---|
| `0.11.0` (retail) | `0.11.0.0` |
| `0.11.0-alpha.1` | `0.11.0.1` |
| `0.11.0-beta.2` | `0.11.0.2` |
| `0.11.0-rc.7` | `0.11.0.7` |

The regex anchor is `^(?<major>\d+)\.(?<minor>\d+)\.(?<patch>\d+)(?:-(?:alpha\|beta\|rc)\.(?<build>\d+))?$`. Unknown pre-release prefixes (e.g. `0.11.0-zeta.1`) and malformed inputs (e.g. `0.11.0-alpha` with no ordinal, or `0.11` with no patch) throw `"Unsupported package version format for MSI conversion"`.

> **History:** Pre-`v0.11.0-alpha.1` the regex only accepted `-rc.N`. The first internal alpha cut required this fix; the extended pattern landed in the same PR that produced the alpha MSI.

---

## 8. Known toolchain caveat: Launch-VsDevShell PATH corruption

`Launch-VsDevShell.ps1` mutates `$env:PATH` in-process. On the **third invocation** within the same PowerShell session it drops `System32` from PATH, making `cmd.exe` and system tools unreachable.

**Symptom:** `'cmd' is not recognized as an internal or external command` mid-build, or WiX failing to locate tools.

**Workaround — if build artifacts already exist:**

```powershell
scripts\Package-MasterControlOrchestrationServer.ps1 `
    -Preset release `
    -Version 0.11.0-alpha.1 `
    -SkipBuild `
    -SkipTests
```

`-SkipBuild -SkipTests` bypasses the VsDevShell invocations for the compile and test phases and runs only cmake install and WiX packaging, which do not need the mutated PATH.

**Clean-room fix:** Open a fresh elevated PowerShell session and run the full pipeline from step 1. The corruption only occurs within a session that has already invoked `Launch-VsDevShell.ps1` twice.

---

## 9. Alpha cut sequence (v0.11.0-alpha.1 reference flow)

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
sequenceDiagram
    participant Op as Operator
    participant Repo as Git Repo
    participant Build as Build Machine
    participant Gate as Release Gate
    participant Dist as dist/packages/release/

    Op->>Repo: merge PHASE-14 Slice A PR
    Repo->>Gate: CI windows-build-test-package on commit 94cad65
    Gate-->>Repo: conclusion=success
    Op->>Repo: bump VERSION.json to 0.11.0
    Op->>Repo: run Sync-RepositoryVersionBadges.ps1
    Op->>Repo: hand-fix README multi-line badge block
    Op->>Build: Package-...ps1 -Preset release -Version 0.11.0
    Build->>Build: cmake configure + build + ctest
    Build->>Build: Forsetti compliance check
    Build->>Build: cmake install staging
    Build->>Build: WiX 5.0.2 MSI build
    Build-->>Dist: MasterControlOrchestrationServer-v0.11.0-alpha.1-win-x64.msi
    Op->>Repo: git tag v0.11.0-alpha.1 + push
    Gate->>Gate: release.yml verifies same-SHA gate passed
    Gate-->>Repo: GitHub Release published
```

---

## 10. Development hot-deploy

For rapid iteration without a full MSI cycle:

```powershell
# Copy new binaries to live install path and relaunch
scripts\Deploy-LocalLive.ps1 -RelaunchShell

# Verify after hot-deploy
Invoke-RestMethod http://127.0.0.1:7300/api/version
Invoke-RestMethod http://127.0.0.1:7300/api/diagnostics/self-test |
    Select-Object passed, failed
```

Hot-deploy does not run ctest or the Forsetti check. Use it for development only. Gate and MSI builds always run the full sequence.

---

## 11. Script reference

| Script | Purpose |
|--------|---------|
| `Package-MasterControlOrchestrationServer.ps1` | Master packaging driver: build + test + install + WiX MSI |
| `installer\Build-Msi.ps1` | WiX 5 MSI build step (called by Package script) |
| `Resolve-MasterControlToolchain.ps1` | vswhere-based VS18/v145 discovery |
| `Deploy-LocalLive.ps1` | Development hot-patch: copy binaries to live install path |
| `check-mastercontrol-forsetti.ps1` | Forsetti compliance gate |
| `Sync-RepositoryVersionBadges.ps1` | Sync `VERSION.json` to `README.md`, `vcpkg.json`, 3 `.rc` files |
| `Get-MasterControlOrchestrationServerReleaseReadiness.ps1` | Release-readiness markdown report |

---

## 12. Post-install verification

```powershell
# Service running?
Get-Service MasterControlProgram | Format-List Name, Status, StartType

# API healthy?
Invoke-RestMethod http://127.0.0.1:7300/api/health
# expect: { status: "ok" }

# Health summary — pools and gateway state
Invoke-RestMethod http://127.0.0.1:7300/api/health/summary | ConvertTo-Json

# Diagnostics self-test (40 rows, all pass)
Invoke-RestMethod http://127.0.0.1:7300/api/diagnostics/self-test |
    Select-Object passed, failed
# expect: passed=40, failed=0

# Pool count
(Invoke-RestMethod http://127.0.0.1:7300/api/pools).Count
# expect: 32
```

If any check fails, see [Troubleshooting](Troubleshooting).

---

## Related pages

[Release-Gate](Release-Gate) · [Versions](Versions) · [Maintenance](Maintenance) · [Daily-Operations](Daily-Operations) · [Troubleshooting](Troubleshooting) · [Architecture](Architecture) · [Packaging-and-Gateway-Binary](Packaging-and-Gateway-Binary)
