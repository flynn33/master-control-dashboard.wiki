# Infrastructure

> **Type:** Reference · **Audience:** Maintainers setting up a build environment, configuring CI, or verifying toolchain requirements. · **Version:** v0.11.0-alpha.1

MCOS is a single-host Windows-native product. No cluster components, no remote control plane, no cloud dependencies. One Windows machine runs the service, the WinUI shell, and the browser admin UI. Remote AI agents on the LAN connect to it.

---

## Toolchain dependency graph

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart TB
    classDef core fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef ext fill:#031827,stroke:#5AE8FF,color:#A8DCFF;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef gov fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;
    classDef store fill:#0a0a1a,stroke:#5a00e8,color:#d4c4ff;

    VS[Visual Studio 2026 - v145 toolchain\nMSVC C++20 - cl.exe - link.exe]:::core
    SDK[Windows 11 SDK\nHTTP.sys - httpapi.lib\nWin32 DNS-SD - dnsapi.lib\nPDH - pdh.lib - DXGI]:::core
    WASDK[Windows App SDK 1.5\nWinUI 3 - XAML Islands]:::ext
    VCPKG[vcpkg manifest mode\nVCPKG_ROOT env required]:::store
    CMAKE[CMake 3.28\nPresets: debug and release]:::core
    WIX[WiX v5.0.2 dotnet global tool\nWixToolset.UI.wixext 5.0.2\nWixToolset.Util.wixext 5.0.2]:::ext
    DOTNET[.NET 8 SDK\nRequired for wix global tool]:::ext
    FORSETTI[Forsetti Framework\nvendor/forsetti/ sealed - no edits]:::gov
    CTEST[ctest\nTest runner bundled with CMake]:::pool

    VS --> CMAKE
    SDK --> CMAKE
    WASDK --> CMAKE
    VCPKG --> CMAKE
    CMAKE --> CTEST
    CMAKE --> PKG[Package-MasterControlOrchestrationServer.ps1]:::core
    DOTNET --> WIX
    WIX --> PKG
    FORSETTI --> VS
    PKG --> MSI[MasterControlOrchestrationServer-v0.11.0-alpha.1-win-x64.msi]:::pool
```

---

## VS toolchain — VS18 / v145

| Component | Requirement |
|---|---|
| Visual Studio edition | Visual Studio 2026 (any edition — Community sufficient) |
| Platform toolset | **v145** (`/MT` or `/MD`, C++20 standard) |
| Workloads required | Desktop development with C++; Windows App SDK / UWP tools |
| cl.exe version | 19.40+ (ships with v145) |
| Windows 11 SDK | 10.0.22621.0 or later |

**CI runner image:** `windows-2025-vs2026`. Do **not** use `windows-latest` — it resolves to a different image without the v145 component set. Set explicitly in every workflow that builds MCOS:

```yaml
runs-on: windows-2025-vs2026
```

Toolchain discovery at build time uses `Resolve-MasterControlToolchain.ps1`, which calls `vswhere.exe` to locate `VsDevCmd.bat` without hardcoding a VS Enterprise path.

---

## vcpkg — manifest mode

All C++ dependencies are declared in `vcpkg.json` at the repo root. vcpkg runs in **manifest mode**: it reads the manifest, restores dependencies into `build\vcpkg_installed\`, and CMake finds them via the vcpkg toolchain file.

**Required environment variable:**

```powershell
$env:VCPKG_ROOT = "D:\vcpkg"   # or wherever vcpkg is cloned
```

`Resolve-MasterControlToolchain.ps1` propagates `VCPKG_ROOT` into the dev shell environment. In CI, set it as a workflow-level `env:` key:

```yaml
env:
  VCPKG_ROOT: C:\vcpkg
```

vcpkg must be bootstrapped (`.\bootstrap-vcpkg.bat`) before first use. The manifest locks exact versions; running `vcpkg upgrade` without updating `vcpkg.json` will cause a version drift that breaks the build.

---

## CMake presets

```powershell
# Configure
cmake --preset debug    # Debug build with ASAN-friendly flags
cmake --preset release  # Release build, optimized

# Build
cmake --build --preset debug
cmake --build --preset release

# Test
ctest --preset debug --output-on-failure
ctest --preset release --output-on-failure

