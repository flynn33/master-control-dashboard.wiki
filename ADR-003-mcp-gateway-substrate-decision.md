# ADR-003 — MCP Gateway Substrate Decision

> **Type:** ADR · **Audience:** Anyone changing the gateway adapter, evaluating a future substrate, or reading why no external gateway binary is involved.
>
> **Status:** Accepted · **Date:** 2026-05-02 · **Builds on:** [ADR-002](ADR-002-gateway-first-mcp-realignment) §2 and §11 · **Supersedes:** the original "keep MCPJungle for v0.6.x" interim decision (same ADR, revised at v0.9.0 when PHASE-12 shipped)

---

## Context

ADR-002 §2 established the `IMcpGateway` adapter abstraction and deferred the substrate choice to PHASE-11. It noted that the adapter exists precisely so that decision does not break clients. PHASE-11 was the evaluation phase; it produced a decision matrix, native gateway requirements, migration plan, and operational limitations report.

Two facts shaped the evaluation:

1. **The adapter abstraction works.** Every phase from PHASE-02 through PHASE-11 is substrate-agnostic by construction. Either substrate can satisfy the entire stack without client contract changes.

2. **The operator-experience friction trigger fired.** ADR-003's originally documented trigger #4 — "New operators consistently fail to install the external gateway binary alongside MCOS" — was observed in practice. This activated PHASE-12 per the documented trigger mechanism.

PHASE-12 built `NativeHttpSysGatewayAdapter` — a Win32 HTTP.sys-backed MCP gateway running in-process inside `MasterControlServiceHost.exe` — and it shipped at v0.9.0. The external gateway binary approach was retired in the same release.

---

## Decision

**The only shipping MCP gateway substrate is `NativeHttpSysGatewayAdapter` — the in-process Win32 HTTP.sys adapter behind `IMcpGateway`.**

The legacy external gateway binary approach is retired. `cfg.mcpGateway.type` is retained for backward-compatible JSON deserialization only. The runtime always constructs `NativeHttpSysGatewayAdapter` regardless of the value stored in config.

### Substrate alternatives considered

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart TB
    classDef core fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef gov fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;
    classDef store fill:#0a0a1a,stroke:#5a00e8,color:#d4c4ff;
    classDef ext fill:#031827,stroke:#5AE8FF,color:#A8DCFF;

    Q[Substrate selection\nPHASE-11 evaluation]:::core

    OPT1[External Go binary\nsupervised child process\nvia Job Objects]:::gov
    OPT2[Third-party HTTP server\nvendored into C++ tree]:::gov
    OPT3[Docker sidecar gateway]:::gov
    OPT4[NativeHttpSysGatewayAdapter\nin-process Win32 HTTP.sys\nfirst-party C++20]:::pool

    R1[Rejected - operator friction\ninstall complexity\nprocess-boundary latency\nnot Windows-native]:::gov
    R2[Rejected - ADR-002 §11\nvendoring policy forbids\nthird-party HTTP in C++ tree]:::gov
    R3[Rejected - ADR-002 §10\nDocker not the required\nWindows production path]:::gov
    CHOSEN[CHOSEN - zero external install\nWindows-native\nin-process performance\nfull IMcpGateway impl]:::pool

    Q --> OPT1 --> R1
    Q --> OPT2 --> R2
    Q --> OPT3 --> R3
    Q --> OPT4 --> CHOSEN
```

---

## NativeHttpSysGatewayAdapter — what it is

`NativeHttpSysGatewayAdapter` implements `IMcpGateway` using the Win32 HTTP.sys kernel-mode stack (`httpapi.lib`). It runs inside `MasterControlServiceHost.exe` — no child process, no inter-process hop, no separate binary to install.

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart LR
    classDef core fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef ext fill:#031827,stroke:#5AE8FF,color:#A8DCFF;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef store fill:#0a0a1a,stroke:#5a00e8,color:#d4c4ff;

    AI[AI client\nLAN host]:::ext
    HTTP[HTTP.sys URL Group\nkernel-mode TCP :8080]:::store
    ADAPT[NativeHttpSysGatewayAdapter\nIMcpGateway impl\nin MasterControlServiceHost.exe]:::core
    PROTO[McpProtocol\nJSON-RPC decode + encode\ntools/list tools/call\nnotifications/initialized]:::core
    BRIDGE[McpStdioBridge\nbidirectional pipe per instance]:::core
    LR[LeaseRouter\nsticky + least-loaded]:::core
    POOL[Supervised worker pool instance\nnpx-spawned child process]:::pool

    AI -->|POST /mcp| HTTP --> ADAPT --> PROTO --> BRIDGE --> LR --> POOL
    POOL -->|JSON-RPC response| BRIDGE --> PROTO --> ADAPT --> HTTP --> AI
```

| Component | Source |
|---|---|
| `IMcpGateway` interface | `include/MasterControl/McpGatewayAdapters.h` |
| `NativeHttpSysGatewayAdapter` impl | `src/MasterControlApp/McpGatewayAdapters.cpp` |
| `McpStdioBridge` | `src/MasterControlApp/McpStdioBridge.cpp` |
| `McpProtocol` | `src/MasterControlApp/McpProtocol.cpp` |
| Adapter selection in runtime | `src/MasterControlApp/MasterControlRuntime.cpp` (construction site) |
| HTTP.sys link dependency | `src/MasterControlApp/CMakeLists.txt` — `httpapi.lib` |

