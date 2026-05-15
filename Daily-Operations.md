# Daily Operations

> **Type:** Runbook · **Audience:** Operators · **Version:** `v0.11.0-alpha.1` · **Time:** 5–15 min per task

Recurring operator tasks once MCOS is running: health checks, client monitoring, activity review, pool management, configuration changes, and diagnostic exports. For first-time install see [Quick-Start](Quick-Start). For upgrades, repair, and uninstall see [Maintenance](Maintenance).

The operator runs RDP into the host. The **WinUI shell** (`MasterControlShell.exe`) is the priority surface for any task that can be done from either surface. The **browser dashboard** (`http://127.0.0.1:7300/`) covers the full feature set and is accessible from any LAN machine.

---

## Is the host healthy? — decision flowchart

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart TD
    classDef core fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef bad fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;
    classDef gov fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;

    Start["Start of shift"]:::core
    SvcCheck["1. Service running?\nGet-Service MasterControlProgram"]:::core
    HealthAPI["2. GET /api/health/summary\nstatus=ok?"]:::core
    SelfTest["3. GET /api/diagnostics/self-test\npassed=40 failed=0?"]:::core
    Pools["4. Check pools\ndarkOrQuarantined=0?"]:::pool
    Activity["5. Scan activity ring\nany warn+ events?"]:::pool
    Done["Host healthy\nShift start complete"]:::pool

    FixSvc["Start-Service MasterControlProgram\nSee Troubleshooting"]:::bad
    Logs["Review supervisor and runtime events.jsonl\nSee Troubleshooting"]:::bad
    DiagFail["GET /api/diagnostics/events?severity=error\nSee Troubleshooting"]:::gov
    PoolFix["Drain and restart affected pool\nSee Pool operations below"]:::bad
    Triage["Triage via Troubleshooting page"]:::gov

    Start --> SvcCheck
    SvcCheck -->|Running| HealthAPI
    SvcCheck -->|Stopped| FixSvc

    HealthAPI -->|ok| SelfTest
    HealthAPI -->|degraded| Logs

    SelfTest -->|all pass| Pools
    SelfTest -->|failures| DiagFail

    Pools -->|clean| Activity
    Pools -->|quarantined| PoolFix

    Activity -->|clean| Done
    Activity -->|issues| Triage
```

---

## 1. Health check

Run after every host reboot, config change, or when something feels wrong.

```powershell
$base = "http://127.0.0.1:7300"

# Basic health
Invoke-RestMethod "$base/api/health"
# expect: { status: "ok", version: "0.11.0-alpha.1" }

# Summary: pools + gateway state
Invoke-RestMethod "$base/api/health/summary" | ConvertTo-Json -Depth 3
# expect: darkOrQuarantined: 0, gateway.state: "running", gateway.health: "healthy"

# Boot self-test: 40 rows, all pass
Invoke-RestMethod "$base/api/diagnostics/self-test" | Select-Object passed, failed
# expect: passed=40, failed=0
```

From the browser: open `http://127.0.0.1:7300/` and check the five Overview cards — MCP Gateway, Worker Pools, Connected Clients, Governance Posture, Host Telemetry. A red card points at the problem.

---

## 2. Which surface for which task

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart LR
    classDef core fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef gov fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;

    Op["Operator task"]:::core

    Op --> Shell["WinUI Shell\nMasterControlShell.exe\nPriority surface for RDP sessions"]:::core
    Op --> Browser["Browser Dashboard\nhttp://127.0.0.1:7300/\nFull feature set, LAN-accessible"]:::pool
    Op --> PS["PowerShell\nScripted ops, log tailing\nBulk changes, service restart"]:::gov

    Shell --> RDP["Requires RDP into host\nFirewall config\nSettings changes\nQuick status"]:::core
    Browser --> LAN["Accessible from any LAN machine\nPool management\nClient roster\nGovernance approvals\nDiagnostics export"]:::pool
    PS --> Elev["Requires elevated PowerShell on host\nService stop/start\nLog inspection\nConfig mutations"]:::gov
```

WinUI shell takes priority for any feature available in both surfaces — the shell renders faster and does not require a browser on the RDP session.

---

## 3. Check connected clients

Clients appear in the presence roster only after they POST to `/api/telemetry/heartbeat`.

```powershell
# Client roster
Invoke-RestMethod 'http://127.0.0.1:7300/api/clients' | ConvertTo-Json -Depth 3

# Recent heartbeats via telemetry ring
Invoke-RestMethod 'http://127.0.0.1:7300/api/telemetry/events?max=20' |
    ConvertTo-Json -Depth 3
```

From the browser: Dashboard → **Clients** destination. Columns: clientId, clientType, IP, CPU%, memory%, GPU%, last seen. Cells showing `unavailable` mean the client did not report that metric — honest by design, never collapsed to `0%`.

---

## 4. View live activity stream

The activity ring holds the last **512 events** with monotonically increasing IDs. Resume with `Last-Event-ID` or `?since=` after a disconnect.

```powershell
# Snapshot — last 50 events
Invoke-RestMethod 'http://127.0.0.1:7300/api/telemetry/events?max=50' |
    ConvertTo-Json -Depth 3

# Warn+ events via diagnostics surface
Invoke-RestMethod 'http://127.0.0.1:7300/api/diagnostics/events?severity=warn&max=30' |
    ConvertTo-Json -Depth 3

# Live SSE tail (requires curl; PowerShell cannot natively stream SSE)
curl -N http://127.0.0.1:7300/api/events

