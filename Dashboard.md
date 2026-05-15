# Dashboard

> **Type:** Reference · **Audience:** Operators · **Version:** v0.11.0-alpha.1

![shell](https://img.shields.io/badge/WinUI%20Shell-priority%20surface-00f6ff?style=flat-square)
![browser](https://img.shields.io/badge/browser%20dashboard-LAN%20accessible-5a00e8?style=flat-square)
![palette](https://img.shields.io/badge/palette-Tron-1cf2c1?style=flat-square)
![port](https://img.shields.io/badge/admin%20port-7300-ff00d9?style=flat-square)

MCOS ships two operator surfaces that consume the same Admin API on port 7300:

- **WinUI Shell** (`MasterControlShell.exe`) — native WinUI 3 desktop app. The priority surface for operators accessing the host via RDP. Loads directly from the Start Menu or Desktop shortcut. No browser required.
- **Browser dashboard** (`http://HOST:7300/`) — full-feature Tron-themed web UI served from `share\MasterControlOrchestrationServer\web\`. Accessible from any machine on the LAN.

Both surfaces use the same Tron palette, the same section structure, and the same REST + SSE API. A screenshot of one looks identical in palette and layout to the other.

---

## Section navigation map

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
mindmap
  root((MCOS Dashboard))
    Overview
      Gateway status chip
      Pool summary counts
      Active leases + client presence
      Claude Code Control card
    Gateway
      NativeHttpSysGatewayAdapter health
      MCP tool surface listing
      Lifecycle controls start / stop
    Pools - Runtime
      32 managed endpoint pools
      Per-pool state machine chip
      Saturation gauge
      Lease count + instance count
      Add / drain / scale / remove
    Clients - Telemetry
      Heartbeat-driven presence roster
      Per-client CPU + RAM metrics
      unavailable sentinel rendering
    LAN Identity
      ADR-001 operator client management
      Privilege flag toggles
      Autonomous mode toggle
      Config bundle download
    Governance - CLU
      CLU posture indicator
      Bundle download by platform
      Pending approval queue
    Onboarding
      Per-type profile display
      Manual copy endpoint + port
      claude-code / codex / grok / chatgpt / generic
    Discovery
      DNS-SD service types
      TXT record fields
      Gateway + governance + onboarding URLs
    Shared Fabric - Runtime
      Operator endpoint catalog
      MCP server inventory
      Sub-agent inventory
    Activity
      Live event ring 512 events
      SSE push channel
      Severity filter
    Exports
      Server-authored config bundles
      Gateway profile download
      Manual download first-class
```

---

## Section-by-section breakdown

### Overview — Command Deck

The landing section. Eyebrow: **COMMAND DECK**.

Shows at a glance: gateway state + health chip, total pool count, ready instance count, active lease count, connected client count, governance posture. The **Claude Code Control** card shows whether the `mcos-control` plugin is registered for the active console user and provides a one-click toggle.

**Key routes:** `GET /api/health`, `GET /api/dashboard`, `GET /api/claude-plugin/status`.

---

### Gateway — MCP Gateway

Eyebrow: **MCP GATEWAY**.

Shows the `NativeHttpSysGatewayAdapter` binding: listen address, MCP path, state (`starting` / `running` / `stopped`), health (`healthy` / `degraded` / `unknown`). The tool surface count (`tools/list` result) is displayed when the gateway is healthy. Start and stop controls issue `POST /api/gateway/start` and `POST /api/gateway/stop`.

**Key routes:** `GET /api/health`, `GET /api/gateway/tools`.

---

### Pools — Managed Endpoint Pools

Eyebrow: **WORKERS**.

Card grid of all 32 managed pools (25 MCP server + 7 sub-agent). Each card shows:

| Field | Meaning |
|---|---|
| State chip | `Provisioning` / `Starting` / `Ready` / `Draining` / `Quarantined` / `Stopping` |
| Kind badge | `mcp-server` or `sub-agent` |
| Instances | Ready count / max |
| Active leases | Current in-flight lease count |
| Utilization | Percent — renders `unavailable` for `-1.0` |

Pool actions: **Add** (walks `ManagedEndpointPool` fields), **Scale**, **Drain**, **Remove**. Drain and Remove require confirmation. All pool mutations go through the privilege check + CLU gate before executing.

**Key routes:** `GET /api/pools`, `POST /api/pools`, `POST /api/pools/<id>/scale`, `POST /api/pools/<id>/drain`, `DELETE /api/pools/<id>`.

---

### Clients — Connected Clients (Telemetry)

Eyebrow: **PRESENCE**.

Heartbeat-driven roster from `/api/telemetry/clients`. Shows every client that has posted a heartbeat in the last 90 seconds. Per-client metrics (CPU%, RAM MB) are self-reported and may be `-1.0` (unavailable). The dashboard renders `-1.0` as the literal string `unavailable` — never as `0%` or `idle`. This is enforced by the `formatMetric()` helper in `app.js` (ADR-002 §9 honest telemetry contract).

**Key routes:** `GET /api/telemetry/clients`, `GET /api/telemetry/events`.

---

### LAN Identity — Operator Client Management

Eyebrow: **OPERATOR**.

ADR-001 operator surface for the LAN client roster. Shows every registered `LanClient` record. Per-client detail: privilege flag toggles, autonomous mode toggle, enable/disable, config bundle download, delete. All mutations require the operator surface (no `X-MCOS-Client-Id` header) or a client holding `canManageClients`.

**Key routes:** `GET /api/clients`, `POST /api/clients`, `POST /api/clients/<id>/privileges`, `GET /api/clients/<id>/config`.

---

### Governance — CLU

Eyebrow: **CLU**.

Three sub-panels:

1. **CLU posture** — `active` / `blocked` indicator from `/api/governance/profile`.
2. **Bundle downloads** — fetch and display the Windows / macOS / iOS governance bundles with checksum verification.
3. **Approval queue** — pending `requires_operator_approval` decisions. Operator approves or rejects from this panel.

**Key routes:** `GET /api/governance/profile`, `GET /api/governance/bundles/<platform>`, `GET /api/governance/decisions`, `POST /api/governance/decisions`.

---

### Onboarding

Eyebrow: **SETUP**.

Generates and displays the onboarding profile for a selected client type (`claude-code`, `codex`, `grok`, `chatgpt`, `generic`). Shows the gateway MCP URL, governance bundle URL, discovery URL, transport type, and trust model. Manual copy of each field stays first-class — the operator can hand-paste endpoints to a client machine without automation.

**Key routes:** `GET /api/onboarding/<type>`.

---

### Discovery

Eyebrow: **LAN DISCOVERY**.

Displays the live discovery document from `/.well-known/mcos.json`: gateway URL, onboarding URL, governance URL, DNS-SD service types, TXT record fields (`auth=none`, `trust=lan`, `clu=true`, `forsetti=true`). Useful for verifying what the LAN sees before debugging client connection issues.

**Key routes:** `GET /api/discovery`, `GET /.well-known/mcos.json`.

---

### Shared Fabric — Catalog

Eyebrow: **CATALOG**.

Operator inventory of registered backend endpoints — both MCP servers and sub-agents. This is the per-endpoint detail view (host, port, ID, kind, enabled state). It complements the Pools section, which shows pool-level lifecycle and scaling state. The fabric catalog predates the pools surface and is retained for backward compatibility and manual inspection.

**Key routes:** `GET /api/runtime/mcp-servers`, `GET /api/runtime/subagents`.

---

### Activity — Event Stream

Eyebrow: **STREAM**.

Live activity event ring (in-memory 512 events) plus SSE push. Events are categorized: `system` / `gateway` / `worker` / `client` / `discovery` / `governance`. Severity color coding follows the Tron palette: info = cyan, warn = magenta, error = magenta bright, critical = magenta with alert chip.

The SSE channel (`GET /api/events`) supports `Last-Event-ID` resume (v0.10.16+) so the browser dashboard reconnects after a network interruption without losing event history.

**Key routes:** `GET /api/activity`, `GET /api/events` (SSE).

---

### Exports — Artifacts

Eyebrow: **ARTIFACTS**.

Server-authored config bundles (the `LanClientConfigBundle` document), gateway profiles, and any operator-exported snapshots. Manual file download stays first-class — no push delivery is required. The export list comes from `/api/exports`.

**Key routes:** `GET /api/exports`.

---

## WinUI Shell vs browser dashboard

| Capability | WinUI Shell | Browser dashboard |
|---|---|---|
| RDP-friendly | Yes — native window, no browser needed | Requires a browser on the RDP session |
| LAN-peer access | No — runs on host only | Yes — any LAN browser at `http://HOST:7300/` |
| Priority for new features | Yes — operator directive | Secondary |
| PHASE-13 GPU surfaces | Planned (deferred) — Win2D sparklines, Tron grid HLSL | Canvas sparklines already ship |
| DiagnosticsSectionControl | Planned (PHASE-14 Slice C, deferred) | Planned (PHASE-14 Slice D, deferred) |
| Export via native FileSavePicker | Planned (PHASE-14 Slice C, deferred) | Blob-download (PHASE-14 Slice D, deferred) |

---

## Remote browser flow

A "Browser Dashboard (Remote)" Start Menu shortcut opens the browser dashboard URL pointing at the local machine's LAN IP so an operator on a different machine can copy the URL. For direct remote access from a LAN peer, navigate to `http://MCOS_HOST_IP:7300/` in any browser. See [Remote Client](Remote-Client) for firewall prerequisites.

---

## Surface ownership diagram

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart LR
    classDef accent fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef ext fill:#031827,stroke:#5AE8FF,color:#A8DCFF;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef gov fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;

    HOST[MCOS Host - Windows]:::accent

    subgraph OnHost[On-host access]
        SHELL[MasterControlShell.exe<br/>WinUI 3 - priority surface]:::pool
        BROWSER_L[localhost:7300<br/>Browser dashboard]:::pool
    end

    subgraph Remote[LAN-peer access]
        RDP[RDP session<br/>then WinUI Shell or localhost browser]:::gov
        BROWSER_R[http://HOST_IP:7300/<br/>LAN browser direct]:::ext
    end

    HOST --> OnHost
    HOST -->|firewall port 7300 open| Remote

    SHELL -->|REST + SSE port 7300| HOST
    BROWSER_L -->|REST + SSE port 7300| HOST
    RDP -->|RDP port 3389 then local| HOST
    BROWSER_R -->|REST + SSE port 7300| HOST
```

---

## Related pages

[Tron UI Theme](Tron-UI-Theme) · [Remote Client](Remote-Client) · [Architecture](Architecture) · [Worker Pools](Worker-Pools) · [Sub-Agents](Sub-Agents) · [Governance](Governance) · [Telemetry & Activity](Telemetry-and-Activity) · [Claude Code Plugin](Claude-Code-Plugin)
