# Troubleshooting

> **Type:** Runbook · **Audience:** Operators · **Version:** `v0.11.0-alpha.1` · **Time:** 5–20 min per scenario

Symptom-first guide to the most common MCOS failure modes. Start with the top-level decision tree, then jump to the matching numbered section.

---

## Top-level decision tree

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart TD
    classDef core fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef bad fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;

    Start["No response from MCOS"]:::core
    Q1{"Get-Service MasterControlProgram\nStatus?"}:::core
    Q2{"curl :7300/api/health\nreturns ok?"}:::core
    Q3{"darkOrQuarantined > 0?"}:::core
    Q4{"gateway.health = unknown?"}:::core

    Start --> Q1
    Q1 -->|Stopped| S1["Service won't start\nSee §1"]:::bad
    Q1 -->|Running| Q2
    Q2 -->|"Connection refused"| S2["Port conflict or bind failure\nSee §1"]:::bad
    Q2 -->|timeout| S10["Service hung\nSee §10"]:::bad
    Q2 -->|ok but degraded| Q3
    Q3 -->|yes| S3["Pool worker crashing\nSee §2 and §3"]:::bad
    Q3 -->|no| Q4
    Q4 -->|yes| S5["Gateway adapter probe failed\nSee §5"]:::bad
    Q4 -->|no| S12["Check /api/diagnostics/events\n?severity=error\nSee §12"]:::bad
```

---

## Quick reference — symptom to section

| Symptom | Section |
|---------|---------|
| Service won't start / port conflict | §1 |
| `darkOrQuarantined > 0` in health summary | §2 |
| Pool worker keeps crashing / restart loop | §3 |
| LAN clients can't find the host | §4 |
| Gateway `state=running, health=unknown` | §5 |
| 403 on a privileged action | §6 |
| Disk filling with `telemetry.jsonl` | §7 |
| `cmd not recognized` mid-build | §8 |
| sqlite pool keeps crashing | §9 |
| Service hung — no response, can't stop | §10 |
| Where are the logs | §11 |
| Reachable count drift — 26 vs 21 MCP servers | §12 |

---

## §1. Service won't start / port conflict

**Symptoms:** `Get-Service MasterControlProgram` shows `Stopped`; service fails to start; `/api/health` gives connection refused.

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart TD
    classDef core fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef bad fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;

    A["Start-Service MasterControlProgram fails"]:::core
    A --> B{"Port 7300 in use?"}:::core
    B -->|yes| C["Stop conflicting process\nor change adminPort in mcos.config.json\nthen restart"]:::bad
    B -->|no| D{"Port 8080 in use?"}:::core
    D -->|yes| E["Stop conflicting process\nor change gatewayPort\nthen restart"]:::bad
    D -->|no| F{"Permissions error in logs?"}:::core
    F -->|yes| G["Run elevated PowerShell\nVerify write access to %PUBLIC%\\Documents"]:::bad
    F -->|no| H["Run bootstrapper preflight\nMasterControlBootstrapper.exe preflight"]:::pool
```

**Diagnosis:**

```powershell
# Which process owns port 7300?
Get-NetTCPConnection -LocalPort 7300 -ErrorAction SilentlyContinue

# Which process owns port 8080 (MCP gateway)?
Get-NetTCPConnection -LocalPort 8080 -ErrorAction SilentlyContinue

# Check runtime and installer event logs
$logRoot = "$env:PUBLIC\Documents\Master Control Orchestration Server\logs"
Get-Content "$logRoot\runtime\events.jsonl" -Tail 50
Get-Content "$logRoot\installer\events.jsonl" -Tail 30
```

**Resolution:**

