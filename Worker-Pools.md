# Worker Pools

> **Type:** Reference · **Audience:** Operators provisioning and managing MCOS backends · **Version:** v0.11.0-alpha.1

A **Managed Endpoint Pool** is the fundamental unit of backend capacity in MCOS. Each pool groups one or more instances of an MCP server or sub-agent process under a common logical URL. The lease router picks an instance per incoming request — sticky for stateful sessions, least-loaded for stateless — and triggers scale-out when every ready instance is at capacity. Process containment is enforced by Win32 Job Objects: when MCOS terminates for any reason, the OS reaps the entire worker tree atomically.

As of v0.11.0-alpha.1 MCOS manages **32 pools**: 25 MCP server pools and 7 sub-agent pools, serving **126 tools** in aggregate.

---

## Pool concept

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart LR
    classDef core fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef store fill:#0a0a1a,stroke:#5a00e8,color:#d4c4ff;
    classDef ext fill:#031827,stroke:#5AE8FF,color:#A8DCFF;

    Client[AI client]:::ext
    GW[MCP Gateway :8080/mcp]:::core
    LR[LeaseRouter]:::core

    subgraph Pool[ManagedEndpointPool - one logical URL]
        direction TB
        I1["Instance 1\npid=AAAA  Ready"]:::pool
        I2["Instance 2\npid=BBBB  Ready"]:::pool
        I3["Instance 3\nSpawning..."]:::pool
    end

    Cfg["mcos.config.json\npools array"]:::store

    Client -->|POST /mcp| GW
    GW --> LR
    LR --> Pool
    Cfg -.->|definition| Pool
```

One logical pool, one gateway registration. Internal instances are invisible to AI clients — they see a single endpoint that delivers any of the pool's aggregated tools.

---

## 7-state instance lifecycle

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
stateDiagram-v2
    direction LR
    [*] --> Provisioning : POST /api/pools\npool definition stored
    Provisioning --> Starting : scale trigger\nor POST /api/pools/id/scale
    Starting --> Ready : stdio handshake\nor HTTP health probe 200
    Starting --> Quarantined : spawn failure
    Ready --> Draining : POST /api/pools/id/drain
    Ready --> Stopping : service shutdown\nor pool remove
    Draining --> Stopping : all leases released\nor drainTimeoutSeconds elapsed
    Draining --> Quarantined : 3+ consecutive crashes during drain
    Stopping --> Terminated : process reaped by Job Object
    Quarantined --> Starting : backoff window elapsed
    Quarantined --> Terminated : operator removes pool
    Terminated --> [*]
```

| State | Telemetry severity | Notes |
| --- | --- | --- |
| `Provisioning` | `info` | Pool definition stored; no instances spawned |
| `Starting` | `info` | `CreateProcessW` called; awaiting handshake or probe |
| `Ready` | `info` | Instance accepting leases; health probe passing |
| `Draining` | `warn` | No new leases; existing sticky leases complete |
| `Quarantined` | `error` | 3+ consecutive crashes; backoff timer active |
| `Stopping` | `warn` | Graceful shutdown in progress |
| `Terminated` | `info` | Process reaped; Job Object closed |

> **Note (v0.10.21+):** Severity `warn`-or-higher telemetry events persist to `runtime/events.jsonl`. Quarantine events always produce a persisted record. `info` stays in-memory-only to keep disk-write rate low.

---