# Install (stage payload for packaging)
cmake --install build/release --prefix build/release/_payload
```

---

## Build artifact paths

| Artifact | Path |
|---|---|
| Debug binaries | `build\debug\` |
| Release binaries | `build\release\` |
| Staged install payload | `build\release\_payload\` |
| MSI output | `dist\packages\release\MasterControlOrchestrationServer-v0.11.0-alpha.1-win-x64.msi` |
| ZIP output | `dist\packages\release\MasterControlOrchestrationServer-v0.11.0-alpha.1-win-x64.zip` |
| Test results | `build\release\Testing\` |

---

## Target host requirements

| Host | Status | Notes |
|---|---|---|
| Windows 11 22H2+ | Supported | Primary developer target |
| Windows Server 2022 Datacenter (Desktop Experience) | Supported | Operator deployments; end-to-end validated |
| Windows Server Core | Not supported | XAML Islands require Desktop Experience |
| Windows 10 | Untested | May work with Windows App SDK 1.5 prerequisites |
| Linux / macOS | Not supported | Service host and shell are Win32-native |

### Hardware minimums

| Resource | Minimum | Recommended |
|---|---|---|
| CPU | 2 cores @ 2.0 GHz | 4 cores @ 3.0 GHz |
| RAM | 2 GB free | 4 GB free (8 GB with full sub-agent fleet) |
| Disk | 500 MB | 2 GB (logs, exports, vcpkg cache) |
| Network | 100 Mbps LAN | 1 Gbps LAN |

---

## Required MCP servers and sub-agents (maintainer Claude Code session)

The maintainer's Claude Code session uses local MCP servers and sub-agents defined in `.mcp.json` at the repo root. These are not part of the MCOS runtime — they support the maintainer's development workflow.

| Role | Tool / server | Notes |
|---|---|---|
| Filesystem access | `mcp-server-filesystem` | Scoped to repo root |
| Memory / context | `mcp-server-memory` | Persistent maintainer context |
| Sequential thinking | `mcp-server-sequential-thinking` | Complex multi-step planning |
| MCOS bridge | `mcos-control` plugin | Claude Code plugin in `share\claude-plugins\mcos-control\`; bridges to the live MCOS instance |
| Sub-agents | architect, sentinel, reviewer, debugger, documenter, etc. | Defined in `.claude\agents\` |

These MCP servers must be running and reachable for the maintainer session. If any are unavailable, document the blocker per the global operating contract before proceeding.

---

## Forsetti module boundaries

Forsetti framework code lives under `vendor/forsetti/`. It is **never modified** by MCOS work. MCOS modules are Core-facing (`MasterControlApp`, `MasterControlModules`, `MasterControlShell`, `MasterControlServiceHost`, `MasterControlBootstrapper`, `MasterControlBaselineToolsWorker`).

Module manifest boundaries must be preserved across every phase. The compliance gate (`scripts\check-mastercontrol-forsetti.ps1`) enforces this on every push.

---

## Service identity

```powershell
Get-Service MasterControlProgram | Format-List DisplayName, Status, StartType
```

| Property | Value |
|---|---|
| Service name | `MasterControlProgram` |
| Display name | `Master Control Orchestration Server` |
| Start type | Automatic |
| Log on as | LocalSystem (default) |
| Binary path | `C:\Program Files\Master Control Orchestration Server\MasterControlServiceHost.exe` |

---

## Persistent file layout

```text
%PUBLIC%\Documents\Master Control Orchestration Server\
└── logs\
    ├── installer\events.jsonl          (install-time events, <= 50 MB)
    ├── runtime\events.jsonl            (sev >= warn + boot self-test, <= 50 MB)
    ├── runtime\telemetry.jsonl         (dashboard sampler, <= 50 MB)
    ├── supervisor\events.jsonl         (pool spawn / crash / reject)
    └── shell\events.jsonl              (WinUI Shell lifecycle)

C:\Program Files\Master Control Orchestration Server\
├── MasterControlServiceHost.exe        (Windows service - in-process gateway adapter)
├── MasterControlShell.exe              (WinUI 3 operator UI)
├── MasterControlBootstrapper.exe       (preflight / repair CLI)
├── mcos-baseline-tools-worker.exe      (in-process baseline-tools MCP worker)
└── share\MasterControlOrchestrationServer\
    ├── web\                            (browser dashboard assets)
    ├── ForsettiManifests\              (16 module manifests)
    └── profiles\                       (onboarding profile templates)
```

---

## Validation checklist

| Surface | Coverage |
|---|---|
| Build + test | CI on every PR (`windows-2025-vs2026` runner) |
| Forsetti compliance | CI on every PR (`check-mastercontrol-forsetti.ps1`) |
| AI contributor guard | CI on every PR |
| Install / uninstall | Acceptance harness (`Test-MasterControlOrchestrationServerDeployment.ps1`) |
| Upgrade in place | Acceptance harness |
| Repair | Acceptance harness |
| Bootstrapper preflight | CI release gate + local smoke |

---

## Related pages

[Architecture](Architecture) · [Automation](Automation) · [Packaging and MSI](Packaging-and-Gateway-Binary) · [Windows Firewall LAN Mode](Windows-Firewall-LAN-Mode) · [Release Gate](Release-Gate) · [Versions](Versions) · [Troubleshooting](Troubleshooting)
