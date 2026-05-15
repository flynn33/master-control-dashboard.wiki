# Automation

> **Type:** Runbook · **Audience:** Maintainers running the build pipeline, packaging, or compliance checks locally or in CI. · **Version:** v0.11.0-alpha.1

MCOS ships a small set of PowerShell scripts and GitHub Actions workflows that cover hot-deploy, the full CI build/test/package gate, version badge synchronization, and Forsetti compliance enforcement. This page documents each one, its call graph, and known edge cases.

---

## Script call graph

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart TD
    classDef core fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef ext fill:#031827,stroke:#5AE8FF,color:#A8DCFF;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef gov fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;
    classDef store fill:#0a0a1a,stroke:#5a00e8,color:#d4c4ff;

    GHA[GitHub Actions push or PR]:::ext

    subgraph CI[CI workflows]
        W1[windows-build-test-package.yml]:::core
        W2[forsetti-compliance.yml]:::gov
        W3[ai-contributor-guard.yml]:::gov
    end

    GHA --> W1
    GHA --> W2
    GHA --> W3

    subgraph Scripts[scripts/]
        PKG[Package-MasterControlOrchestrationServer.ps1]:::core
        RESOLVE[Resolve-MasterControlToolchain.ps1]:::store
        BADGE[Sync-RepositoryVersionBadges.ps1]:::ext
        FORSETTI[check-mastercontrol-forsetti.ps1]:::gov
        DEPLOY[Deploy-LocalLive.ps1]:::pool
    end

    subgraph Installer[installer/]
        MSI[Build-Msi.ps1]:::core
    end

    W1 --> PKG
    W2 --> FORSETTI
    PKG --> RESOLVE
    PKG --> MSI
    PKG -->|cmake configure + build + ctest| CMake[(cmake / ctest)]:::store

    DEPLOY -.->|hot-swap binaries| LiveSvc[Live service path]:::pool
```

---

## Deploy-LocalLive.ps1 — hot-deploy

`scripts\Deploy-LocalLive.ps1` copies a freshly built binary tree over the live install path without uninstalling the MSI. Use it during inner-loop development to avoid full package/install cycles.

```powershell
# Default: release preset, stops+restarts the service automatically
.\scripts\Deploy-LocalLive.ps1

# Debug binaries, skip service restart
.\scripts\Deploy-LocalLive.ps1 -Preset debug -NoRestart
```

| Parameter | Default | Effect |
|---|---|---|
| `-Preset` | `release` | Which `build\<preset>` tree to copy from |
| `-NoRestart` | `false` | Skip `Stop-Service` / `Start-Service` around the copy |
| `-TargetPath` | `C:\Program Files\Master Control Orchestration Server\` | Override install destination |

The script requires elevation (it writes into `Program Files`) and uses the `DEPLOY_LOCAL_LIVE` CMake target internally when invoked via `cmake --build --target DEPLOY_LOCAL_LIVE`.

**Live service path mismatch note:** `cmake --install` puts binaries under `build\release\_payload\`. `Deploy-LocalLive.ps1` reads from that tree. If `cmake --install` has not been run after a rebuild, the script copies stale binaries. Always run `cmake --build --preset release` and `cmake --install --preset release` first, then deploy.

---

## Package-MasterControlOrchestrationServer.ps1 — full pipeline

The primary packaging entry point. Orchestrates configure → build → test → stage → MSI in a single call.

```powershell
# Full release pipeline
.\scripts\Package-MasterControlOrchestrationServer.ps1 -Preset release

# Skip rebuild, repackage staged payload
.\scripts\Package-MasterControlOrchestrationServer.ps1 -Preset release -SkipBuild

# Skip tests (not recommended for release cuts)
.\scripts\Package-MasterControlOrchestrationServer.ps1 -Preset release -SkipTests
```

### Internal sequence

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart LR
    classDef core fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef store fill:#0a0a1a,stroke:#5a00e8,color:#d4c4ff;

    A[Resolve-MasterControlToolchain.ps1]:::store
    B[Enter-McDevShell\nLaunch-VsDevShell.ps1 amd64]:::core
    C[cmake --preset release configure]:::core
    D[cmake --build --preset release]:::core
    E[ctest --test-dir build/release\n-C Release --output-on-failure]:::pool
    F[cmake --install --preset release\nto build/_payload/]:::core
    G[Build-Msi.ps1\nFiles.wxs harvest + wix build]:::core
    H[dist/packages/release/*.msi]:::pool
    I[dist/packages/release/*.zip]:::pool

    A --> B --> C --> D --> E --> F --> G
    G --> H
    G --> I
```

**Output artifacts:**

