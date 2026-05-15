# Master Control Orchestration Server

![version](https://img.shields.io/badge/version-v0.11.0--alpha.2-00f6ff?style=flat-square)
![channel](https://img.shields.io/badge/channel-Internal%20Alpha-ff8c00?style=flat-square)
![released](https://img.shields.io/badge/released-2026--05--15-031018?style=flat-square)
![platform](https://img.shields.io/badge/platform-Windows%2011%20%E2%80%A2%20Server%202022-0a1018?style=flat-square)
![toolchain](https://img.shields.io/badge/toolchain-C%2B%2B20%20%E2%80%A2%20WinUI%203%20%E2%80%A2%20CMake-00aacc?style=flat-square)
![architecture](https://img.shields.io/badge/architecture-LAN%20MCP%20Gateway%20Host-1cf2c1?style=flat-square)
![tls](https://img.shields.io/badge/tls-HTTPS%20dual--bind%20(optional)-5a00e8?style=flat-square)
![governance](https://img.shields.io/badge/governance-CLU%20%2B%20Forsetti-5a00e8?style=flat-square)

> **Internal alpha — `v0.11.0-alpha.2`.** Adds optional **HTTPS dual-bind on the MCP gateway** so strict clients (ChatGPT connector-edge, Claude.ai web, security-conscious browser extensions) that refuse plain HTTP can connect. HTTP fallback on 8080 stays available; HTTPS on 8443 is added when `cfg.mcpGateway.tlsEnabled=true`. Cert is operator-managed via `scripts\Configure-LocalServerCert.ps1`. LAN trust posture intact (`auth=none, trust=lan`); transport TLS and app-layer auth are separate concerns. See [TLS & HTTPS](TLS-and-HTTPS), [Versions](Versions), and [Release Gate](Release-Gate).

MCOS is a **Windows-native LAN MCP Gateway host**. External AI coding clients (Claude Code, Codex, Grok, ChatGPT, generic MCP) connect to one MCOS-advertised endpoint, consume server-generated onboarding profiles and CLU/Forsetti governance bundles, and operate against supervised MCP server and sub-agent worker pools. MCOS owns LAN discovery, governance distribution, telemetry, worker supervision, autoscaling, dashboarding, and Windows packaging.

---

## The product in one diagram

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018', 'fontFamily': 'Segoe UI, system-ui, sans-serif'}}}%%
flowchart LR
    classDef accent fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef client fill:#031827,stroke:#5AE8FF,color:#A8DCFF;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef ops fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;

    Op((👤 Operator))

    subgraph LAN[LAN AI clients]
        CC[Claude Code]:::client
        CX[Codex]:::client
        GR[Grok]:::client
        CG[ChatGPT connector-edge]:::client
        GN[Generic MCP]:::client
    end

    subgraph MCOS[Master Control Orchestration Server]
        DISC[LAN Discovery<br/>DNS-SD + UDP beacon<br/>auth=none, trust=lan]:::accent
        GW[MCP Gateway<br/>Native HTTP.sys<br/>0.0.0.0:8080/mcp]:::accent
        OB[Onboarding<br/>per-client profiles]:::accent
        GOV[Governance<br/>Win/macOS/iOS bundles]:::accent
        SUP[Worker Supervisor<br/>+ Lease Router<br/>+ stdio bridge]:::accent
        DIAG[Diagnostics & Telemetry<br/>Aggregator + ring + jsonl]:::accent
        POOL[(Managed Endpoint Pools<br/>25 MCP servers + 7 sub-agents<br/>32 pools · 126 tools)]:::pool
    end

    Op -->|Browser dashboard<br/>+ WinUI Shell| DIAG
    LAN -->|DNS-SD discovery| DISC
    DISC --> GW
    LAN -->|MCP requests| GW
    LAN -.->|first connect| OB
    LAN -.->|on demand| GOV
    GW --> SUP
    SUP --> POOL
    POOL -.->|heartbeats + jsonl| DIAG
```

The architecture target is the **gateway-first MCP host** declared in [ADR-002](ADR-002-gateway-first-mcp-realignment) and locked at the substrate level by [ADR-003](ADR-003-mcp-gateway-substrate-decision). The only shipping substrate is the in-process Win32 HTTP.sys adapter (`NativeHttpSysGatewayAdapter` behind `IMcpGateway`). `cfg.mcpGateway.type` is retained for back-compat deserialization only — the runtime always binds the native adapter on `0.0.0.0:cfg.mcpGateway.listenPort` at `cfg.mcpGateway.mcpPath`.

---

## I want to…

### Set it up
| Task | Page |
|---|---|
| Install MCOS for the first time | [Quick Start](Quick-Start) |
| Run the MSI installer | [Packaging & MSI](Packaging-and-Gateway-Binary) |
| Configure ports / instance name / resources | [Configuration](Configuration) |
| Make MCOS discoverable on the LAN | [LAN Discovery](LAN-Discovery) + [Windows Firewall & LAN Mode](Windows-Firewall-LAN-Mode) |
| Open Start Menu / Desktop shortcuts | [Maintenance § Shortcuts](Maintenance) |

### Connect AI clients
| Task | Page |
|---|---|
| Onboard Claude Code | [Onboarding § Claude Code](Onboarding) |
| Onboard Codex | [Onboarding § Codex](Onboarding) |
| Onboard Grok | [Onboarding § Grok](Onboarding) |
| Onboard ChatGPT (connector-edge) | [Onboarding § ChatGPT](Onboarding) |
| Onboard a generic MCP client | [Onboarding § Generic](Onboarding) |
| Hand a client a governance bundle | [CLU Governance](CLU-Governance) |
| Pull a config bundle for a LAN client | [Client Config Bundle](Client-Config-Bundle) |
| Operate a remote LAN-peer client | [Remote Client](Remote-Client) |

### Use it day to day
| Task | Page |
|---|---|
| Check that everything is healthy | [Daily Operations § Health check](Daily-Operations) |
| See what AI clients are connected right now | [Daily Operations § Connected clients](Daily-Operations) |
| See what just happened on the host | [Daily Operations § Activity stream](Daily-Operations) |
| Query / search / export persisted events | [Telemetry & Activity § Diagnostics export](Telemetry-and-Activity) |
| Add a managed MCP server pool | [Worker Pools § Add a pool](Worker-Pools) |
| Drain a pool for maintenance | [Worker Pools § Drain](Worker-Pools) |
| Force scale a pool | [Worker Pools § Scale](Worker-Pools) |
| Approve / reject a governance action | [Governance § Approval queue](Governance) |
| Change a setting (port, beacon, resources) | [Configuration § Editing live](Configuration) |
| Drive MCOS from a Claude Code session | [Claude Code Plugin](Claude-Code-Plugin) |
| Watch the Tron-themed dashboard | [Dashboard](Dashboard) + [Tron UI Theme](Tron-UI-Theme) |

### Maintain
| Task | Page |
|---|---|
| Upgrade to a new MCOS version | [Maintenance § Upgrade](Maintenance) |
| Repair a broken installation | [Maintenance § Repair](Maintenance) |
| Back up configuration + data | [Maintenance § Backup](Maintenance) |
| Uninstall cleanly | [Maintenance § Uninstall](Maintenance) |
| Build a fresh MSI from source | [Operations § Build pipeline](Operations) |
| Run the release gate locally | [Release Gate](Release-Gate) |
| Tag a new alpha / beta / rc / retail | [Versions § Channel semantics](Versions) |

### Diagnose
| Symptom | Page |
|---|---|
| LAN clients can't find the host | [Troubleshooting § LAN discovery](Troubleshooting) |
| Gateway shows `state=running, health=unknown` | [Troubleshooting § Gateway](Troubleshooting) |
| `Get-NetFirewallRule -DisplayName 'MCOS *'` returns nothing | [Windows Firewall & LAN Mode](Windows-Firewall-LAN-Mode) |
| Service won't start | [Troubleshooting § Service hung](Troubleshooting) |
| Pool worker keeps crashing | [Troubleshooting § Pool churn](Troubleshooting) |
| Clients connect but get 403 on a privileged action | [Troubleshooting § Missing privilege](Troubleshooting) |
| Disk filling with `runtime/telemetry.jsonl` | [Troubleshooting § Log rotation](Troubleshooting) |
| Where are the logs? | [Troubleshooting § Where are the logs](Troubleshooting) |

### Look something up
| Topic | Page |
|---|---|
| Every HTTP route the runtime exposes | [API Reference](API-Reference) |
| Every field of `mcos.config.json` | [Configuration](Configuration) |
| Dashboard destinations and what each one does | [Dashboard](Dashboard) |
| Telemetry semantics (`unavailable` vs `idle`) | [Telemetry & Activity](Telemetry-and-Activity) |
| MCP / Sub-Agent pool catalog | [Worker Pools § Catalog](Worker-Pools) + [Sub-Agents](Sub-Agents) |
| LAN discovery service types + TXT fields | [LAN Discovery](LAN-Discovery) |
| MSI ProductVersion ↔ semver mapping | [Versions § MSI mapping](Versions) |

---

## Reference

These pages explain why MCOS works the way it does. Read when something is not behaving as expected, or before making structural changes.

| Reference | Page |
|---|---|
| Runtime composition + diagrams | [Architecture](Architecture) |
| Why each design choice was made | [Architecture Decisions](Architecture-Decisions) |
| ADR-001 LAN client identity model | [ADR-001](ADR-001-lan-client-control-plane) |
| ADR-002 gateway-first realignment | [ADR-002](ADR-002-gateway-first-mcp-realignment) |
| ADR-003 native HTTP.sys substrate | [ADR-003](ADR-003-mcp-gateway-substrate-decision) |
| What `IMcpGateway` / the native adapter does | [Gateway](Gateway) |
| How worker pools are supervised | [Worker Pools](Worker-Pools) |
| How LAN discovery is wired | [LAN Discovery](LAN-Discovery) |
| Release / packaging flow | [Operations](Operations) + [Release Gate](Release-Gate) |
| Per-release notes + PHASE-00 → PHASE-14 timeline | [Versions](Versions) |
| Tron palette + motion (UI) | [Tron UI Theme](Tron-UI-Theme) |

---

## Current release

| Field | Value |
|---|---|
| Version | `v0.11.0-alpha.1` |
| Channel | Internal Alpha |
| Released | 2026-05-15 |
| Theme | PHASE-14 Slice A diagnostics surface + first alpha MSI |
| Base commit | [`94cad65`](https://github.com/flynn33/Master-Control-Orchestration-Server/commit/94cad65) (v0.11.0 merge tip) |
| Tag | [`v0.11.0-alpha.1`](https://github.com/flynn33/Master-Control-Orchestration-Server/releases/tag/v0.11.0-alpha.1) (pending) |
| Repository | [Master-Control-Orchestration-Server](https://github.com/flynn33/Master-Control-Orchestration-Server) |
| MSI | `MasterControlOrchestrationServer-v0.11.0-alpha.1-win-x64.msi` (23 MB, ProductVersion `0.11.0.1`) |

**Closed items in this cut:** operator-audit items 1–7 (MCP server reachability resync, supervisor env-block, telemetry persistence, log rotation, query-param aliases, SSE resume, JSON strictness, npx pool seeds, `/api/runtime/*` route surface, PHASE-14 Slice A diagnostics routes).

**Deferred to the next iteration:** PHASE-14 Slices B–E (MCP plugin tools, WinUI Shell `DiagnosticsSectionControl`, browser dashboard Diagnostics tab, `SqliteDiagnosticsStore` enabling `POST /api/diagnostics/clear`).

**Indefinitely deferred to retail:** LAN-trust application-layer auth (item 8).
