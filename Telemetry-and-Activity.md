# Telemetry and Activity

> **Type:** Reference · **Audience:** Operators, diagnostics engineers · **Version:** `v0.11.0-alpha.1` · **Updated:** 2026-05-15

MCOS captures runtime events through a layered telemetry system. Events originate in internal components, flow through the `TelemetryAggregator`, branch to an in-memory activity ring for live streaming, to disk files for persistence, and to the PHASE-14 diagnostics HTTP surface introduced in `v0.11.0`. This page covers what is captured, where it lands, how to read it, and the honesty contracts that govern metric rendering.

---

## Telemetry event flow

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart TD
    classDef src fill:#031827,stroke:#5AE8FF,color:#A8DCFF;
    classDef core fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef store fill:#0a0a1a,stroke:#5a00e8,color:#d4c4ff;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef gov fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;

    SUP["Worker Supervisor\npool spawn / crash / restart"]:::src
    LR["Lease Router\nlease acquired / released"]:::src
    GW["MCP Gateway\nrequest routed / 503 saturated"]:::src
    BOOT["Boot self-test\n40 rows at startup"]:::src
    SUB["Sub-agents\nheartbeat / lifecycle"]:::src

    AGG["TelemetryAggregator\nrecordEvent()"]:::core

    SUP --> AGG
    LR --> AGG
    GW --> AGG
    BOOT --> AGG
    SUB --> AGG

    AGG --> RING["Activity Ring\nin-memory 512 events\nmonotonically increasing IDs"]:::store
    AGG --> SevGate{"severity\n>= warn?"}:::core
    SevGate -->|yes| EJSONL["runtime\\events.jsonl\nwarn + error + critical\n50 MB rotation v0.10.21"]:::store
    SevGate -->|no| InfoDrop["info: ring only\nnot persisted to disk"]:::pool
    AGG --> TJSONL["runtime\\telemetry.jsonl\ndashboard sampler stream\n50 MB rotation v0.10.21"]:::store
    AGG --> DIAGAGG["DiagnosticsAggregator\nwalks all per-component jsonl\nPHASE-14 Slice A v0.11.0"]:::gov

    RING --> SSE["/api/events SSE\nLast-Event-ID resume v0.10.16"]:::pool
    RING --> TELAPI["/api/telemetry/events\nalias-aware ?max= v0.10.15"]:::pool
    DIAGAGG --> DIAGHTTP["/api/diagnostics/*\nevents / summary / self-test / export"]:::gov