## Process supervision — Job Object containment

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
sequenceDiagram
    autonumber
    participant Op as Operator
    participant Sup as WorkerSupervisor
    participant Win32 as Windows kernel
    participant Job as Job Object
    participant Worker as Worker process

    Op->>Sup: POST /api/pools/id/scale
    Sup->>Win32: CreateJobObjectW
    Win32-->>Sup: hJobObject
    Sup->>Job: SetInformationJobObject(JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE)
    Sup->>Win32: CreateProcessW(executable, CREATE_SUSPENDED, lpEnvironment)
    Win32-->>Sup: PROCESS_INFORMATION
    Sup->>Job: AssignProcessToJobObject(hJobObject, hProcess)
    Sup->>Win32: ResumeThread(hThread)

    note over Sup,Worker: state transitions to Starting

    alt stdio transport
        Sup->>Worker: read stdout for MCP handshake
        Worker-->>Sup: protocol ready signal
    else streamable_http transport
        loop every healthProbe.intervalMs
            Sup->>Worker: GET healthProbe.path
            Worker-->>Sup: 200 OK
        end
    end

    note over Sup: state transitions to Ready
    note over Sup,Job: MCOS shutdown closes hJobObject.\nOS kills entire worker process tree atomically.
```

Source: `WorkerSupervisor::startInstanceLocked` in `src/MasterControlApp/MasterControlRuntime.cpp`. FORBIDDEN-CONTRACT §2.1a: `CreateProcessW` is called only from this site and `NativeHttpSysGatewayAdapter`. The `lpEnvironment` block is built from `GetEnvironmentStringsW()` merged with `pool.template_.environment` overrides (v0.10.21 fix — pre-v0.10.21 silently passed `nullptr`).

---

## Lease routing — 4-step decision

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart TD
    classDef core fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef bad fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;

    Start([acquireLease\npoolId, sessionId, stateful]):::core
    S1{Step 1\nSticky lookup\nsessionId in map?}:::core
    Return1[Return existing lease\nNever re-bind mid-session]:::pool
    S2{Step 2\nLeast-loaded ready instance\nactiveLeases below max?}:::core
    BindLeast[Bind new lease to that instance]:::pool
    S3{Step 3\nscaleUpOnce poolId\nbelow maxInstances?}:::core
    Spawn[Supervisor spawns instance\nstate to Starting]:::core
    Wait[Probe loop to Ready]:::core
    BindNew[Bind new lease to fresh instance]:::pool
    S4[Step 4\nFail honestly\nLeaseState=Failed\nHTTP 503 + Retry-After]:::bad

    Start --> S1
    S1 -->|hit, lease active| Return1
    S1 -->|miss| S2
    S2 -->|found| BindLeast
    S2 -->|all at capacity| S3
    S3 -->|yes, spawn| Spawn
    Spawn --> Wait
    Wait --> BindNew
    S3 -->|no, at maxInstances| S4

    Return1 --> Done([Active EndpointLease])
    BindLeast --> Done
    BindNew --> Done
```

| Step | Rule |
| --- | --- |
| **Step 1 — sticky** | If `sessionId` maps to an active lease on a `Ready` instance, return that lease. Hot-migration mid-session is forbidden by FORBIDDEN-CONTRACT §2.4. |
| **Step 2 — least-loaded** | Among `Ready` instances, pick the one with fewest active leases below `maxActiveLeasesPerInstance`. Draining instances are skipped. |
| **Step 3 — scale-out** | If all `Ready` instances are at capacity and the pool is below `maxInstances`, call `scaleUpOnce(poolId)`. Bind the new lease to the freshly spawned instance. |
| **Step 4 — fail honestly** | At `maxInstances` with all instances saturated, return `LeaseState::Failed`. Never invent capacity that does not exist (ADR-002 §9). |

---

## Quarantine and backoff

An instance enters `Quarantined` after **3 or more consecutive crashes** within a supervision window. The supervisor records the sequence in telemetry (severity=error, persisted per v0.10.21) and enters a backoff window before allowing a respawn attempt.

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
sequenceDiagram
    autonumber
    participant Sup as WorkerSupervisor
    participant Tel as TelemetryAggregator
    participant Inst as Instance

    Inst->>Sup: process exits (crash 1)
    Sup->>Tel: event: pool-instance-failed, severity=warn
    Sup->>Inst: respawn attempt

    Inst->>Sup: process exits (crash 2)
    Sup->>Tel: event: pool-instance-failed, severity=error
    Sup->>Inst: respawn attempt

    Inst->>Sup: process exits (crash 3)
    Sup->>Tel: event: pool-instance-quarantined, severity=error
    note over Sup: state=Quarantined\nbackoff timer starts

    note over Sup: backoff window elapses
    Sup->>Inst: respawn attempt
    note over Sup: state=Starting