- Port conflict: stop the conflicting process or change the MCOS port in `mcos.config.json` fields `adminPort` / `gatewayPort`, then restart.
- Permissions error: confirm elevated session and that the service account has write access to `%PUBLIC%\Documents\`.
- Run bootstrapper preflight for structured diagnostics:

```powershell
& "C:\Program Files\Master Control Orchestration Server\MasterControlBootstrapper.exe" preflight
```

---

## §2. Health summary shows `darkOrQuarantined > 0`

**Symptom:** `GET /api/health/summary` returns `pools.darkOrQuarantined: N` where N > 0.

**Diagnosis:**

```powershell
# Identify which pools are dark or quarantined
Invoke-RestMethod 'http://127.0.0.1:7300/api/pools' |
    Select-Object -ExpandProperty pools |
    Where-Object { $_.state -in 'Dark','Quarantined' } |
    Select-Object poolId, state, kind |
    Format-Table -AutoSize

# Check supervisor log for the affected pool
$logRoot = "$env:PUBLIC\Documents\Master Control Orchestration Server\logs"
Get-Content "$logRoot\supervisor\events.jsonl" -Tail 100 |
    Where-Object { $_ -match '"poolId":"<your-pool-id>"' }
```

**Resolution:**

1. Drain: `Invoke-RestMethod -Method POST http://127.0.0.1:7300/api/pools/<id>/drain`
2. Check the supervisor log for exit codes and error messages.
3. Verify the pool's `executablePath` exists and is executable.
4. Verify `template.environment` values are correct (fixed in v0.10.21 — pools now honor the env block).
5. Scale back up: `Invoke-RestMethod -Method POST http://127.0.0.1:7300/api/pools/<id>/scale`

---

## §3. Pool worker keeps crashing / restart loop

**Symptom:** A pool's instance count drops to 0 repeatedly; supervisor keeps restarting workers; supervisor log shows repeated `pool_worker_restart` events.

**Diagnosis:**

```powershell
$logRoot = "$env:PUBLIC\Documents\Master Control Orchestration Server\logs"

# Supervisor crash pattern
Get-Content "$logRoot\supervisor\events.jsonl" -Tail 200 |
    Where-Object { $_ -match '"event":"pool_worker' } |
    ForEach-Object { $_ | ConvertFrom-Json } |
    Select-Object capturedAtUtc, event, message |
    Format-List

# Runtime warn+ events
Get-Content "$logRoot\runtime\events.jsonl" -Tail 100

# Pool handshake results from self-test
Invoke-RestMethod 'http://127.0.0.1:7300/api/diagnostics/self-test' |
    Select-Object -ExpandProperty rows |
    Where-Object { $_.category -eq 'pool_handshake' } |
    Format-Table name, result, message -AutoSize
```

**Common causes:**

| Cause | Fix |
|-------|-----|
| `executablePath` not found | Verify path exists; use absolute path, no env vars in path string |
| Environment block not expanded | Check `template.environment` fields are literal values (v0.10.21 fix) |
| Port already in use | Pool worker bound to a port that conflicts; adjust `logicalMcpUrl` port |
| Missing runtime dependency | Run the worker executable manually from the same working directory to capture its stderr |
| Quarantine backoff not expired | Wait for the backoff window, or drain + scale to reset |

---

## §4. LAN clients can't find the host

**Diagnosis chain — run in order, first failure identifies the cause:**

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart TD
    classDef core fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef bad fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;

    A["Service running?\nGet-Service MasterControlProgram"]:::core
    B["Network profile Private or Domain?\nGet-NetConnectionProfile"]:::core
    C["Firewall rules present?\nGet-NetFirewallRule -DisplayName 'MCOS *'"]:::core
    D["DNS-SD responding?\nResolve-DnsName _mcos._tcp.local -Type PTR"]:::core
    E["Discovery doc reachable from remote host?\nInvoke-RestMethod http://host-ip:7300/api/discovery"]:::core
    DONE["Discovery healthy"]:::pool

    FIXSVC["Start-Service MasterControlProgram"]:::bad
    FIXNET["Reclassify network to Private\nor bind to LAN-only NIC"]:::bad
    FIXFW["Re-run MSI with firewall checkbox ON\nor apply New-NetFirewallRule snippets\nfrom Dashboard > Discovery"]:::bad
    FIXDNS["Check runtime\\events.jsonl\nfor DnsServiceRegister error"]:::bad
    FIXBIND["Wrong bindAddress or missing firewall rule\nSet bindAddress to LAN IP in mcos.config.json"]:::bad

    A -->|Running| B
    A -->|Stopped| FIXSVC
    B -->|Private or Domain| C
    B -->|Public| FIXNET
    C -->|4 rules Enabled| D
    C -->|Missing or Disabled| FIXFW
    D -->|PTR returned| E
    D -->|Empty| FIXDNS
    E -->|JSON returned| DONE
    E -->|Connection refused| FIXBIND
