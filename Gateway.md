# Gateway

> **Type:** Reference · **Audience:** Operators, integrators, and contributors working on the MCP request surface · **Version:** v0.11.0-alpha.2

> **New in v0.11.0-alpha.2 — optional TLS dual-bind.** When `cfg.mcpGateway.tlsEnabled=true` the native HTTP.sys adapter registers a second URL prefix `https://+:tlsListenPort/` (default port 8443) on the same URL group + request queue as the existing `http://+:listenPort/`. The same handler serves both. Cert binding is operator-managed via `scripts\Configure-LocalServerCert.ps1`. Strict clients (ChatGPT connector-edge, Claude.ai web, security-conscious browser extensions) that refuse plain HTTP can now connect. See [TLS & HTTPS](TLS-and-HTTPS) for the full enable flow.

The MCP Gateway is the **single endpoint** every LAN AI client connects to. MCOS wraps the gateway behind a replaceable C++ interface (`IMcpGateway`) so the substrate can change without breaking any client contract. As of `v0.11.0-alpha.1` the only shipping substrate is `NativeHttpSysGatewayAdapter`, which binds directly to the Win32 HTTP.sys kernel driver — no external binary, no supervised child process. The former MCPJungle substrate is retired per [ADR-003](ADR-003-mcp-gateway-substrate-decision) and must not be referenced as a current option.

[ADR-002](ADR-002-gateway-first-mcp-realignment) defines the gateway-first realignment that made `IMcpGateway` the mandatory abstraction boundary. [ADR-003](ADR-003-mcp-gateway-substrate-decision) documents the substrate decision.

---

## Port and binding layout

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart LR
    classDef core fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef ext fill:#031827,stroke:#5AE8FF,color:#A8DCFF;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef gov fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;

    subgraph LAN[LAN AI Clients]
        direction TB
        CC[Claude Code]:::ext
        CX[Codex]:::ext
        GR[Grok]:::ext
        GN[Generic MCP]:::ext
    end

    subgraph MCOS[MCOS host - 0.0.0.0]
        direction TB
        GW8080["NativeHttpSysGatewayAdapter\n:8080/mcp\nMCP traffic"]:::core
        ADM7300["Admin HTTP listener\n:7300/api\nOperator + dashboard"]:::core
        UDP5353["mDNS responder\nUDP :5353"]:::gov
        UDP7301["UDP beacon\nUDP :7301"]:::gov
        LR[LeaseRouter]:::core
        POOLS["32 managed pools\n25 MCP + 7 sub-agents"]:::pool
    end

    LAN -->|POST /mcp| GW8080
    GW8080 --> LR
    LR --> POOLS
    GW8080 -.- ADM7300
```

| Config key | Default | Effect |
| --- | --- | --- |
| `mcpGateway.listenPort` | `8080` | Port HTTP.sys binds for MCP traffic |
| `mcpGateway.mcpPath` | `/mcp` | URL path the gateway accepts |
| `mcpGateway.type` | `"native"` | Back-compat deserialization only — always uses native adapter |
| `httpListenerPort` | `7300` | Admin surface and dashboard port |

> **Note:** `mcpGateway.type` is preserved in the JSON schema for backwards-compatible deserialization of older config files. The runtime always constructs `NativeHttpSysGatewayAdapter` regardless of the stored value. Config files that still carry `"type": "mcpjungle"` deserialize without error and are silently ignored.

---

## `IMcpGateway` interface

All gateway behavior is reachable through `IMcpGateway`. The native adapter is the production implementation; a `FakeMcpGatewayAdapter` lives in the test harness only.

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
classDiagram
    class IMcpGateway {
        <<interface>>
        +Start() GatewayStatus
        +Stop() GatewayStatus
        +CurrentStatus() GatewayStatus
        +Probe() GatewayHealth
        +RegisterHttpServer(McpServerRegistration) RegistrationResult
        +RegisterStdioServer(McpServerRegistration) RegistrationResult
        +DeregisterServer(serverName) DeregistrationResult
        +ListTools() vector~McpToolDescriptor~
        +GatewayMcpUrl() string
        +AdapterType() string
        +InvalidateToolCatalog()
    }

    class NativeHttpSysGatewayAdapter {
        -httpSysHandle_
        -registeredPools_
        -toolCatalogCache_
        +AttachWorkerBridge(bridge)
        -refreshToolCatalogLocked() vector~McpToolDescriptor~
        -serveLoop()
        -handleMcpRequest(path, body) string
    }

    class FakeMcpGatewayAdapter {
        +setNextProbe(GatewayHealth)
        +setStartShouldFail(bool, string)
    }

    IMcpGateway <|.. NativeHttpSysGatewayAdapter : production
    IMcpGateway <|.. FakeMcpGatewayAdapter : tests only
```