```

---

## Event shape

Every event in the system is a `TelemetryEvent`:

```json
{
  "capturedAtUtc": "2026-05-15T08:42:13.812Z",
  "component": "supervisor",
  "severity": "warn",
  "event": "pool_worker_restart",
  "message": "Worker process exited unexpectedly, restarting (attempt 2/3)",
  "data": {
    "poolId": "nexus",
    "pid": 14432,
    "exitCode": 1
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `capturedAtUtc` | RFC 3339 | Timestamp recorded by the aggregator |
| `component` | string | `installer`, `runtime`, `supervisor`, `shell` |
| `severity` | string | `info`, `warn`, `error`, `critical` |
| `event` | string | Machine-readable event kind slug |
| `message` | string | Human-readable description |
| `data` | object | Optional structured payload; schema varies by event kind |

---

## Severity and persistence matrix

| Severity | Persisted to events.jsonl | SSE-streamed | Activity ring | Meaning |
|----------|--------------------------|--------------|---------------|---------|
| `info` | No | Yes | Yes | Normal operational tick |
| `warn` | Yes | Yes | Yes | Degraded condition, no failure |
| `error` | Yes | Yes | Yes | Failure within a component; recovery attempted |
| `critical` | Yes | Yes | Yes | Unrecoverable; operator action required |

`info` events exist only in the in-memory ring (512-event FIFO). Once the ring wraps, old `info` events are gone. `warn`/`error`/`critical` survive on disk via `events.jsonl` until log rotation discards the oldest rotation file.

---

## Log rotation state machine (v0.10.21)

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
stateDiagram-v2
    direction LR
    [*] --> Writing: service starts / new file

    Writing --> SizeCheck: append event
    SizeCheck --> Writing: size below 50 MB
    SizeCheck --> Rotating: size >= 50 MB

    Rotating --> RenameToRotating: rename events.jsonl\nto events.rotating
    RenameToRotating --> ReplaceOld: rename events.rotating\nto events.1.jsonl
    ReplaceOld --> CreateFresh: create new events.jsonl
    CreateFresh --> Writing: resume appending

    Rotating --> Writing: rename fails\ncontinue appending\nno event dropped
```

Two-file cap per component: `events.jsonl` (live, up to 50 MB) + `events.1.jsonl` (previous rotation, up to 50 MB). Total maximum per component: ~100 MB. If the rename fails, the function falls through and continues appending — better an oversized log than a dropped event. The rotation mutex (`writeMutex`) prevents concurrent writers from racing the rename.

---

## Persistent file locations

All paths under `%PUBLIC%\Documents\Master Control Orchestration Server\logs\`:

| File | Component | Severity written | Rotation |
|------|-----------|-----------------|----------|
| `installer\events.jsonl` | installer | all | 50 MB |
| `runtime\events.jsonl` | runtime | warn, error, critical | 50 MB |
| `runtime\telemetry.jsonl` | runtime | sampler stream (all) | 50 MB |
| `supervisor\events.jsonl` | supervisor | all pool lifecycle | 50 MB |
| `shell\events.jsonl` | shell | shell lifecycle | 50 MB |

Rotated files use the `.1.jsonl` suffix. For example, when `runtime\events.jsonl` reaches 50 MB it becomes `runtime\events.1.jsonl` and a fresh `runtime\events.jsonl` starts.

---

## In-memory activity ring

The activity ring holds the last **512 events** with monotonically increasing integer IDs. It is SSE-streamed on `GET /api/events`. Ring state is not persisted — a service restart clears it. Consumers that disconnect can resume from the last known ID.

### SSE resume protocol (v0.10.16)

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
sequenceDiagram
    participant C as SSE Consumer
    participant API as /api/events

    C->>API: GET /api/events
    API-->>C: id: 510 data: pool_scaled
    API-->>C: id: 511 data: client_connected
    Note over C: Network interruption
    C->>API: GET /api/events Last-Event-ID: 511
    API-->>C: id: 512 data: resumed event
    Note over C: or use query param alias
    C->>API: GET /api/events?since=511
    API-->>C: id: 512 data: resumed event
```

The `id:` line is emitted on every activity frame. Dashboard snapshot events are not a resumable sequence and carry no `id:`. Clients that send no watermark resume from the current ring head.

---

## PHASE-14 Slice A diagnostics routes (v0.11.0)

Five new routes introduced in `v0.11.0` aggregate events from the per-component `events.jsonl` files on disk. They read from disk on each query via `DiagnosticsAggregator` — no separate database in Slice A.

| Route | Purpose |
|-------|---------|
| `GET /api/diagnostics/events?max=&severity=&source=` | Filtered event query across all components, sorted recent-first |
| `GET /api/diagnostics/summary` | `totalEvents` + `bySeverity` map + `byComponent` map + `latest5` array |
| `GET /api/diagnostics/self-test` | Latest in-memory boot self-test snapshot (passed/failed + 40 rows) |
| `GET /api/diagnostics/export?format=markdown` or `?format=json` | Full export; markdown caps each severity section at 50 events with truncation note |
| `POST /api/diagnostics/clear` | Returns 501; functional clear with retention lands in Slice E |

Slices B–E (MCP plugin tools, WinUI `DiagnosticsSectionControl`, browser tab, `SqliteDiagnosticsStore`) are deferred to v0.11.x.

> **Alpha caveat:** The diagnostic aggregator reads disk on every request. At current event volumes (~50–200 events at runtime) this is fast. At higher volumes or after months of operation, Slice E's persistent store will add an in-memory ring and a retention pass. Until Slice E lands, a service restart clears the diagnostics API history (though the jsonl files on disk survive).

---

## Boot self-test

At startup, the runtime runs **40 self-test rows** and caches the result in memory. As of `v0.11.0-alpha.1` all 40 pass.

Self-test categories: `http_endpoint`, `gateway`, `pool_handshake`, `sub_agent`, `telemetry`, `process`.

```powershell
Invoke-RestMethod 'http://127.0.0.1:7300/api/diagnostics/self-test' |
    Select-Object passed, failed
# passed : 40
# failed : 0
```

---

## The honest-unavailable rule

`-1.0` means the metric was not reported by the client. It is **never** `0.0`, and never silently dropped. This applies to all `ClientHeartbeat` and `WorkerTelemetry` numeric fields.

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart LR
    classDef core fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef gov fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;

    HB["ClientHeartbeat\ncpuPercent field"]:::core
    HB -->|"field absent or value is -1.0"| UA["renders: unavailable"]:::pool
    HB -->|"value is 0.0"| ZERO["renders: 0 percent (idle)"]:::pool
    HB -->|"value is 73.4"| VAL["renders: 73 percent"]:::pool
    HB -->|"raw toFixed without formatMetric"| FORB["FORBIDDEN\nFORBIDDEN-CONTRACT 8.1"]:::gov
```

`HostTelemetrySnapshot` (PDH-direct host metrics) is the documented exception — `0%` there genuinely means idle because PDH measures the host directly. On AI-client and worker telemetry surfaces the runtime cannot distinguish idle from unreported without the sentinel.

The dashboard's `formatMetric()` function in `resources/web/app.js` is the single enforced render path for `ClientHeartbeat` and `WorkerTelemetry` numeric data.

---

## Telemetry HTTP routes

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/telemetry/events` | Recent ring events; alias-aware `?max=` / `?limit=` / `?count=` / `?n=` / `?top=` |
| `POST` | `/api/telemetry/heartbeat` | Upsert client presence; unknown keys returned in `droppedKeys` |
| `GET` | `/api/activity` | Activity ring snapshot |
| `GET` | `/api/activity/health` | Ring health metadata |
| `GET` | `/api/events` | SSE stream with `Last-Event-ID` + `?since=` resume |

---

## Reading telemetry from PowerShell

```powershell
$base    = "http://127.0.0.1:7300"
$logRoot = "$env:PUBLIC\Documents\Master Control Orchestration Server\logs"

# Last 50 events from the in-memory ring
Invoke-RestMethod "$base/api/telemetry/events?max=50" | ConvertTo-Json -Depth 4

# Recent warn+ events from the diagnostics surface
Invoke-RestMethod "$base/api/diagnostics/events?severity=warn&max=20" | ConvertTo-Json -Depth 4

# Tail the persistent warn+ log file directly
Get-Content "$logRoot\runtime\events.jsonl" -Tail 50 -Wait

# Tail supervisor events for pool crash diagnosis
Get-Content "$logRoot\supervisor\events.jsonl" -Tail 100 -Wait

# Export a diagnostic snapshot as markdown
Invoke-RestMethod "$base/api/diagnostics/export?format=markdown" |
    Out-File "mcos-diag-$(Get-Date -Format yyyyMMdd-HHmm).md"
```

---

## Sending a test heartbeat

```powershell
$body = @{
    clientId               = 'test-client-1'
    clientType             = 'generic-mcp'
    version                = 'manual-test'
    ipAddress              = '127.0.0.1'
    sentAtUtc              = (Get-Date).ToUniversalTime().ToString('o')
    cpuPercent             = -1.0   # unavailable -- honest sentinel
    memoryPercent          = -1.0
    gpuPercent             = -1.0
    gpuMemoryMb            = -1.0
    bytesSentPerSecond     = 0
    bytesReceivedPerSecond = 0
    sessionContext         = @{ note = 'manual heartbeat for testing' }
} | ConvertTo-Json -Depth 4

Invoke-RestMethod -Method POST `
    -Uri 'http://127.0.0.1:7300/api/telemetry/heartbeat' `
    -ContentType 'application/json' `
    -Body $body
```

Send `-1.0` for any metric you cannot measure. The dashboard renders it as `unavailable`.

---

## Related pages

[API-Reference](API-Reference) · [Architecture](Architecture) · [Daily-Operations](Daily-Operations) · [Worker-Pools](Worker-Pools) · [Dashboard](Dashboard) · [Troubleshooting](Troubleshooting) · [Versions](Versions)
