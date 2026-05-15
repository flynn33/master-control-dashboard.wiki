# Maintenance

> **Type:** Runbook · **Audience:** Operators · **Version:** `v0.11.0-alpha.1` · **Time:** 5–30 min depending on task

Install, repair, upgrade, backup, and uninstall procedures for MCOS. All MSI operations require an **elevated PowerShell session**. For day-to-day operations see [Daily-Operations](Daily-Operations). For build and packaging see [Operations](Operations).

---

## What files matter for backup

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart TD
    classDef core fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef store fill:#0a0a1a,stroke:#5a00e8,color:#d4c4ff;
    classDef gov fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;

    Root["%PUBLIC%\\Documents\\Master Control Orchestration Server\\"]:::core
    Root --> Config["mcos.config.json\nHIGH priority\nPool definitions + LAN clients\n+ operator config + active profile"]:::gov
    Root --> Logs["logs\\\ninstaller runtime supervisor shell\nevents.jsonl per-component"]:::store
    Root --> Export["exports\\\nGenerated config bundles\nGovernance packs - regenerable"]:::pool

    Config --> MinBackup["Minimum viable backup:\nconfig file only"]:::pool
    Logs --> FullBackup["Full backup:\nconfig + logs + exports"]:::pool
    Export --> FullBackup
```

| Path | Priority | Contents |
|------|----------|---------|
| `mcos.config.json` | **High** | Operator config, LAN clients, pool definitions, active profile |
| `logs\runtime\events.jsonl` | Medium | Persistent warn+ runtime events |
| `logs\supervisor\events.jsonl` | Medium | Pool worker lifecycle history |
| `logs\installer\` | Low | MSI/bootstrapper install history |
| `exports\` | Low | Generated bundles (fully regenerable) |

Full path: `%PUBLIC%\Documents\Master Control Orchestration Server\`

---

## Install

### Interactive MSI install

```powershell
msiexec /i "MasterControlOrchestrationServer-v0.11.0-alpha.1-win-x64.msi"
```

### Silent install with full logging

```powershell
msiexec /i "MasterControlOrchestrationServer-v0.11.0-alpha.1-win-x64.msi" `
    /qn `
    /l*v "$env:TEMP\mcos-install-$(Get-Date -Format yyyyMMdd-HHmmss).log"
```

### Verify after install

```powershell
Get-Service MasterControlProgram | Format-List Name, Status, StartType
Invoke-RestMethod http://127.0.0.1:7300/api/health
Invoke-RestMethod http://127.0.0.1:7300/api/diagnostics/self-test |
    Select-Object passed, failed
# expect: passed=40, failed=0
```

The MSI installs with startup type `Automatic`. The service name `MasterControlProgram` is preserved across all upgrades.

---

## Repair

If a binary is missing, a registry entry is corrupted, or a payload file was damaged:

```powershell
# Repair using the same or newer MSI — preserves config and state
msiexec /fa "MasterControlOrchestrationServer-v0.11.0-alpha.1-win-x64.msi"

# Or via the bootstrapper
& "C:\Program Files\Master Control Orchestration Server\MasterControlBootstrapper.exe" repair
```

`/fa` reinstalls all file payload, registry entries, and shortcuts unconditionally. `mcos.config.json` and the `logs\` tree under `%PUBLIC%\Documents\` are not touched.

```powershell
# Confirm after repair
Invoke-RestMethod http://127.0.0.1:7300/api/diagnostics/self-test |
    Select-Object passed, failed
# expect: passed=40, failed=0
```

If self-test still reports failures after repair, see [Troubleshooting](Troubleshooting).

---

## Upgrade

### Upgrade decision flow

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart TD
    classDef core fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef bad fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;

    Q1{"What is currently installed?"}:::core
    Q1 -->|"alpha.N"| Q2{"Upgrading to?"}:::core
    Q1 -->|"retail 0.X.Y"| Q3{"Newer retail?"}:::core

    Q2 -->|"alpha.N+1 or rc.N"| DirectUpgrade["Direct MSI upgrade\nmsiexec /i new.msi /qn"]:::pool
    Q2 -->|"retail 0.X.Y same patch"| WarnRetail["CAUTION: retail ProductVersion 0.X.Y.0\nis LOWER than alpha.N ProductVersion 0.X.Y.N\nWindows Installer will refuse\nUninstall alpha first or use 0.X.Y+1"]:::bad
    Q2 -->|"0.X+1.0 or higher"| DirectUpgrade

    Q3 -->|yes| DirectUpgrade
    Q3 -->|no| NoUpgrade["Same or older — MSI will refuse\nno action needed"]:::bad
```