```

**Common cause 1 — Public network profile:** Run `Get-NetConnectionProfile`. If `NetworkCategory` is `Public`, change to Private in Windows Settings → Network. MCOS firewall rules scope to `Private,Domain` by default.

**Common cause 2 — Missing firewall rules:** The MSI firewall checkbox was unticked at install time. Apply the four `New-NetFirewallRule` snippets from Dashboard → Discovery, or re-run the MSI with the checkbox enabled.

**Common cause 3 — Wrong bind address:** Multi-homed host bound to the wrong NIC. Set `bindAddress` in `mcos.config.json` to the LAN-facing IP, restart the service, re-issue client bundles.

Ports used: Admin HTTP 7300, MCP Gateway 8080, mDNS UDP 5353, UDP beacon 7301.

---

## §5. Gateway `state=running, health=unknown`

**Symptom:** `GET /api/health/summary` shows `gateway.health: "unknown"`. MCP port 8080 may not be accepting connections.

**Diagnosis:**

```powershell
# Gateway state detail
Invoke-RestMethod 'http://127.0.0.1:7300/api/health/summary' |
    Select-Object -ExpandProperty gateway | Format-List

# Runtime events for gateway adapter errors
$logRoot = "$env:PUBLIC\Documents\Master Control Orchestration Server\logs"
Get-Content "$logRoot\runtime\events.jsonl" -Tail 100 |
    Where-Object { $_ -match '"component":"gateway"' }

# Is port 8080 in use by something else?
Get-NetTCPConnection -LocalPort 8080 -ErrorAction SilentlyContinue
```

**Resolution:** The `NativeHttpSysGatewayAdapter` (HTTP.sys) is the only shipping substrate. If `health=unknown`, the HTTP.sys adapter failed to bind port 8080. Check:

1. Port 8080 not in use: `Get-NetTCPConnection -LocalPort 8080`
2. HTTP.sys URL reservation: `netsh http show urlacl | Select-String 8080`
3. Firewall rule for port 8080 present and enabled: `Get-NetFirewallRule -DisplayName 'MCOS *'`

---

## §6. 403 on a privileged action

**Symptom:** `HTTP 403 Forbidden` with `"errorMessage": "Required privilege missing: <flag>"`.

**Diagnosis:**

```powershell
$clientId = "your-client-id"
$base = "http://127.0.0.1:7300"

# Check client exists and is enabled
Invoke-RestMethod "$base/api/clients/$clientId" |
    Select-Object clientId, enabled, disabledAtUtc

# Check current privileges
(Invoke-RestMethod "$base/api/clients/$clientId").privileges | Format-List
```

**Resolution:**

```powershell
# Grant the missing privilege (full-struct replace — include all flags you want to keep)
$body = @{
    canCreateMcpServers      = $true
    canModifyMcpServers      = $true
    canRemoveMcpServers      = $false
    canCreateSubAgents       = $false
    canModifySubAgents       = $false
    canRemoveSubAgents       = $false
    canManageClients         = $false
    canManageModules         = $false
    canChangeGovernancePolicy = $false
} | ConvertTo-Json

Invoke-RestMethod -Method POST `
    -Uri "$base/api/clients/$clientId/privileges" `
    -ContentType 'application/json' `
    -Body $body

# Re-enable if the client was disabled
Invoke-RestMethod -Method POST "$base/api/clients/$clientId/enable"
```

> `POST /api/clients/{id}/privileges` replaces the **entire** privilege struct atomically. Fields not included default to `false`. Include all flags you want to retain.

---

## §7. Disk filling with `telemetry.jsonl`