Defined in `include/MasterControl/McpGatewayAdapters.h`. FORBIDDEN-CONTRACT §2.2: MCOS registers exactly **one logical server per managed pool** with the gateway. Autoscaled pool instances are not registered as separate public servers.

---

## Gateway state machine

The adapter progresses through five named states visible in the WinUI Shell and at `/api/health/summary`.

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
stateDiagram-v2
    direction LR
    [*] --> unknown : adapter constructed
    unknown --> starting : Start() called at service boot
    starting --> running : HttpRegisterUrl success + health probe 200
    starting --> stopped : HttpRegisterUrl failure or port conflict
    running --> stopping : Stop() called or service shutdown
    stopping --> stopped : HttpUnregisterUrl complete
    stopped --> [*]
```

| State | Meaning |
| --- | --- |
| `unknown` | Adapter constructed; `Start()` not yet called |
| `starting` | `HttpRegisterUrl` in progress; health probe not yet confirmed |
| `running` | Port bound, `/health` returns 200, MCP requests accepted |
| `stopping` | `HttpUnregisterUrl` called; in-flight requests finishing |
| `stopped` | Port fully released |

---

## Request lifecycle — end to end

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
sequenceDiagram
    autonumber
    participant Client as AI client (LAN)
    participant DNS as DNS-SD beacon
    participant GW as NativeHttpSysGatewayAdapter :8080/mcp
    participant Lease as LeaseRouter
    participant Pool as ManagedEndpointPool
    participant Inst as Worker instance N

    Client->>DNS: Browse _mcos-mcp._tcp.local
    DNS-->>Client: host:8080/mcp

    Client->>GW: POST /mcp  tools/list
    GW->>GW: parse MCP envelope, identify pool
    GW-->>Client: aggregated tool catalog (126 tools)

    Client->>GW: POST /mcp  tools/call  tool=sqlite_query
    GW->>GW: identify pool from tool namespace
    GW->>Lease: acquireLease(poolId, sessionId, stateful=true)
    Lease->>Pool: sticky lookup or least-loaded select
    Pool-->>Lease: instance N selected
    Lease-->>GW: EndpointLease(instanceId=N, state=active)
    GW->>Inst: forward tools/call via stdio JSON-RPC
    Inst-->>GW: tool result
    GW-->>Client: MCP JSON-RPC response

    note over GW,Lease: Stateless lease released after call.\nStateful lease held for session duration.
```

The native adapter handles MCP wire-protocol framing directly via HTTP.sys. The lease router handles backend instance selection. Neither layer knows about the other's internals — that separation is what ADR-003 protects.

---

## MCP `tools/list` and `tools/call` semantics

### `tools/list`

The gateway aggregates tool descriptors from every registered pool that has at least one `Ready` instance. Descriptors come from `NativeHttpSysGatewayAdapter::refreshToolCatalogLocked()`, which maintains a time-bounded cache invalidated by `InvalidateToolCatalog()` on pool state changes.

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart TB
    classDef core fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef store fill:#0a0a1a,stroke:#5a00e8,color:#d4c4ff;

    Req[tools/list request]:::core
    Cache{"Cache valid?\ntoolCatalogCacheValidUntil_"}:::core
    Return[Return cached descriptors]:::pool
    Refresh[refreshToolCatalogLocked]:::core
    Each["For each registered pool\nwith Ready instances"]:::core
    Fetch[Fetch tool descriptors from pool]:::pool
    Merge[Merge into sorted catalog]:::store
    Store[Store with TTL + return]:::pool

    Req --> Cache
    Cache -->|yes| Return
    Cache -->|no or invalidated| Refresh
    Refresh --> Each
    Each --> Fetch
    Fetch --> Merge
    Merge --> Store
```

Current count: **126 tools** from 32 pools in v0.11.0-alpha.1.

### `tools/call`

1. Gateway identifies the target pool from the tool namespace prefix.
2. Lease router selects or spawns an instance (see [Worker Pools § Lease routing](Worker-Pools)).
3. Gateway forwards the call to the selected instance via the attached `WorkerBridge`.
4. The worker responds over stdio JSON-RPC; the gateway wraps and returns the MCP response.

---

## Health probe

### Quick check

```powershell
# Via admin surface (includes gateway state, health, adapter type)
Invoke-RestMethod http://localhost:7300/api/health/summary | ConvertTo-Json

