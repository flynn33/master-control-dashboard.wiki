# Packaging and MSI

> **Type:** Reference · **Audience:** Operators installing MCOS; maintainers building and publishing a release. · **Version:** v0.11.0-alpha.1

MCOS ships as a Windows Installer MSI plus a companion ZIP. Both are produced by `scripts\Package-MasterControlOrchestrationServer.ps1` from a staged CMake install tree. There is no external gateway binary — the MCP gateway is the in-process `NativeHttpSysGatewayAdapter` running inside `MasterControlServiceHost.exe`.

---

## Packaging pipeline

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart LR
    classDef core fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef ext fill:#031827,stroke:#5AE8FF,color:#A8DCFF;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef store fill:#0a0a1a,stroke:#5a00e8,color:#d4c4ff;

    SRC[Source tree]:::store
    VCPKG[vcpkg manifest restore]:::ext
    CFG[cmake --preset release\nconfigure]:::core
    BLD[cmake --build --preset release]:::core
    TST[ctest -C Release\n--output-on-failure]:::pool
    INST[cmake --install\nbuild/release/_payload/]:::core
    HARVEST[Build-Msi.ps1\nHarvest payload to Files.wxs]:::core
    WIX[wix build v5.0.2\nFiles.wxs + MasterControl.wxs\n+ ShortcutsFragment.wxs\n+ CustomActions.wxs]:::core
    MSI[MasterControlOrchestrationServer\n-v0.11.0-alpha.1-win-x64.msi]:::pool
    ZIP[MasterControlOrchestrationServer\n-v0.11.0-alpha.1-win-x64.zip]:::pool

    SRC --> VCPKG --> CFG --> BLD --> TST --> INST --> HARVEST --> WIX --> MSI
    INST --> ZIP
```

---

## MSI installer flow

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart TD
    classDef core fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef gov fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;
    classDef store fill:#0a0a1a,stroke:#5a00e8,color:#d4c4ff;

    START([msiexec /i ...msi]):::core
    CA_PRE[CustomAction: MasterControlBootstrapper preflight]:::core
    FILES[Install files to Program Files]:::pool
    REG[Register Windows service\nMasterControlProgram - Automatic]:::core
    SHORTCUTS[Create Start Menu + Desktop shortcuts]:::pool
    CA_POST[CustomAction: MasterControlBootstrapper validate]:::core
    DONE([Installation complete]):::pool

    START --> CA_PRE --> FILES --> REG --> SHORTCUTS --> CA_POST --> DONE

    FAIL[Roll back - remove files and service]:::gov
    CA_PRE -->|preflight fail| FAIL
    CA_POST -->|validate fail| FAIL
```

---

## What the MSI installs

| Path under install dir | Contents |
|---|---|
| `MasterControlServiceHost.exe` | The orchestration runtime. Hosts the admin HTTP API, the in-process MCP gateway adapter (`NativeHttpSysGatewayAdapter`), the worker supervisor, the lease router, the telemetry aggregator, and the LAN discovery service. Runs as a Windows service (`MasterControlProgram`) or in `--console` mode. |
| `MasterControlShell.exe` | WinUI 3 operator shell with Tron-themed telemetry deck and section controls. |
| `MasterControlBootstrapper.exe` | Preflight / install / validate / repair / uninstall lifecycle engine. Used by MSI custom actions. |
| `mcos-baseline-tools-worker.exe` | In-process baseline-tools MCP worker; managed by the supervisor. |
| `share\MasterControlOrchestrationServer\web\` | Browser dashboard static assets (`index.html`, `app.js`, `styles.css`). |
| `share\MasterControlOrchestrationServer\ForsettiManifests\` | 16 vendored Forsetti module manifests. |
| `share\MasterControlOrchestrationServer\profiles\` | Onboarding profile templates per client type. |
| `share\claude-plugins\mcos-control\` | Claude Code plugin source (bridge MCP server, sub-agents, slash commands). Register with `Register-McosControlPlugin.ps1`. |
| `Register-McosControlPlugin.ps1` | Helper script to junction or copy the plugin into `%USERPROFILE%\.claude\plugins\mcos-control`. Idempotent; `-Unregister` removes it. |
| `resources\clu\governance-profile.json` | CLU governance profile consumed at runtime by the governance bundle service. |
| Microsoft VC++ x64 runtime DLLs | Bundled from `Resolve-MasterControlToolchain.ps1 VcRuntimeDirectory`. |
| Microsoft Windows App SDK runtime DLLs | Bundled with the WinUI shell payload. |

## What the MSI does NOT install

| Item | Reason |
|---|---|
| Any external gateway binary | The MCP gateway is in-process (`NativeHttpSysGatewayAdapter` inside `MasterControlServiceHost.exe`). No external binary is required or distributed. |
| Windows Firewall rules | Firewall policy is host-administration state. See [Windows Firewall and LAN Mode](Windows-Firewall-LAN-Mode). |
| `mcos.json` configuration | Generated by `MasterControlBootstrapper.exe` preflight on first run, or preserved from a prior install. |

---

## In-process gateway adapter

The MCP gateway (`NativeHttpSysGatewayAdapter`) runs **inside** `MasterControlServiceHost.exe` on the Win32 HTTP.sys stack. It is not a supervised child process, not an external binary, and not separately installed or configured.

```text
AI client
  -> TCP :8080/mcp
  -> NativeHttpSysGatewayAdapter (HTTP.sys URL Group, in-process)
  -> MCOS Lease Router
  -> selected worker pool instance (stdio JSON-RPC bridge)