```

Quarantine surfaces in:

- `GET /api/pools/{poolId}` — `instances[].state = "Quarantined"`
- Telemetry stream — `event.kind = "pool-instance-quarantined"` with crash count
- WinUI Shell — pool card shows amber quarantine badge

To manually clear quarantine and force an immediate respawn:

```powershell
Invoke-RestMethod -Method POST http://localhost:7300/api/pools/<poolId>/scale
```

---

## Pool definition reference

### Top-level fields

| Field | Type | Notes |
| --- | --- | --- |
| `poolId` | string | Stable identifier used in all routes and telemetry |
| `kind` | `mcp-server` or `sub-agent` | Determines lease semantics and dashboard grouping |
| `logicalMcpUrl` | string | Stable URL registered with the gateway for this pool |
| `template` | object | Spawn template — see below |
| `scalePolicy` | object | Instance count bounds and saturation thresholds |
| `drainPolicy` | object | Graceful drain behavior |
| `healthProbe` | object | Probe spec (HTTP or stdio) |

### `template` fields

| Field | Notes |
| --- | --- |
| `executable` | Absolute Windows path to the worker binary (`npx.cmd`, `cmd.exe`, or direct executable) |
| `args` | Array of command-line arguments passed at spawn |
| `workingDirectory` | Working directory for the spawned process |
| `environment` | Object of env vars merged onto inherited environment block (v0.10.21+) |
| `transport` | `stdio` or `streamable_http` |

> **Note (v0.10.21):** The `template.environment` block is now correctly propagated to the spawned process via a merged environment block. Earlier releases silently dropped custom environment variables — verify any pool that relies on env vars by inspecting `/api/pools/{id}` after a scale trigger.

### `scalePolicy` fields

| Field | Default | Notes |
| --- | --- | --- |
| `minInstances` | `0` | `0` = manual scale only; `1` = keep one warm |
| `maxInstances` | `4` | Hard upper bound; lease router returns 503 at this limit |
| `maxActiveLeasesPerInstance` | `8` | Saturation threshold per instance |
| `scaleOutQueueWaitMs` | `1500` | Wait before triggering scale-out |
| `scaleInIdleSeconds` | `120` | Idle time before an excess instance is reclaimed |

### `drainPolicy` fields

| Field | Default | Notes |
| --- | --- | --- |
| `drainStickySessions` | `true` | Allow existing sticky leases to complete on a Draining instance |
| `drainTimeoutSeconds` | `30` | Hard ceiling on graceful drain; force-terminated after timeout |
| `routeNewSessionsToReplacement` | `true` | New stateful sessions skip Draining instances |

### `healthProbe` fields

| Field | Default | Notes |
| --- | --- | --- |
| `path` | `/health` | HTTP path for `streamable_http` transport; ignored for stdio |
| `transport` | — | `streamable_http` or empty (stdio reads stdout handshake) |
| `intervalMs` | `5000` | Probe interval |
| `timeoutMs` | `1500` | Per-probe timeout |
| `unhealthyThreshold` | `3` | Consecutive failures before instance marked Failed |

---

## Pool catalog — v0.11.0-alpha.1

### 25 MCP server pools

| Pool ID | Transport | Notes |
| --- | --- | --- |
| `mcp-filesystem` | stdio | `@modelcontextprotocol/server-filesystem` via npx |
| `mcp-memory` | stdio | `@modelcontextprotocol/server-memory` via npx |
| `mcp-sequential-thinking` | stdio | `@modelcontextprotocol/server-sequential-thinking` via npx |
| `mcp-everything` | stdio | `@modelcontextprotocol/server-everything` via npx |
| `mcp-sqlite` | stdio | Direct path: `C:\WINDOWS\system32\config\systemprofile\AppData\Roaming\npm\mcp-server-sqlite-npx.cmd` |
| `mcp-git` | stdio | Git operations |
| `mcp-github` | stdio | GitHub API integration |
| `mcp-fetch` | stdio | HTTP fetch tool |
| `mcp-puppeteer` | stdio | Browser automation |
| `mcp-brave-search` | stdio | Brave Search API |
| `mcp-google-maps` | stdio | Maps integration |
| `mcp-aws-kb-retrieval` | stdio | AWS Knowledge Base retrieval |
| `mcp-gitlab` | stdio | GitLab integration |
| `mcp-sentry` | stdio | Sentry error tracking |
| `mcp-slack` | stdio | Slack integration |
| `mcp-postgres` | stdio | PostgreSQL client |
| `mcp-redis` | stdio | Redis client |
| `mcp-mongodb` | stdio | MongoDB client |
| `mcp-docker` | stdio | Docker management |
| `mcp-kubernetes` | stdio | Kubernetes management |
| `mcp-linear` | stdio | Linear issue tracker |
| `mcp-notion` | stdio | Notion integration |
| `mcp-jira` | stdio | Jira integration |
| `mcp-time` | stdio | Time and timezone tools |
| `mcp-weather` | stdio | Weather data |

> **Note (v0.10.19):** The `mcp-sqlite` pool uses a direct absolute path to the SYSTEM-account npm-globally-installed binary rather than resolving through `npx.cmd`. This is required because the SYSTEM-account binary is not on the standard `%PATH%` during service-level spawn. If SQLite tools are missing from the tool catalog, verify this path exists on the host.

### 7 sub-agent pools

| Pool ID | Role |
| --- | --- |
| `architect` | Architecture and design reasoning |
| `forge` | Code generation and build automation |
| `nexus` | Cross-agent coordination and routing |
| `recon` | Research, search, and information gathering |
| `scribe` | Documentation and text generation |
| `sentinel` | Security audit and policy enforcement |
| `watchtower` | Monitoring, alerting, and anomaly detection |

---

## HTTP route catalog

All routes are on the admin listener (`:7300`).

| Method | Route | Purpose |
| --- | --- | --- |
| `GET` | `/api/pools` | List all pools with current instance states |
| `GET` | `/api/pools/{poolId}` | Single pool detail with instances |
| `POST` | `/api/pools` | Upsert pool definition (stores only; does not spawn) |
| `POST` | `/api/pools/{poolId}/scale` | Ensure `minInstances` are running |
| `POST` | `/api/pools/{poolId}/drain` | Initiate graceful drain |
| `POST` | `/api/pools/{poolId}/remove` | Remove pool definition and reap instances |
| `POST` | `/api/pools/{poolId}/leases` | Acquire a lease manually (testing) |
| `POST` | `/api/leases/{leaseId}/release` | Release a lease |
| `GET` | `/api/pools/{poolId}/leases` | Active leases on this pool |
| `GET` | `/api/pools/{poolId}/saturation` | Saturation snapshot |

---

## Operator workflows

### Add a pool

`POST /api/pools` stores the definition; a follow-up scale call spawns instances.

```powershell
$body = @{
  poolId        = 'mcp-filesystem'
  kind          = 'mcp-server'
  logicalMcpUrl = 'http://0.0.0.0:8080/mcp/filesystem'
  template      = @{
    executable       = 'C:\Program Files\nodejs\npx.cmd'
    args             = @('-y', '@modelcontextprotocol/server-filesystem', "$env:USERPROFILE\Documents")
    workingDirectory = $env:USERPROFILE
    environment      = @{}
    transport        = 'stdio'
  }
  scalePolicy   = @{
    minInstances               = 1
    maxInstances               = 3
    maxActiveLeasesPerInstance = 8
    scaleOutQueueWaitMs        = 1500
    scaleInIdleSeconds         = 120
  }
} | ConvertTo-Json -Depth 6