**Symptom:** `%PUBLIC%\Documents\Master Control Orchestration Server\logs\runtime\telemetry.jsonl` growing large.

**Context:** `telemetry.jsonl` is the dashboard sampler stream (separate from `events.jsonl`). Log rotation triggers at 50 MB (`kLogRotationBytes`), added in v0.10.21. Pre-v0.10.21 this file grew unbounded (reached 25.7 MB / 101 K snapshots at audit time).

**Diagnosis:**

```powershell
$logRoot = "$env:PUBLIC\Documents\Master Control Orchestration Server\logs\runtime"

Get-Item "$logRoot\telemetry.jsonl", "$logRoot\telemetry.1.jsonl" `
    -ErrorAction SilentlyContinue |
    Select-Object Name, @{N='SizeMB'; E={[math]::Round($_.Length/1MB,1)}} |
    Format-Table -AutoSize
```

If both files are near 50 MB and rotation has not fired, check `runtime\events.jsonl` for rotation errors. A service restart forces a fresh file. Only two files are retained per component — live + one rotated.

---

## §8. `cmd not recognized` mid-build

**Symptom:** Build fails partway with `'cmd' is not recognized as an internal or external command`, or WiX fails to find tools.

**Cause:** `Launch-VsDevShell.ps1` mutates `$env:PATH` in-process. On the **third invocation** within the same PowerShell session it drops `System32` from PATH, making `cmd.exe` and system tools unreachable.

**Workaround — if build artifacts already exist:**

```powershell
scripts\Package-MasterControlOrchestrationServer.ps1 `
    -Preset release `
    -Version 0.11.0-alpha.1 `
    -SkipBuild `
    -SkipTests
```

`-SkipBuild -SkipTests` bypasses the VsDevShell invocations for the compile/test phases and runs only cmake install and WiX packaging.

**Clean-room fix:** Open a fresh elevated PowerShell session and run the full pipeline from step 1. The corruption only occurs within a session that has already invoked `Launch-VsDevShell.ps1` twice.

---

## §9. sqlite pool keeps crashing

**Symptom:** The `mcp-server-sqlite` pool worker exits repeatedly; supervisor log shows `exitCode=1` within ~1 s of spawn.

**Historical context (v0.10.19 fix):** Pre-v0.10.19 the sqlite pool seeded via `npx -y mcp-server-sqlite-npx`, which failed under the MCOS SYSTEM-account supervisor because the native `node_sqlite3.node` module couldn't load from SYSTEM's npm cache. v0.10.19 seeded directly against `C:\WINDOWS\system32\config\systemprofile\AppData\Roaming\npm\mcp-server-sqlite-npx.cmd`.

**Diagnosis on v0.10.19+:**

```powershell
# Check the pool template executablePath
Invoke-RestMethod 'http://127.0.0.1:7300/api/pools' |
    Select-Object -ExpandProperty pools |
    Where-Object { $_.poolId -match 'sqlite' } |
    Select-Object -ExpandProperty template |
    Format-List executablePath, arguments
```

The `executablePath` must be an absolute path that does not rely on `%PATH%` lookup. Test it manually from an elevated command prompt. If the binary is absent, the seed skips and sqlite remains a catalog placeholder (honest-unavailable sentinel preserved).

---

## §10. Service hung — no response, can't stop

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart LR
    classDef core fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef bad fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;

    A["Stop-Service MasterControlProgram -Force"]:::core
    A -->|stops| B["Start-Service MasterControlProgram"]:::pool
    A -->|still running after 30s| C["Get PID\nGet-WmiObject Win32_Service\n-Filter Name=MasterControlProgram"]:::bad
    C --> D["taskkill /PID pid /F"]:::bad
    D --> E["Collect logs before restart\nCopy runtime\\* to Desktop"]:::core
    E --> F["Start-Service MasterControlProgram"]:::pool
```