### MSI ProductVersion ordering (Windows Installer)

| Semver tag | MSI ProductVersion | Upgrades over |
|------------|-------------------|---------------|
| `v0.11.0-alpha.1` | `0.11.0.1` | — (first in band) |
| `v0.11.0-alpha.2` | `0.11.0.2` | alpha.1 |
| `v0.11.0-rc.1` | `0.11.0.1` | — same ordinal as alpha.1, would conflict |
| `v0.11.0` retail | `0.11.0.0` | Lower than all alpha — **will NOT upgrade over alpha** |
| `v0.11.1` | `0.11.1.0` | All 0.11.0.x regardless of channel |

> **Warning:** The retail `v0.11.0` MSI (ProductVersion `0.11.0.0`) has a lower Windows Installer version ordinal than any `v0.11.0-alpha.N` MSI (ProductVersion `0.11.0.N`). Installing retail `v0.11.0` over an installed alpha will be **refused** by Windows Installer's upgrade table. To move from alpha to retail cleanly, either uninstall the alpha first, or advance to `v0.11.1+` (ProductVersion `0.11.1.0`, unambiguously newer than all 0.11.0.x).

> **Script note:** `installer\Build-Msi.ps1`'s `ConvertTo-MsiProductVersion` function currently only handles `rc.N` and retail suffixes. `alpha.N` and `beta.N` cause the script to throw. Alpha MSIs are produced by packaging as retail (`0.11.0`) and labeling the filename separately, or by using an `rc.N` tag to represent the alpha milestone.

### Upgrade sequence

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
sequenceDiagram
    participant Op as Operator
    participant SCM as Windows SCM
    participant MSI as Windows Installer
    participant FS as Filesystem

    Op->>SCM: Stop-Service MasterControlProgram
    SCM-->>Op: Service stopped
    Op->>MSI: msiexec /i new-version.msi /qn /l*v upgrade.log
    MSI->>FS: Remove old binaries - MajorUpgrade
    MSI->>FS: Install new payload
    MSI->>SCM: Re-register service
    MSI-->>Op: Install complete - service auto-starts
    Op->>Op: Invoke-RestMethod .../api/diagnostics/self-test
    Op->>Op: Verify passed=40 failed=0
```

### What survives an upgrade

- `mcos.config.json` (LAN clients, pool definitions, operator config)
- `%PUBLIC%\Documents\Master Control Orchestration Server\logs\` (all log files)
- `exports\` (generated bundles)
- Windows Firewall rules

### What gets replaced

- All binaries under `C:\Program Files\Master Control Orchestration Server\`
- Browser dashboard assets (`resources\web\`)
- `share\claude-plugins\mcos-control\` plugin tree
- Forsetti framework files
- Start Menu and Desktop shortcuts

### Upgrade command

```powershell
# Stop service before upgrade to avoid collisions with running child processes
Stop-Service MasterControlProgram

# Silent upgrade with logging
msiexec /i "MasterControlOrchestrationServer-vX.Y.Z-win-x64.msi" `
    /qn `
    /l*v "$env:TEMP\mcos-upgrade-$(Get-Date -Format yyyyMMdd-HHmmss).log"

# Verify
Get-Service MasterControlProgram | Format-List Status
Invoke-RestMethod http://127.0.0.1:7300/api/health
Invoke-RestMethod http://127.0.0.1:7300/api/diagnostics/self-test | Select-Object passed, failed
```

---

## Backup

### Minimum viable backup (config only)

```powershell
$ts   = Get-Date -Format yyyyMMdd-HHmmss
$root = "$env:PUBLIC\Documents\Master Control Orchestration Server"
$dest = "$env:USERPROFILE\Desktop\mcos-config-$ts.zip"

Compress-Archive -Path "$root\mcos.config.json" -DestinationPath $dest
Write-Host "Config backup: $dest"
```

### Full backup (config + logs + exports)

```powershell
$ts   = Get-Date -Format yyyyMMdd-HHmmss
$root = "$env:PUBLIC\Documents\Master Control Orchestration Server"
$dest = "$env:USERPROFILE\Desktop\mcos-full-$ts"

New-Item -ItemType Directory -Force -Path $dest | Out-Null
Copy-Item -Recurse -Path "$root\*" -Destination $dest
Compress-Archive -Path $dest -DestinationPath "$dest.zip"
Write-Host "Full backup: $dest.zip"
```

---

## Restore

```powershell
Stop-Service MasterControlProgram

