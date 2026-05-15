# Architecture

> **Type:** Reference · **Audience:** Anyone changing structure, adding a phase, or debugging why a layer behaves the way it does.

MCOS is a Windows-native C++20 LAN MCP Gateway host. This page is the durable, diagrammatic map of how the layers fit together. For *why* each layer is shaped this way, see [Architecture Decisions](Architecture-Decisions) and the three ADRs.

---

## System view

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart TB
    classDef ext fill:#031827,stroke:#5AE8FF,color:#A8DCFF;
    classDef core fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef gov fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;
    classDef store fill:#0a0a1a,stroke:#5a00e8,color:#d4c4ff;

    subgraph ExtClient[LAN AI clients - off-host]
        direction LR
        CC[Claude Code]:::ext
        CX[Codex]:::ext
        GR[Grok]:::ext
        CG[ChatGPT]:::ext
        GN[Generic MCP]:::ext
    end

    subgraph OperatorSurface[Operator surfaces - on-host + LAN-peer]
        WS[WinUI Shell - native app]:::core
        BD[Browser Dashboard - Tron-themed]:::core
    end

    subgraph MCOS[MasterControlServiceHost.exe]
        direction TB

        subgraph Front[Front door]
            DISC[LAN Discovery<br/>DnsServiceRegister + UDP beacon]:::core
            GW[MCP Gateway<br/>NativeHttpSysGatewayAdapter<br/>0.0.0.0:8080/mcp]:::core
            ADM[Admin HTTP<br/>0.0.0.0:7300/api/*]:::core
        end

        subgraph Plane[Control plane]
            OB[Onboarding<br/>per-client profile generator]:::core
            GOV[Governance<br/>CLU bundle distributor]:::gov
            PRIV[Privilege<br/>per-client capability map]:::gov
            CFG[Configuration<br/>FileBackedConfigurationService]:::store
        end

        subgraph Workers[Worker management]
            SUP[Worker Supervisor<br/>CreateProcessW + Job Objects]:::core
            LR[Lease Router<br/>sticky + least-loaded]:::core
            POOL[(Managed Endpoint Pools<br/>25 MCP + 7 sub-agents)]:::pool
        end

        subgraph Obs[Observability]
            TEL[Telemetry Aggregator]:::core
            DIAG[Diagnostics<br/>jsonl persistence + rotation]:::core
            RING[Activity Ring<br/>in-memory 512]:::store
        end
    end

    ExtClient -->|DNS-SD| DISC
    ExtClient -->|HTTP MCP| GW
    ExtClient -.->|first connect| OB
    ExtClient -.->|on demand| GOV

    OperatorSurface -->|REST + SSE| ADM
    ADM --> CFG
    ADM --> TEL
    ADM --> DIAG

    GW --> LR
    LR --> SUP
    SUP --> POOL
    POOL -.->|stdio JSON-RPC| SUP
    POOL -.->|heartbeats| TEL
    SUP -.->|severity >= warn| DIAG
    TEL --> RING
    DIAG -.->|read on /api/diagnostics/*| ADM
```

**Read this as five concentric rings:**

1. **External LAN AI clients** never touch a backend worker directly. They connect to *one* advertised gateway URL.
2. **Front door** — discovery (so clients can find MCOS), gateway (so they have one endpoint), admin HTTP (so the operator can drive everything).
3. **Control plane** — onboarding profiles, governance bundles, privileges, and the on-disk configuration.
4. **Workers** — the supervisor + router + the pool catalog. Pools are stable logical endpoints; the actual processes spawn and die behind the lease router.
5. **Observability** — telemetry aggregator (live numbers), diagnostics (jsonl persistence with size-based rotation), activity ring (in-memory recent events).

---

## Process topology

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8'}}}%%
flowchart LR
    classDef host fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef svc fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef worker fill:#031827,stroke:#5AE8FF,color:#A8DCFF;
    classDef ui fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;

    subgraph SCM[Service Control Manager]
        SVC[MasterControlProgram service]:::svc
    end

    subgraph Process[MasterControlServiceHost.exe]
        RT[MasterControlRuntime<br/>HTTP.sys listener<br/>+ pool supervisor]:::host
    end

    subgraph JobObject[Win32 Job Object - worker tree]
        W1[mcp-server-sqlite-npx.cmd]:::worker
        W2[mcp-server-filesystem]:::worker
        W3[mcp-server-memory]:::worker
        W4[architect sub-agent]:::worker
        W5[...32 pools total]:::worker
    end

    subgraph UI[WinUI Shell - MasterControlShell.exe]
        SH[App + section controls<br/>+ Tron telemetry deck]:::ui
    end

    subgraph Browser[Any LAN browser]
        WEB[Browser dashboard<br/>resources/web/]:::ui
    end

    SCM --> SVC
    SVC --> Process
    Process --> JobObject
    SH -.->|REST + SSE| RT
    WEB -.->|REST + SSE| RT
```

**Key isolation property:** all worker processes are spawned with `CreateProcessW` and assigned to a single Win32 Job Object with `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`. When the service stops, every worker dies atomically — no leaked stdio bridges, no zombie pool members. See [Worker Pools § Process supervision](Worker-Pools).

---

## HTTP surface map

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8'}}}%%
flowchart LR
    classDef ext fill:#031827,stroke:#5AE8FF,color:#A8DCFF;
    classDef admin fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef gw fill:#031a14,stroke:#1cf2c1,color:#a8efe0;

    EXT[LAN AI clients]:::ext
    OP[Operator + dashboard]:::admin
    GW8080[MCP Gateway<br/>0.0.0.0:8080/mcp]:::gw
    ADM7300[Admin HTTP<br/>0.0.0.0:7300]:::admin

    EXT -->|POST tools/list, tools/call| GW8080
    OP -->|GET / POST| ADM7300

    GW8080 --- ADM7300

    subgraph Routes[Admin routes - partial]
        direction TB
        R1["/api/version, /api/health, /api/health/summary"]
        R2["/api/clients, /api/pools, /api/onboarding/<type>"]
        R3["/api/telemetry/events, /api/activity"]
        R4["/api/governance/bundles/<platform>"]
        R5["/api/discovery"]
        R6["/api/diagnostics/events?max=&severity=&source=<br/>/api/diagnostics/summary<br/>/api/diagnostics/self-test<br/>/api/diagnostics/export?format=markdown|json<br/>/api/diagnostics/clear -> 501"]
        R7["/api/events (SSE, Last-Event-ID resume)"]
    end

    ADM7300 --> Routes
```

The diagnostics route group (R6) is new in `v0.11.0` (PHASE-14 Slice A). Full route table in [API Reference](API-Reference).

---

## Pool lifecycle (state machine)

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8'}}}%%
stateDiagram-v2
    direction LR
    [*] --> Provisioning: pool seeded
    Provisioning --> Starting: CreateProcessW success
    Starting --> Ready: stdio_handshake healthProbe pass
    Ready --> Draining: operator drain
    Ready --> Quarantined: 3+ consecutive crashes
    Ready --> Stopping: service shutdown / pool remove
    Draining --> Stopping: no active lease
    Quarantined --> Provisioning: backoff window expired
    Quarantined --> Stopping: pool removed
    Stopping --> [*]
```

Every transition emits a `TelemetryEvent` with severity matching the destination state (`info` for normal progress, `warn` for draining, `error` for quarantine, `critical` for repeated quarantine cycles). Severity-`warn`-or-higher events persist to `events.jsonl` (v0.10.21+); `info` stays in-memory-only to keep the disk-write rate low.

---

## Lease routing decision

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8'}}}%%
flowchart TD
    classDef decision fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef terminal fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef bad fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;

    Req[Incoming MCP request]:::decision
    HasSession{Session-affinity hint?}:::decision
    Existing[Route to existing instance]:::terminal
    Ready{Ready instances available?}:::decision
    LeastLoaded[Award lease to least-loaded ready instance]:::terminal
    UnderSat{Pool >= scalePolicy.maxInstances?}:::decision
    Spawn[Spawn new same-type instance<br/>under saturation]:::terminal
    Saturated[Return 503 with retry-after]:::bad

    Req --> HasSession
    HasSession -->|yes, instance still Ready| Existing
    HasSession -->|no, or stale| Ready
    Ready -->|yes| LeastLoaded
    Ready -->|no| UnderSat
    UnderSat -->|no| Spawn
    UnderSat -->|yes| Saturated
```

Sticky sessions preserve stateful MCP servers (e.g. a long-running sqlite handle) on their original instance; new stateless sessions fan out across the least-loaded ready instances. See [Worker Pools § Lease routing](Worker-Pools).

---

## Telemetry + diagnostics flow

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8'}}}%%
flowchart LR
    classDef src fill:#031827,stroke:#5AE8FF,color:#A8DCFF;
    classDef agg fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef store fill:#0a0a1a,stroke:#5a00e8,color:#d4c4ff;
    classDef out fill:#031a14,stroke:#1cf2c1,color:#a8efe0;

    SUP[Worker Supervisor]:::src
    LR[Lease Router]:::src
    GW[MCP Gateway]:::src
    BOOT[Boot self-test]:::src
    SUB[Sub-agents]:::src

    TEL[TelemetryAggregator<br/>recordEvent + sampler]:::agg
    RING[Activity Ring<br/>in-memory 512 events]:::store
    JSONL[(events.jsonl<br/>per-component<br/>50MB rotation)]:::store
    TJSONL[(telemetry.jsonl<br/>per-component<br/>50MB rotation)]:::store

    AGG[DiagnosticsAggregator<br/>walks all components]:::agg

    HTTP["/api/diagnostics/events<br/>summary / self-test / export"]:::out
    SHELL[WinUI Shell + browser dashboard]:::out

    SUP --> TEL
    LR --> TEL
    GW --> TEL
    BOOT --> TEL
    SUB --> TEL

    TEL --> RING
    TEL -->|severity >= warn| JSONL
    TEL -->|sampler tick| TJSONL

    RING --> HTTP
    AGG --> HTTP
    JSONL --> AGG

    HTTP --> SHELL
```

Two persistence files per component, both capped at ~50 MB live + ~50 MB rotated (`.1.jsonl`). `events.jsonl` carries severity-`warn`-or-higher diagnostic events; `telemetry.jsonl` carries the dashboard-snapshot sampler stream. Rotation pattern: live → `<name>.rotating` → replaces `.1`. Failure mode: rotation aborts cleanly without losing the prior `.1`. See [Telemetry & Activity](Telemetry-and-Activity) for the persistence schema.

---

## Module boundaries (Forsetti)

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8'}}}%%
flowchart TB
    classDef core fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef gov fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;
    classDef plat fill:#031a14,stroke:#1cf2c1,color:#a8efe0;

    subgraph Forsetti[vendor/forsetti - vendored framework]
        FC[ForsettiCore]:::plat
        FP[ForsettiPlatform]:::plat
    end

    subgraph MCOSCore[MCOS Core-facing modules]
        APP[MasterControlApp]:::core
        MOD[MasterControlModules]:::core
        SH[MasterControlShell]:::core
        SHHOST[MasterControlServiceHost]:::core
        BS[MasterControlBootstrapper]:::core
        BTW[MasterControlBaselineToolsWorker]:::core
    end

    Forsetti --> MCOSCore

    GOV1[CLU governance bundles]:::gov
    GOV2[Forsetti manifest checksums]:::gov

    MCOSCore --> GOV1
    MCOSCore --> GOV2
```

**Forsetti compliance is mandatory every phase.** Vendored framework code under `vendor/forsetti/` is never modified by MCOS work. Module manifest boundaries are preserved. `scripts\check-mastercontrol-forsetti.ps1` runs as a release-gate check. See [Governance](Governance) for CLU + Forsetti distribution semantics, and the `.claude/rules/20-forsetti-clu-governance.md` rule file in the main repo for enforcement.

---

## Persistent file layout

```text
%PUBLIC%\Documents\Master Control Orchestration Server\
├── LOG-LOCATION.txt                    [pointer to per-component dirs]
└── logs\
    ├── installer\
    │   ├── LOG-LOCATION.txt
    │   ├── events.jsonl                [<= 50 MB; install-time events]
    │   └── events.jsonl.1              [previous rotation]
    ├── runtime\
    │   ├── LOG-LOCATION.txt
    │   ├── events.jsonl                [<= 50 MB; sev >= warn + boot self-test]
    │   ├── events.jsonl.1
    │   ├── telemetry.jsonl             [<= 50 MB; dashboard sampler]
    │   └── telemetry.jsonl.1
    ├── supervisor\
    │   ├── LOG-LOCATION.txt
    │   ├── events.jsonl                [per-pool worker spawn / crash / reject]
    │   └── events.jsonl.1
    └── shell\
        ├── LOG-LOCATION.txt
        └── events.jsonl                [WinUI Shell lifecycle + interactions]

C:\Program Files\Master Control Orchestration Server\
├── MasterControlServiceHost.exe        [the Windows service]
├── MasterControlShell.exe              [WinUI 3 operator UI]
├── MasterControlBootstrapper.exe       [preflight / repair CLI]
├── MasterControlOrchestrationServerSetup.exe
├── mcos-baseline-tools-worker.exe      [in-process baseline-tools MCP worker]
├── share\MasterControlOrchestrationServer\
│   ├── web\                            [browser dashboard assets]
│   ├── ForsettiManifests\
│   └── profiles\                       [onboarding profile templates]
└── share\claude-plugins\mcos-control\  [Claude Code plugin: commands + skills + MCP bridge]
```

See [Maintenance](Maintenance) for backup / restore semantics, and [Troubleshooting § Where are the logs](Troubleshooting) for log triage.

---

## Where each thing lives in the source

| Concept | Source files |
|---|---|
| HTTP route handlers | `src/MasterControlApp/MasterControlRuntime.cpp::handleHttpRequest` |
| Gateway substrate | `src/MasterControlApp/McpGatewayAdapters.cpp` |
| Supervisor + Job Objects | `MasterControlRuntime.cpp::startInstanceLocked` |
| Telemetry aggregator | `MasterControlRuntime.cpp::TelemetryAggregator::recordEvent` |
| Persistent diagnostics | `include/MasterControl/MasterControlDiagnostics.h` |
| Diagnostics aggregator (v0.11.0) | `include/MasterControl/DiagnosticsAggregator.h` |
| Query-param alias parser (v0.10.15) | `include/MasterControl/QueryParamParse.h` |
| POST body strictness (v0.10.17) | `include/MasterControl/JsonStrictness.h` |
| WinUI Shell | `src/MasterControlShell/` |
| Browser dashboard | `resources/web/{index.html,app.js,styles.css}` |
| Onboarding profile templates | `handoff/realignment/templates/onboarding-profile.*.template.json` |
| Build / package pipeline | `scripts/Package-MasterControlOrchestrationServer.ps1` + `installer/Build-Msi.ps1` |
| WiX sources | `installer/MasterControlOrchestrationServer.wxs` + `installer/Fragments/*.wxs` |

---

## Related pages

[Architecture Decisions](Architecture-Decisions) · [ADR-001](ADR-001-lan-client-control-plane) · [ADR-002](ADR-002-gateway-first-mcp-realignment) · [ADR-003](ADR-003-mcp-gateway-substrate-decision) · [Gateway](Gateway) · [Worker Pools](Worker-Pools) · [LAN Discovery](LAN-Discovery) · [Telemetry & Activity](Telemetry-and-Activity) · [API Reference](API-Reference) · [Versions](Versions)