```

`cfg.mcpGateway.type` is retained in `mcos.json` for backward-compatible JSON deserialization. The runtime always constructs `NativeHttpSysGatewayAdapter` regardless of the value — no other substrate ships.

---

## MSI ProductVersion mapping

`installer\Build-Msi.ps1::ConvertTo-MsiProductVersion` maps semver to the four-field Windows Installer `ProductVersion`:

| Semver tag | MSI ProductVersion | Notes |
|---|---|---|
| `v0.11.0-alpha.1` | `0.11.0.1` | Alpha ordinal → build field |
| `v0.11.0` | `0.11.0.0` | Stable release |
| `v0.11.0-rc.3` | `0.11.0.3` | RC ordinal → build field |

Windows Installer treats each distinct `ProductVersion` as an upgrade target. The four-field format allows release candidates to be distinguished from stable releases.

---

## WiX build — known warnings

Two `WIX1163` warnings appear in every WiX build output:

```
warning WIX1163 : The custom action '<name>' is authored using VBScript which is deprecated.
```

These originate in `WixToolset.Util.wixext` 5.0.2 custom actions and are a known upstream issue. They do not affect MSI behavior, installer reliability, or Windows compatibility. They are not suppressed — suppression would mask any new `WIX1163` regressions introduced by future WiX extension upgrades.

---

## Post-install smoke tests

```powershell
# Bootstrapper preflight (layout + registry + service + governance + web assets + manifests)
& "C:\Program Files\Master Control Orchestration Server\MasterControlBootstrapper.exe" `
    preflight --json-output

# Runtime smoke (console mode — no service registration needed)
& "C:\Program Files\Master Control Orchestration Server\MasterControlServiceHost.exe" --console
# Look for: "Master Control Orchestration Server listening at http://<host>:7300"
# Then hit /api/health and /api/gateway/status
# Ctrl+C to stop

# Claude Code plugin registration (after install)
& "C:\Program Files\Master Control Orchestration Server\Register-McosControlPlugin.ps1"
```

---

## Uninstall

```powershell
# Via msiexec
msiexec /uninstall {ProductCode}

# Via Apps & Features or Settings > Apps
```

Uninstall removes binaries, web assets, manifests, runtime DLLs, registry hooks, and Start Menu entries. It does **not** remove:

- `mcos.json` and any operator-edited config under `%ProgramData%\Master Control Orchestration Server\` (preserved for upgrade round-trip).
- Windows Firewall rules — remove with `Get-NetFirewallRule -DisplayName 'MCOS *' | Remove-NetFirewallRule`.
- `%PUBLIC%\Documents\Master Control Orchestration Server\logs\` — preserved for post-uninstall audit.

---

## ZIP distribution

The ZIP artifact contains everything the MSI installs, plus zip-only files that the MSI excludes:

| File | ZIP only |
|---|---|
| `INSTALL.txt` | Yes — manual setup instructions |
| `START-HERE.txt` | Yes — quick orientation |
| `PACKAGE-METADATA.json` | Yes — artifact metadata |
| `Install-MasterControlOrchestrationServer.ps1` | Yes — PowerShell installer fallback |
| `*.preflight.json`, `preflight.log`, `*.pdb` | Excluded from both MSI and ZIP |

---

## Related pages

[Automation](Automation) · [Infrastructure](Infrastructure) · [Windows Firewall LAN Mode](Windows-Firewall-LAN-Mode) · [Release Gate](Release-Gate) · [ADR-003](ADR-003-mcp-gateway-substrate-decision) · [Versions](Versions) · [Quick Start](Quick-Start)
