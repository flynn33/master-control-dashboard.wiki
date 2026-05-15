# ADR-002 — Gateway-First MCP Realignment

> **Type:** ADR · **Audience:** Anyone changing the gateway topology, discovery contract, worker pool model, or operator-vs-AI-client trust split.
>
> **Status:** Accepted · **Date:** 2026-04-30 · **Builds on:** [ADR-001](ADR-001-lan-client-control-plane) · **Supersedes (in part):** ADR-001 §3 and §6 for the AI-client surface · **Locked at substrate level by:** [ADR-003](ADR-003-mcp-gateway-substrate-decision)

---

## Context

ADR-001 corrected MCOS away from embedded provider execution and toward a LAN client control plane. Its provider-removal program delivered in the runtime and modules — zero `Provider*` / `AutoConnect*` / `/api/providers` references remain in the core runtime.

What ADR-001 did **not** answer is how external AI clients actually reach the shared MCP and sub-agent fabric, how that fabric is discovered on the LAN, how shared servers and sub-agents are operated as supervised infrastructure, and how the trust boundary divides the operator surface from the AI-client surface.

ADR-001's implicit answer was: every authenticated client identifies itself with `X-MCOS-Client-Id`, reads the catalog from `/api/client/mcp-servers` and `/api/client/sub-agents`, and addresses backends individually. That answer scales poorly — each client must implement MCOS-specific identification, and addressing every backend MCP server independently pollutes client tool lists and breaks under autoscaling.

The mainstream MCP gateway pattern — a single client-facing endpoint that aggregates many backend servers — is not optional. External AI clients (Claude Code, Codex, Grok, ChatGPT connector-edge, generic MCP clients) expect to be pointed at one URL and to receive aggregated tool listings transparently.

---

## Decision

MCOS is a Windows-native LAN MCP Gateway host. AI coding clients connect to one MCOS-advertised MCP endpoint and consume an aggregated tool surface; MCOS operates the supervised worker fabric behind that endpoint.

### Before / after architecture

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart TB
    classDef core fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef ext fill:#031827,stroke:#5AE8FF,color:#A8DCFF;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef gov fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;
    classDef store fill:#0a0a1a,stroke:#5a00e8,color:#d4c4ff;

    subgraph BEFORE[Before - ADR-001 implicit model]
        direction LR
        BA[AI client]:::ext
        BH[X-MCOS-Client-Id header]:::store
        BC1[catalog /api/client/mcp-servers]:::gov
        BC2[address each backend directly]:::gov
        BA --> BH --> BC1 --> BC2
    end

    subgraph AFTER[After - ADR-002 gateway-first]
        direction LR
        AA[AI client]:::ext
        AD[DNS-SD discovery\n_mcos-mcp._tcp.local]:::pool
        AGW[NativeHttpSysGatewayAdapter\nTCP 8080/mcp\naggregated tools]:::core
        ALR[Lease Router]:::core
        AWP[Supervised worker pools\n25 MCP + 7 sub-agents]:::pool
        AA --> AD --> AGW --> ALR --> AWP
    end