# Tail the persisted warn+ log file directly
Get-Content "$env:PUBLIC\Documents\Master Control Orchestration Server\logs\runtime\events.jsonl" `
    -Tail 50 -Wait
```

---

## 5. Check pool status

MCOS runs **32 pools** (25 MCP + 7 sub-agents) with **126 tools**. Sub-agents: architect, forge, nexus, recon, scribe, sentinel, watchtower.

```powershell
# All pools — overview
Invoke-RestMethod 'http://127.0.0.1:7300/api/pools' |
    Select-Object -ExpandProperty pools |
    Select-Object poolId, kind, instanceCount, state |
    Format-Table -AutoSize

# Health summary (quick dark/quarantined count)
Invoke-RestMethod 'http://127.0.0.1:7300/api/health/summary' |
    Select-Object -ExpandProperty pools
# expect: { total: 32, darkOrQuarantined: 0 }

# Sub-agent groups
Invoke-RestMethod 'http://127.0.0.1:7300/api/runtime/subagent-groups' | ConvertTo-Json -Depth 3
```

---

## 6. Recent errors — daily review command

A one-liner to pull the last 24 h worth of error events from the diagnostics surface:

```powershell
Invoke-RestMethod 'http://127.0.0.1:7300/api/diagnostics/events?severity=error&max=50' |
    ConvertTo-Json -Depth 4
```

If the count is non-zero, look at each event's `component` and `event` slug to identify the source. Cross-reference with the pool status or the supervisor log.

---

## 7. Drain a pool for maintenance

Draining stops new leases from routing to the pool. Existing leases complete on their bound instance. Once all leases drain, instances transition to `Stopped`.

```powershell
# Drain
Invoke-RestMethod -Method POST 'http://127.0.0.1:7300/api/pools/nexus/drain'

# Monitor until drained
do {
    $pool = Invoke-RestMethod 'http://127.0.0.1:7300/api/pools/nexus'
    Write-Host "State: $($pool.state), Instances: $($pool.instanceCount)"
    Start-Sleep -Seconds 3
} while ($pool.state -ne 'Stopped')
```

From the browser: Dashboard → **Pools** → click **Drain** on the pool card.

> Hot-migration of stateful sessions is not supported. Sticky-session leases complete on their original worker instance before it stops.

---

## 8. Scale a pool

```powershell
# Scale to minInstances immediately
Invoke-RestMethod -Method POST 'http://127.0.0.1:7300/api/pools/nexus/scale'
```

The supervisor spawns instances under Win32 Job Objects. Each instance transitions `Configured → Starting → Ready` (or `Failed`). The pool card reflects state in real time.

---

## 9. Restart the service safely

```powershell
# Graceful restart
Stop-Service MasterControlProgram
Start-Service MasterControlProgram

# Verify it came up
Invoke-RestMethod 'http://127.0.0.1:7300/api/health'
# expect: { status: "ok" }

# Self-test after restart
Invoke-RestMethod 'http://127.0.0.1:7300/api/diagnostics/self-test' |
    Select-Object passed, failed
# expect: passed=40, failed=0
```

The service name is `MasterControlProgram` — this name is preserved across all upgrades.

---

## 10. Restart the WinUI shell

```powershell
# Stop the shell (not a Windows service)
Get-Process MasterControlShell -ErrorAction SilentlyContinue | Stop-Process -Force

# Relaunch
Start-Process 'C:\Program Files\Master Control Orchestration Server\MasterControlShell.exe'
```

Or use `scripts\Deploy-LocalLive.ps1 -RelaunchShell` which handles stop and restart in the correct order and waits for the service API to respond.

---

## 11. Apply a configuration change

```powershell
# POST /api/config is a full-document replace.
# Always GET first, mutate, then POST the complete document back.
# Omitting any top-level key wipes it.

$config = Invoke-RestMethod 'http://127.0.0.1:7300/api/config'

# Example: change instance display name
$config.activeProfile.instanceName = "MCOS-Prod-01"

Invoke-RestMethod -Method POST `
    -Uri 'http://127.0.0.1:7300/api/config' `
    -ContentType 'application/json' `
    -Body ($config | ConvertTo-Json -Depth 10)
```

Some changes hot-apply without a restart (instance name, beacon settings). Others (port changes) require a restart. See [Configuration](Configuration) for the full field reference.

---

## 12. Export a diagnostic report

```powershell
# Markdown report — each severity section capped at 50 events
Invoke-RestMethod 'http://127.0.0.1:7300/api/diagnostics/export?format=markdown' |
    Out-File "diagnostics-$(Get-Date -Format yyyyMMdd-HHmm).md"

# JSON export for scripted analysis
Invoke-RestMethod 'http://127.0.0.1:7300/api/diagnostics/export?format=json' |
    ConvertTo-Json -Depth 6 |
    Out-File "diagnostics-$(Get-Date -Format yyyyMMdd-HHmm).json"
```

> **Alpha caveat:** The diagnostics store is in-memory in `v0.11.0-alpha.1`. A service restart clears the history. `SqliteDiagnosticsStore` persistence lands in PHASE-14 Slice E (v0.11.x).

---

## Related pages

[Quick-Start](Quick-Start) · [Configuration](Configuration) · [Worker-Pools](Worker-Pools) · [Telemetry-and-Activity](Telemetry-and-Activity) · [Troubleshooting](Troubleshooting) · [Maintenance](Maintenance) · [API-Reference](API-Reference) · [Dashboard](Dashboard)