$root = "$env:PUBLIC\Documents\Master Control Orchestration Server"

# From full backup archive
Expand-Archive -Path "mcos-full-<ts>.zip" -DestinationPath $root -Force

Start-Service MasterControlProgram

# Verify
Invoke-RestMethod http://127.0.0.1:7300/api/health
Invoke-RestMethod http://127.0.0.1:7300/api/diagnostics/self-test | Select-Object passed, failed
```

---

## Uninstall

### Standard uninstall (preserves config and logs)

```powershell
msiexec /x "MasterControlOrchestrationServer-v0.11.0-alpha.1-win-x64.msi" `
    /qn `
    /l*v "$env:TEMP\mcos-uninstall-$(Get-Date -Format yyyyMMdd-HHmmss).log"
```

Or from **Settings → Apps → Master Control Orchestration Server → Uninstall**.

The MSI removes all binaries, the Windows service registration, Start Menu entries, and the Programs and Features entry. It does **not** remove:

- `%PUBLIC%\Documents\Master Control Orchestration Server\` (config + logs preserved)
- Windows Firewall rules

### Clean uninstall (removes everything)

```powershell
# Standard uninstall first
msiexec /x "MasterControlOrchestrationServer-v0.11.0-alpha.1-win-x64.msi" /qn

# Remove persistent data
$root = "$env:PUBLIC\Documents\Master Control Orchestration Server"
Remove-Item -Recurse -Force $root -ErrorAction SilentlyContinue

# Remove firewall rules
Get-NetFirewallRule -DisplayName 'MCOS *' -ErrorAction SilentlyContinue |
    Remove-NetFirewallRule

# Confirm
Get-Service MasterControlProgram -ErrorAction SilentlyContinue
# expect: nothing returned (service removed)
```

After a clean uninstall, re-installing from the MSI generates a fresh `mcos.config.json` with defaults: new `instanceId` UUID, no LAN clients, no pools beyond the baseline seed.

---

## Move MCOS to a new host

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart LR
    classDef core fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;

    A["1. Full backup\non old host"]:::core
    B["2. Standard uninstall\non old host"]:::core
    C["3. Install MSI\non new host"]:::core
    D["4. Stop service\non new host"]:::core
    E["5. Restore backup\nto new host"]:::core
    F["6. Apply firewall rules\nif ports changed"]:::core
    G["7. Start service"]:::core
    H["8. Verify self-test\npassed=40 failed=0"]:::pool

    A --> B --> C --> D --> E --> F --> G --> H
```

After step 8, LAN-connected AI clients need to re-discover the new host. DNS-SD picks up the change within seconds for mDNS-capable clients. Manually configured clients need their `gatewayMcpUrl` updated to the new host's IP.

---

## Reset to factory defaults

Use when a config change broke something and you want a clean slate rather than hunting the specific field.

```powershell
Stop-Service MasterControlProgram

# Remove only the config — keep logs for diagnostic history
$root = "$env:PUBLIC\Documents\Master Control Orchestration Server"
Remove-Item "$root\mcos.config.json" -Force -ErrorAction SilentlyContinue

# Restart — MCOS regenerates config with defaults
Start-Service MasterControlProgram

Invoke-RestMethod http://127.0.0.1:7300/api/diagnostics/self-test | Select-Object passed, failed
```

Side effects of a factory reset: new `instanceId` (DNS-SD label changes), all LAN clients removed, all registered pools removed, all flags reset to defaults. The `FileBackedConfigurationService` re-seeds baseline catalog endpoints automatically.

---

## Start Menu and Desktop shortcuts

The MSI installs the following shortcuts:

| Shortcut | Target | Location |
|----------|--------|----------|
| Master Control Dashboard | Opens `http://127.0.0.1:7300/` in default browser | Start Menu + Desktop |
| Master Control Shell | `MasterControlShell.exe` | Start Menu + Desktop |
| Master Control Logs | Opens `%PUBLIC%\Documents\Master Control Orchestration Server\logs\` in Explorer | Start Menu |

Shortcuts are reinstalled by a Repair (`msiexec /fa`). They reference the install path directly — moving binaries without an MSI re-register breaks them.

---

## Related pages

[Operations](Operations) · [Release-Gate](Release-Gate) · [Configuration](Configuration) · [Troubleshooting](Troubleshooting) · [Versions](Versions) · [Windows-Firewall-LAN-Mode](Windows-Firewall-LAN-Mode) · [Daily-Operations](Daily-Operations)