# Direct probe on the gateway port
Invoke-RestMethod http://localhost:8080/health | ConvertTo-Json
```

Expected when healthy:

```json
{
  "gateway": {
    "state": "running",
    "health": "healthy",
    "adapterType": "native-httpsys",
    "mcpUrl": "http://0.0.0.0:8080/mcp"
  }
}
```

### Tool count verification

```powershell
$tools = Invoke-RestMethod http://localhost:7300/api/gateway/tools
Write-Host "Tools served: $($tools.Count)"
```

Only pools with at least one `Ready` instance contribute tools. A count lower than 126 means one or more pools are not yet ready — check `/api/pools` for state.

### Diagnosing `state=running, health=unknown`

`health=unknown` on the native adapter means the HTTP.sys port is registered but the internal self-probe on `/health` is not resolving cleanly.

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart TD
    classDef core fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef good fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef bad fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;

    Start[health=unknown observed]:::bad
    S1["Get-Service MasterControlOrchestrationServer\nMust be Running"]:::core
    S2["netstat -ano | findstr 8080\nPort must be bound"]:::core
    S3["netsh http show urlacl\nLook for http://+:8080/ owned by MCOS"]:::core
    S4["Review runtime/events.jsonl\nfor HttpRegisterUrl error codes"]:::core
    S5["Check Windows Firewall rules\nPrivate/Domain profiles for TCP 8080"]:::core
    Resolved[Gateway returns healthy]:::good

    Start --> S1
    S1 --> S2
    S2 --> S3
    S3 --> S4
    S4 --> S5
    S5 --> Resolved
```

---

## Admin route catalog

All gateway-related admin routes are on `:7300`, not the MCP gateway port.

| Method | Route | Returns |
| --- | --- | --- |
| `GET` | `/api/health/summary` | Gateway state, health, MCP URL, tool count |
| `GET` | `/api/gateway/status` | `GatewayStatus` (state, adapterType, mcpUrl) |
| `GET` | `/api/gateway/health` | `GatewayHealth` (status, message, lastProbedAtUtc) |
| `GET` | `/api/gateway/tools` | `[McpToolDescriptor]` — 126 tools in v0.11.0-alpha.1 |
| `POST` | `/api/gateway/start` | Triggers `Start()`; returns new `GatewayStatus` |
| `POST` | `/api/gateway/stop` | Triggers `Stop()`; returns new `GatewayStatus` |
| `GET` | `/api/diagnostics/summary` | Aggregated diagnostic snapshot (v0.11.0) |
| `GET` | `/api/diagnostics/self-test` | Runtime self-test results (v0.11.0) |
| `GET` | `/api/diagnostics/events` | Diagnostic event log with `?max=`, `?severity=`, `?source=` filters |
| `GET` | `/api/diagnostics/export` | Full diagnostic bundle as `?format=markdown` or `?format=json` |
| `POST` | `/api/diagnostics/clear` | Returns `501` — intentionally not implemented in Slice A |

---

## Supervised-gateway tombstone

An earlier design proposed a "supervised gateway" substrate — a gateway that ran as a child process supervised by the MCOS service. This was evaluated and rejected during ADR-003. The decision record is preserved but the implementation was never shipped. **There is no `supervisedGateway` or `mcpjungle` substrate option in v0.11.0-alpha.1.**

Any config file that carries `"type": "supervisedGateway"` or `"type": "mcpjungle"` deserializes without error. The runtime silently discards the field and constructs `NativeHttpSysGatewayAdapter`.

---

## Substrate decision summary

| Factor | MCPJungle (retired) | NativeHttpSysGatewayAdapter (shipping) |
| --- | --- | --- |
| Binary dependency | External binary, separate process | In-process Win32 HTTP.sys; no binary |
| Supervision | Required as a child process | Not needed — kernel driver |
| Port binding | Owned by the external process | Owned by HTTP.sys via `HttpRegisterUrl` |
| Startup failure mode | Supervised crash → restart cycle | `HttpRegisterUrl` error; logged and reported |
| ADR | Retired by ADR-003 | Selected by ADR-003 |

---

## Related pages

[ADR-002-gateway-first-mcp-realignment](ADR-002-gateway-first-mcp-realignment) · [ADR-003-mcp-gateway-substrate-decision](ADR-003-mcp-gateway-substrate-decision) · [Worker-Pools](Worker-Pools) · [LAN-Discovery](LAN-Discovery) · [Configuration](Configuration) · [Windows-Firewall-LAN-Mode](Windows-Firewall-LAN-Mode) · [API-Reference](API-Reference) · [Troubleshooting](Troubleshooting)