Invoke-RestMethod -Method POST -Uri http://localhost:7300/api/pools `
  -ContentType 'application/json' -Body $body

# Trigger spawn
Invoke-RestMethod -Method POST http://localhost:7300/api/pools/mcp-filesystem/scale
```

Wait for `Ready` state:

```powershell
Invoke-RestMethod http://localhost:7300/api/pools/mcp-filesystem |
  Select-Object -ExpandProperty instances |
  Format-Table instanceId, state, processId -AutoSize
```

### Drain and remove

```powershell
# Drain — lets active leases finish, blocks new ones
Invoke-RestMethod -Method POST http://localhost:7300/api/pools/mcp-filesystem/drain

# Wait for Draining -> Terminated, then remove definition
Start-Sleep -Seconds 35
Invoke-RestMethod -Method POST http://localhost:7300/api/pools/mcp-filesystem/remove
```

### Scale a pool

```powershell
# Scale up — triggers scaleUpOnce for each instance below minInstances
Invoke-RestMethod -Method POST http://localhost:7300/api/pools/mcp-filesystem/scale
```

### Check saturation

```powershell
Invoke-RestMethod http://localhost:7300/api/pools/mcp-filesystem/saturation | ConvertTo-Json
```

| Flag | Meaning | Action |
| --- | --- | --- |
| `atSaturation: true` | All Ready instances at `maxActiveLeasesPerInstance` | Monitor; next request triggers scale-out |
| `scaleOutTriggered: true` | At least one scale-up occurred in the saturation window | No action required; observable signal |
| `atMaxInstances: true` | Pool cannot grow further; new leases return 503 | Raise `maxInstances` or accept the failure |

---

## Drain sequencing

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
sequenceDiagram
    autonumber
    participant Op as Operator
    participant Sup as WorkerSupervisor
    participant Lease as LeaseRouter
    participant InstD as Draining instance
    participant InstR as Ready instance

    Op->>Sup: POST /api/pools/id/drain
    Sup->>InstD: state = Draining
    Sup-->>Op: 200 drain initiated

    par Existing sticky leases complete on InstD
        InstD->>InstD: process requests for held leases
    and New sessions route to InstR
        Lease->>InstR: acquireLease (skips Draining instances)
    end

    note over InstD: Lease count reaches 0 OR drainTimeoutSeconds elapses
    InstD->>Sup: transition Stopping to Terminated
```