```powershell
# Get service PID and force-kill if needed
$svc = Get-WmiObject Win32_Service -Filter "Name='MasterControlProgram'"
$spid = $svc.ProcessId

Stop-Service MasterControlProgram -Force -ErrorAction SilentlyContinue

if ($spid -gt 0) { taskkill /PID $spid /F }

# Collect logs before restart
$logRoot = "$env:PUBLIC\Documents\Master Control Orchestration Server\logs"
$dest = "$env:USERPROFILE\Desktop\mcos-hung-$(Get-Date -Format yyyyMMdd-HHmmss)"
New-Item -ItemType Directory -Force -Path $dest | Out-Null
Copy-Item "$logRoot\runtime\*" $dest -ErrorAction SilentlyContinue

# Restart and verify
Start-Service MasterControlProgram
Invoke-RestMethod http://127.0.0.1:7300/api/health
```

When MCOS stops, the Win32 Job Object with `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE` ensures all worker processes die atomically. If the service process itself is hung, killing it via `taskkill /F` is safe — workers will be killed by the OS when the job object closes.

---

## §11. Where are the logs

All log files live under `%PUBLIC%\Documents\Master Control Orchestration Server\logs\`:

| Log file | Component | Contents |
|----------|-----------|---------|
| `installer\events.jsonl` | installer | MSI and bootstrapper lifecycle |
| `runtime\events.jsonl` | runtime | warn+ telemetry events (v0.10.21+) |
| `runtime\telemetry.jsonl` | runtime | Dashboard sampler stream |
| `supervisor\events.jsonl` | supervisor | Pool worker lifecycle, crashes, restarts |
| `shell\events.jsonl` | shell | WinUI shell lifecycle and interactions |

Rotated files: `<name>.1.jsonl` (rotation at 50 MB, v0.10.21+). The installer also writes a pointer file to `%USERPROFILE%\Desktop\MasterControlOrchestrationServer-install-log-pointer.txt`.

```powershell
$logRoot = "$env:PUBLIC\Documents\Master Control Orchestration Server\logs"

# Tail active runtime warn+ log
Get-Content "$logRoot\runtime\events.jsonl" -Tail 100 -Wait

# Tail supervisor for pool crash analysis
Get-Content "$logRoot\supervisor\events.jsonl" -Tail 100 -Wait

# Query via API — warn+ events from diagnostics surface
Invoke-RestMethod 'http://127.0.0.1:7300/api/diagnostics/events?severity=warn&max=50' |
    ConvertTo-Json -Depth 3
```

---

## §12. Reachable-count drift — 26 vs 21 MCP servers (historical)

**Context (resolved in v0.11.0):** In earlier versions the dashboard showed 26 MCP servers registered but only 21 reachable. Caused by stale `ListTools` cache entries for npx-hosted servers that had never fully started, and a TCP-probe `status` field that stayed `offline` for stdio-supervised pools even when they were `Ready`.

**Resolved in v0.11.0:** Pool seeds for npx-based MCP servers use correct direct paths. The `ListTools` cache refresh now runs unconditionally (v0.10.19). The `status` field overrides to `online` when `readyInstanceCount > 0` (v0.10.19). As of `v0.11.0-alpha.1` all 32 pools (25 MCP + 7 sub-agents) show consistent reachable counts.

If you see reachable-count drift on v0.11.0+:

```powershell
# Check pool_handshake results from self-test
Invoke-RestMethod 'http://127.0.0.1:7300/api/diagnostics/self-test' |
    Select-Object -ExpandProperty rows |
    Where-Object { $_.category -eq 'pool_handshake' } |
    Format-Table name, result, message -AutoSize

# Check for handshake failures in diagnostics
Invoke-RestMethod 'http://127.0.0.1:7300/api/diagnostics/events?severity=warn&max=50' |
    ConvertTo-Json -Depth 3
```

Drain and scale the affected pools to force a fresh handshake.

---

## Related pages

[Daily-Operations](Daily-Operations) · [Maintenance](Maintenance) · [Operations](Operations) · [Telemetry-and-Activity](Telemetry-and-Activity) · [API-Reference](API-Reference) · [LAN-Discovery](LAN-Discovery) · [Windows-Firewall-LAN-Mode](Windows-Firewall-LAN-Mode) · [Worker-Pools](Worker-Pools)