| Artifact | Location | Description |
|---|---|---|
| MSI | `dist\packages\release\MasterControlOrchestrationServer-v0.11.0-alpha.1-win-x64.msi` | Windows Installer package (~23 MB) |
| ZIP | `dist\packages\release\MasterControlOrchestrationServer-v0.11.0-alpha.1-win-x64.zip` | Zip distribution (includes zip-only docs) |
| Payload tree | `build\release\_payload\` | Staged install tree (MSI and ZIP source) |

---

## Build-Msi.ps1 — MSI construction

Called by `Package-MasterControlOrchestrationServer.ps1` after staging. Operates in three steps:

1. **Harvest** `build\_payload\` into `Files.wxs` — one WiX `Component` per file. Special file IDs assigned to `MasterControlOrchestrationServer.exe`, `MasterControlShell.exe`, and `MasterControlBootstrapper.exe` so the shortcut fragment can reference them.
2. **Version mapping** via `ConvertTo-MsiProductVersion`: `v0.11.0-alpha.1` maps to MSI `ProductVersion = 0.11.0.1`. Alpha ordinal becomes the build field; rc.N also maps to build field.
3. **`wix build`** with all `.wxs` sources under `installer\` — requires WiX v5.0.2 global tool and `WixToolset.UI.wixext` + `WixToolset.Util.wixext` extensions.

```powershell
# Version mapping examples
# v0.11.0-alpha.1 -> 0.11.0.1
# v0.11.0         -> 0.11.0.0
# v0.11.0-rc.3    -> 0.11.0.3
```

**Known WIX1163 warnings:** two VBScript-deprecation warnings (`WIX1163`) appear in every build output. They originate in the `WixToolset.Util.wixext` custom action layer and are carried forward from the upstream WiX extension. They do not affect MSI behavior and are not suppressed — suppressing them would mask any new WIX1163 regressions.

---

## Sync-RepositoryVersionBadges.ps1 — version drift detector

After bumping `VERSION.json`, run this script to keep `README.md` badges, `vcpkg.json` `version-string`, and `Versions.md` headers aligned.

```powershell
.\scripts\Sync-RepositoryVersionBadges.ps1
```

**Known multi-line README regex gap:** the script's badge regex only matches single-line badge declarations. If `README.md` badge markup spans multiple lines (e.g. a long URL wrapped with a backslash continuation), the regex will not match and the badge will not be updated — the script exits silently without error. After any `VERSION.json` bump, manually verify that `README.md`, `Versions.md`, and `CHANGELOG.md` reflect the new version string. This gap is tracked and a fix (multi-line regex mode) is deferred.

---

## check-mastercontrol-forsetti.ps1 — compliance gate

Enforces Forsetti module manifest integrity and architecture invariants. Runs as part of the `forsetti-compliance.yml` CI workflow and is also a release-gate step.

```powershell
powershell -NoProfile -ExecutionPolicy Bypass `
  -File scripts\check-mastercontrol-forsetti.ps1
```

The script asserts:

| Check | What it verifies |
|---|---|
| Module IDs | All 16 default-activated module IDs exist with matching JSON manifests |
| Protected set | Membership is exactly `{configuration, runtime-inventory, command-logic-unit, dashboard-ui}` |
| CLU manifest | Does not request UI capabilities directly |
| IAP product IDs | Each shipped module has a corresponding IAP product ID |
| Required interfaces | `MasterControlContracts.h` declares the required interface list |
| Entitlement provider | Runtime hosts a real `FileBackedEntitlementProvider` (not the bypass variant) |

Failures block merge. Run locally before opening a PR if you touch `MasterControlContracts.h`, any module manifest, or `MasterControlModules.cpp`.

---

## GitHub Actions workflows

| Workflow | Trigger | Purpose | Blocks merge? |
|---|---|---|---|
| `windows-build-test-package.yml` | push, PR, manual | cmake configure + build + ctest + MSI package + bootstrapper preflight | Yes |
| `forsetti-compliance.yml` | push, PR, manual | Runs `check-mastercontrol-forsetti.ps1` | Yes |
| `ai-contributor-guard.yml` | push, PR, manual | Rejects commits whose author/committer/trailer names any AI vendor | Yes |

### CI environment

The Windows runner image is `windows-2025-vs2026` (Visual Studio 2026 / v145 toolchain). Do not use `windows-latest` — it resolves to a different image that lacks the v145 component set. See [Infrastructure](Infrastructure) for the full toolchain requirements.

vcpkg runs in manifest mode. `VCPKG_ROOT` must be set in the runner environment or passed via the workflow's `env:` block. The `Resolve-MasterControlToolchain.ps1` helper discovers vcpkg from `VCPKG_ROOT`.

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart LR
    classDef core fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef gov fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;

    Push[push / PR]:::ext
    Guard[ai-contributor-guard]:::gov
    Forsetti[forsetti-compliance]:::gov
    Windows[windows-build-test-package]:::core

    Push --> Guard
    Push --> Forsetti
    Push --> Windows

    Guard -->|pass| Merge[Merge eligible]:::pool
    Forsetti -->|pass| Merge
    Windows -->|pass| Merge

    Guard -->|fail| Block[Merge blocked]:::gov
    Forsetti -->|fail| Block
    Windows -->|fail| Block
```

---

## Release flow

All three artifacts must exist before publishing a GitHub release:

1. `VERSION.json` bumped (`current_version`, `current_tag`, `history[0]`).
2. `CHANGELOG.md` entry added under the new version header.
3. `README.md` and `Versions.md` badges updated (run `Sync-RepositoryVersionBadges.ps1` and verify manually for the multi-line gap above).
4. `windows-product-gate` check green on the tagged commit.

```powershell
git add CHANGELOG.md VERSION.json README.md Versions.md
git commit -m "release: v0.11.0-alpha.1"
git tag v0.11.0-alpha.1
git push --follow-tags
# After the windows-product-gate passes:
gh release create v0.11.0-alpha.1 --title "v0.11.0-alpha.1" --notes-from-tag
```

---

## Related pages

[Infrastructure](Infrastructure) · [Packaging and MSI](Packaging-and-Gateway-Binary) · [Release Gate](Release-Gate) · [Architecture Decisions](Architecture-Decisions) · [Versions](Versions) · [Operations](Operations)