Stateful sessions are never yanked mid-flight. `routeNewSessionsToReplacement=true` (default) means new stateful sessions immediately bind to a non-draining instance.

---

## Telemetry event catalog

Every supervisor lifecycle transition emits a telemetry event accessible from `GET /api/events` (SSE) or `GET /api/diagnostics/events`.

| Event kind | Trigger | Persisted |
| --- | --- | --- |
| `pool-instance-started` | Instance transitions Starting to Ready | no (info) |
| `pool-instance-failed` | Probe threshold exceeded; transitioning to Quarantined | yes (error) |
| `pool-instance-quarantined` | 3+ consecutive crashes detected | yes (error) |
| `pool-instance-respawned` | Quarantine backoff elapsed; new spawn attempt | no (info) |
| `pool-instance-terminated` | Job Object closed; process reaped | no (info) |
| `pool-scale-out` | Lease router triggered `scaleUpOnce` | no (info) |
| `pool-scale-in` | Idle instance reclaimed after `scaleInIdleSeconds` | no (info) |

---

## Related pages

[Gateway](Gateway) · [Configuration](Configuration) · [Telemetry-and-Activity](Telemetry-and-Activity) · [Sub-Agents](Sub-Agents) · [Architecture](Architecture) · [Windows-Firewall-LAN-Mode](Windows-Firewall-LAN-Mode) · [Troubleshooting](Troubleshooting) · [API-Reference](API-Reference)