---

## MCP protocol surface

| Method | Behaviour |
|---|---|
| `POST /mcp` (initialize) | MCP handshake; returns `serverInfo` with name `MCOS Native Gateway` and version |
| `POST /mcp` (tools/list) | Returns aggregated tool list from all ready pool instances |
| `POST /mcp` (tools/call) | Routes to lease-router-selected instance; stdio bridge delivers request and returns response |
| `GET /mcp` | Returns HTTP 405 Method Not Allowed (confirms listener is alive) |
| `GET /health` (or configured `mcpGateway.healthPath`) | Returns structured JSON with `gateway.state` and `gateway.health` |
| `notifications/initialized` | Accepted; no-op |

Session affinity: the adapter honours `Last-Session-ID` in the request context to route stateful sessions to their original instance.

---

## What this ADR does NOT change

- ADR-002 §2 remains the canonical statement of the gateway-first model. The `IMcpGateway` interface is locked; any future substrate must satisfy it.
- ADR-002 §11 remains in force. Forsetti is sealed; the native gateway is first-party MCOS C++ and respects the same vendoring rule.
- The honest-fallback rule stays in force: when `mcpGateway.enabled=false`, the runtime reports honest `state=disabled` and the port returns `503 Service Unavailable`. No fake live infrastructure.
- PHASE-10's release gate stays in force. CI exercises the native adapter on every build.

## What this ADR explicitly changes

- The keep-or-replace question is **resolved** rather than open. The external gateway binary approach is retired.
- Operators no longer install any external dependency for the MCP gateway surface — the MSI is sufficient.
- `cfg.mcpGateway.type` is a deserialization-only field. It does not control runtime behaviour.
- The `FakeMcpGatewayAdapter` test double remains for unit and integration testing. It satisfies `IMcpGateway` and is not shipped.

---

## Consequences

**Positive.** Zero external binary means zero operator install friction for the gateway. The Windows-native posture is fully honoured — HTTP.sys is a first-class Win32 API. In-process performance removes the process-boundary hop that the supervised-child model carried. The `IMcpGateway` abstraction means future substrates (if ever needed) slot in without client contract changes.

**Negative.** The in-process substrate carries more MCOS-owned code than the supervised-child approach did. Defects in `NativeHttpSysGatewayAdapter` or `McpStdioBridge` affect the same process as the rest of the runtime. Crash isolation between the gateway and the supervisor is weaker than in a two-process design.

**Neutral.** If a future ADR activates a new substrate (e.g. a high-performance async variant), it slots into `IMcpGateway` and is wired through `cfg.mcpGateway.type` at construction time. ADR-002 §2's reversibility guarantee holds.

---

## Acceptance criteria (verified at PHASE-12 ship)

| Check | Result |
|---|---|
| MCP initialize handshake succeeds against `http://lan-ip:8080/mcp` | Verified |
| `serverInfo.name` == `MCOS Native Gateway` | Verified |
| `tools/list` and `tools/call` route through supervisor + lease router | Verified |
| Boot self-test gateway probes green | Verified |
| `GET /mcp` returns HTTP 405 | Verified |
| `GET /health` returns 200 with `gateway.state` | Verified |
| `scripts/check-mastercontrol-forsetti.ps1` passes | Verified |
| `ctest` passes with native adapter tests | Verified |

---

## If a future substrate is needed

A future maintainer who observes a genuine need for a different substrate should:

1. Author a new ADR that supersedes this one, documenting the trigger and the evidence.
2. Implement a new class satisfying `IMcpGateway` exactly.
3. Wire it through `cfg.mcpGateway.type` at the construction site in `MasterControlRuntime.cpp`.
4. Ship `NativeHttpSysGatewayAdapter` alongside it for operators who prefer the current substrate.
5. Update `check-mastercontrol-forsetti.ps1` if architecture assumptions change.

No client contract changes are required — the topology stays single-endpoint to clients regardless of which `IMcpGateway` impl is active.

---

## References

- [ADR-002 §2](ADR-002-gateway-first-mcp-realignment) — gateway-first decision and `IMcpGateway` abstraction
- [ADR-002 §11](ADR-002-gateway-first-mcp-realignment) — vendoring rules
- `handoff/realignment/PHASE-11-native-gateway-option.md` — evaluation memo
- `handoff/realignment/PHASE-12-native-http-sys-gateway.md` — PHASE-12 implementation packet
- `handoff/realignment/manifest.json` — phase manifest with PHASE-12 status and acceptance criteria
- [Gateway](Gateway) — runtime gateway surface documentation
- [Packaging and MSI](Packaging-and-Gateway-Binary) — what the MSI installs

---

## Related pages

[Architecture Decisions](Architecture-Decisions) · [ADR-001](ADR-001-lan-client-control-plane) · [ADR-002](ADR-002-gateway-first-mcp-realignment) · [Architecture](Architecture) · [Gateway](Gateway) · [Packaging and MSI](Packaging-and-Gateway-Binary) · [Windows Firewall LAN Mode](Windows-Firewall-LAN-Mode) · [Versions](Versions)