```

### Twelve consequences locked by this decision

**§1 — Two surfaces, one trust model.** The admin/operator API (`/api/*` on TCP 7300) keeps the LAN-trusted `X-MCOS-Client-Id` model from ADR-001 §3 — operators are identified for activity attribution and privileged mutation. The AI-client surface (the MCP gateway on TCP 8080/mcp) carries `auth=none, trust=lan` with no per-request client identity. Trust is enforced by the trusted LAN boundary and Windows Firewall profile scoping (Private/Domain only).

**§2 — One MCP gateway URL.** MCOS advertises exactly one MCP endpoint to AI clients. The gateway substrate is behind a replaceable C++ adapter (`IMcpGateway`). ADR-003 resolves the substrate choice in favour of the in-process `NativeHttpSysGatewayAdapter`.

**§3 — Autoscaled clones are never exposed as separate public tools.** When a managed worker pool scales out, new instances live behind a stable logical pool endpoint. Clients see one logical tool namespace per pool, never per instance.

**§4 — LAN discovery is DNS-SD/mDNS first.** MCOS advertises three service types: `_mcos._tcp.local`, `_mcos-mcp._tcp.local`, `_mcos-onboarding._tcp.local`. TXT fields carry `product=MCOS`, `role=mcp-gateway`, `gateway=native`, `mcp_path=/mcp`, `config_path=/api/onboarding`, `governance_path=/api/governance/bundles`, `protovers=2025-03-26`, `auth=none`, `trust=lan`, `clu=true`, `forsetti=true`. A normalised discovery document is served at `/.well-known/mcos.json` and mirrored by `/api/discovery`. A UDP JSON beacon on port 7301 remains as a backward-compatibility fallback.

**§5 — Onboarding profiles per client type.** MCOS generates configuration tailored to each known AI client at `/api/onboarding/{clientType}` for `claude-code`, `codex`, `grok`, `chatgpt`, and `generic`. Every profile points at the single gateway MCP URL, declares `authRequired=false`, and links to the governance bundle for the requesting platform.

**§6 — CLU/Forsetti is the governance distributor — not an AI-client auth system.** CLU serves platform-specific governance bundles at `/api/governance/bundles/{windows|macos|ios}`. Each bundle carries `platform`, `forsettiFrameworkVersion`, `agenticCodingFrameworkVersion`, `cluSchemaVersion`, `instructionsMarkdown`, `rulesJson`, `decisionPolicy`, `checksum`, `generatedAt`. CLU does not gate AI-client tool listing or tool invocation through the gateway.

**§7 — MCP servers and sub-agents are supervised managed endpoint pools.** The model is `EndpointTemplate`, `EndpointInstance`, `ManagedEndpointPool`, `WorkerSupervisor`, `EndpointLease`, `LeaseRouter`, `ScalePolicy`, `DrainPolicy`. Worker process trees are contained with Win32 Job Objects (`CreateProcessW` + `AssignProcessToJobObject` + `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`).

**§8 — Autoscaling is sticky-session safe.** When a pool saturates, MCOS scales out the same logical pool. Stateful MCP sessions stay sticky to their existing instance; new sessions route to the new instance.

**§9 — Telemetry is honest.** Host telemetry uses PDH (CPU/disk/network/process counters) and DXGI (GPU memory where available). Per-AI-client CPU/GPU/disk telemetry exists only when the client supplies it via heartbeat; otherwise the dashboard shows `unavailable` (represented internally as `-1.0`). No fake utilisation, no placeholder success states.

**§10 — Windows release gate.** The CI pair (`windows-build-test-package.yml` + `release.yml`) blocks every release on a green `windows-product-gate` check. No `workflow_dispatch` bypass of a same-SHA build.

**§11 — Forsetti vendoring is sealed.** No edits to `vendor/forsetti/`. Module manifest boundaries are preserved. `scripts/check-mastercontrol-forsetti.ps1` is updated when architecture changes invalidate its assumptions.

**§12 — Phased delivery is mandatory.** All work proceeds through the phase manifest at `handoff/realignment/manifest.json` (PHASE-00 through PHASE-14+), one phase at a time, file-by-file plan before edits, completion report after edits.

---

## Gateway topology

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart LR
    classDef core fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef ext fill:#031827,stroke:#5AE8FF,color:#A8DCFF;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef gov fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;
    classDef store fill:#0a0a1a,stroke:#5a00e8,color:#d4c4ff;

    AI[AI client]:::ext
    DISC[DNS-SD _mcos-mcp._tcp.local\nUDP beacon 7301]:::pool
    GW[NativeHttpSysGatewayAdapter\n0.0.0.0:8080/mcp\nIMcpGateway impl]:::core
    LR[Lease Router\nsticky + least-loaded]:::core
    SUP[Worker Supervisor\nCreateProcessW + Job Objects]:::core
    P1[pool: sqlite-npx]:::pool
    P2[pool: filesystem]:::pool
    P3[pool: architect sub-agent]:::pool
    P4[... 29 more pools]:::pool

    AI -->|discover| DISC
    AI -->|tools/list tools/call| GW
    GW --> LR --> SUP
    SUP --> P1 & P2 & P3 & P4
```

---

## What this ADR does NOT change from ADR-001

- ADR-001 §1 (provider stack removal) — reaffirmed. No provider-era execution returns.
- ADR-001 §2 (MCOS never calls AI models) — reaffirmed.
- ADR-001 §4 (per-client privilege flags on `LanClient`) — survives on the **operator surface**.
- ADR-001 §5 (autonomous mode for MCP/sub-agent creation) — survives on the operator surface.
- ADR-001 §7 (CLU governance is central) — reaffirmed and extended into platform bundle distribution.

## What this ADR explicitly changes from ADR-001

- ADR-001 §3 (AI-client connection model) — **superseded for the AI-client surface**. The gateway carries `auth=none, trust=lan`, no per-request client identity. ADR-001 §3 stays in force on the operator surface for activity attribution.
- ADR-001 §6 (catalog read as AI-client tool path) — **superseded**. AI clients reach tools through the single gateway URL. `/api/client/mcp-servers` and `/api/client/sub-agents` remain available to operator tooling.

---

## Consequences

**Positive.** AI clients consume MCOS through the same shape they consume any modern MCP gateway: one URL, aggregated tools, no proprietary auth header. Worker supervision via Job Objects prevents orphaned process trees. Autoscaling becomes possible without breaking client-visible tool namespaces. Telemetry honesty closes the gap between dashboard visuals and reality.

**Negative.** The repo grows new subsystems (gateway adapter, discovery service, onboarding service, governance bundle service, supervisor, lease router, autoscaler, telemetry aggregator, dashboard reskin, CI hardening). The trusted-LAN assumption is even more load-bearing than under ADR-001, because the AI-client gateway carries no app-layer auth at all.

**Neutral.** The `IMcpGateway` adapter abstraction (§2) was specifically designed to keep the substrate choice reversible. ADR-003 resolves it; future ADRs can replace the substrate again inside the same interface without any client contract changes.

---

## Delivery timeline

| Phase | Topic | Status |
|---|---|---|
| PHASE-00 | Repo baseline + this ADR | Shipped |
| PHASE-01 | Provider-era residual cleanup | Shipped |
| PHASE-02 | `IMcpGateway` + initial adapter + supervised-mock fallback | Shipped |
| PHASE-03 | DNS-SD + UDP beacon + discovery document | Shipped |
| PHASE-04 | Onboarding profiles per client type | Shipped |
| PHASE-05 | CLU governance bundles | Shipped |
| PHASE-06 | Managed worker pools + Worker Supervisor | Shipped |
| PHASE-07 | Lease router + autoscaling | Shipped |
| PHASE-08 | Telemetry aggregator | Shipped |
| PHASE-09 | Tron dashboard realignment | Shipped |
| PHASE-10 | Windows hardening + CI + MSI + release gate | Shipped |
| PHASE-11 | Native gateway evaluation (substrate decision) | Shipped — see ADR-003 |
| PHASE-12 | `NativeHttpSysGatewayAdapter` in-process gateway | Shipped at v0.9.0 |
| PHASE-13 | Win2D / Direct2D shell rendering | Scheduled |
| PHASE-14 | Diagnostics module (Slice A shipped v0.11.0-alpha.1) | In progress |

---

## References

- Realignment master: `docs/implementation/MCOS-REALIGNMENT-MASTER.md`
- Gateway/discovery contract: `docs/implementation/MCP-GATEWAY-DISCOVERY-CONTRACT.md`
- CLU governance bundle contract: `docs/implementation/CLU-GOVERNANCE-BUNDLE-CONTRACT.md`
- Phase manifest: `handoff/realignment/manifest.json`
- [ADR-001](ADR-001-lan-client-control-plane) — the decision this builds on
- [ADR-003](ADR-003-mcp-gateway-substrate-decision) — locks the substrate choice

---

## Related pages

[Architecture Decisions](Architecture-Decisions) · [ADR-001](ADR-001-lan-client-control-plane) · [ADR-003](ADR-003-mcp-gateway-substrate-decision) · [Architecture](Architecture) · [Gateway](Gateway) · [Worker Pools](Worker-Pools) · [LAN Discovery](LAN-Discovery) · [Versions](Versions)
