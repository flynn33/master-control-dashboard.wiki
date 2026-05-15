# Sub-Agents

> **Type:** Reference · **Audience:** Operators managing worker pools, integration engineers routing work to specialized pools · **Version:** v0.11.0-alpha.1

![pools](https://img.shields.io/badge/sub--agent%20pools-7-00f6ff?style=flat-square)
![kind](https://img.shields.io/badge/EndpointPoolKind-sub--agent-5a00e8?style=flat-square)
![supervision](https://img.shields.io/badge/Job%20Object-yes-1cf2c1?style=flat-square)
![transport](https://img.shields.io/badge/transport-streamable__http%20%2F%20stdio-ff00d9?style=flat-square)

A **sub-agent** is a kind of managed endpoint pool. Sub-agent pools share the same lifecycle, supervision, lease routing, and autoscaling infrastructure as MCP server pools — they differ only in the `EndpointPoolKind` field (`sub-agent` vs `mcp-server`). MCOS seeds 7 named sub-agent pools at startup alongside the 25 baseline MCP server pools.

For the full pool model (lifecycle, lease routing, saturation, drain semantics, HTTP routes), see [Worker Pools](Worker-Pools).

---

## Sub-agent pool catalog

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
mindmap
  root((Sub-Agent Pools))
    sentinel
      Rule guard + activity tail
      Monitors governance posture
      Tails the activity event ring
    architect
      Phases + ADR drafting
      Design-phase reasoning
      Architecture decision records
    forge
      Pool templates + specialization registry
      Worker-pool design patterns
      Tool surface specialization
    scribe
      Release reports + version state
      CHANGELOG authoring
      Handoff note generation
    recon
      Dashboard + diagnostics + gateway tools
      Telemetry surface analysis
      Route and health inspection
    nexus
      Coordination + discovery + clients
      LAN client roster management
      Cross-pool coordination
    watchtower
      Health + activity monitoring
      Continuous pool health watch
      Alert escalation
```

---

## Pool definitions

| Pool ID | Display name | Primary role | Source |
|---|---|---|---|
| `sentinel` | Sentinel — rule guard + activity tail | Enforces governance rules; tails the activity ring for policy violations | Runtime seed |
| `architect` | Architect — phases + ADR drafting | Handles architecture-phase reasoning and ADR document drafting | Runtime seed |
| `forge` | Forge — pool templates + specialization registry | Manages pool design templates and tool-surface specialization records | Runtime seed |
| `scribe` | Scribe — release reports + version state | Authors release notes, CHANGELOG entries, and handoff packets | Runtime seed |
| `recon` | Recon — dashboard + diagnostics + gateway tools | Inspects the telemetry surface, diagnostics routes, and gateway health | Runtime seed |
| `nexus` | Nexus — coordination + discovery + clients | Manages LAN client roster; coordinates cross-pool discovery | Runtime seed |
| `watchtower` | Watchtower — health + activity monitoring | Continuous health surveillance across pools; escalates anomalies | Runtime seed |

All seven are seeded by `registerSubAgentPool` in `MasterControlRuntime.cpp` and appear in `/api/pools` with `kind=sub-agent`.

---

## How sub-agents differ from MCP server pools

| Dimension | MCP server pool | Sub-agent pool |
|---|---|---|
| `EndpointPoolKind` | `mcp-server` | `sub-agent` |
| Tool namespace | Exposed in `tools/list` to MCP clients | Routed via the lease router to the sub-agent process |
| Primary caller | External LAN AI clients | Operator workflows, Claude Code plugin, other MCOS surfaces |
| Catalog count | 25 baseline | 7 baseline |
| Supervision | `CreateProcessW` + Job Object | Same |
| Lease routing | Sticky + least-loaded | Same |
| Autoscaling | `scalePolicy.minInstances` / `maxInstances` | Same |
| Privileges | `canCreateMcpServers` / `canModifyMcpServers` / `canRemoveMcpServers` | `canCreateSubAgents` / `canModifySubAgents` / `canRemoveSubAgents` |

---

## Sub-agent dispatch flow

This shows how a client request resolves to a sub-agent pool via the lease router.

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart TD
    classDef accent fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef ext fill:#031827,stroke:#5AE8FF,color:#A8DCFF;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef gov fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;
    classDef store fill:#0a0a1a,stroke:#5a00e8,color:#d4c4ff;

    REQ[Incoming request - tool call or operator action]:::ext
    GW[MCP Gateway / Admin HTTP]:::accent
    PRIV{Privilege check passes?}:::accent
    GOV{CLU governance allows?}:::accent
    LR[Lease Router]:::accent
    CATALOG{Sub-agent pool exists and is Ready?}:::accent
    STICKY{Session-affinity hint?}:::store
    EXISTING[Route to existing instance]:::pool
    LEASTLOADED[Award lease to least-loaded Ready instance]:::pool
    SPAWN[Spawn new instance under Job Object]:::pool
    SAT[503 - pool saturated, retry-after]:::gov
    BRIDGE[stdio JSON-RPC bridge to sub-agent process]:::pool
    RESP[Response to caller]:::ext

    REQ --> GW
    GW --> PRIV
    PRIV -->|denied| GOV
    PRIV -->|granted| GOV
    GOV -->|block| SAT
    GOV -->|allow| LR
    LR --> CATALOG
    CATALOG -->|no pool or Quarantined| SAT
    CATALOG -->|pool Ready| STICKY
    STICKY -->|yes - instance still Ready| EXISTING
    STICKY -->|no or stale| LEASTLOADED
    LEASTLOADED -->|at maxInstances| SAT
    LEASTLOADED -->|below maxInstances| SPAWN
    EXISTING --> BRIDGE
    SPAWN --> BRIDGE
    BRIDGE --> RESP
```

---

## Telemetry deck — v0.10.x visual-dupe fix

Prior to v0.10.x, the Telemetry deck in both the WinUI Shell and the browser dashboard rendered sub-agent pools in two places simultaneously: once in the compact MCP grid and again in the bottom sub-agent section. This caused each sub-agent pool to appear twice on screen.

**Fix shipped in v0.10.x:** The compact MCP grid now filters by `kind=mcp-server` only. The bottom sub-agent grid filters by `kind=sub-agent` only. Each pool is rendered exactly once in the section that matches its kind. The two grids are now correctly isolated.

**Verification:** `GET /api/pools` returns each pool exactly once. The dashboard sections are populated by separate filtered passes over that array — the MCP section uses `pools.filter(p => p.kind === 'mcp-server')` and the sub-agent section uses `pools.filter(p => p.kind === 'sub-agent')`.

---

## Sub-agent utilization in the dashboard

Sub-agent pools without an active managed pool process report `utilizationPercent = -1.0` (ADR-002 §9 honest-unavailable sentinel). The dashboard renders this as:

> **no managed pool — register one to enable autoscale + utilization**

This is not an error state. It means the named pool slot (e.g. `sentinel`) exists in the seeded catalog but no worker binary is currently configured. Register a pool via `/api/pools` with `kind=sub-agent` and the matching `id` to activate it.

---

## Registering a custom sub-agent pool

```powershell
# Example: register a custom scribe-variant pool
$pool = @{
  id = "scribe-fast"
  displayName = "Scribe Fast — lightweight release notes"
  kind = "sub-agent"
  command = "C:\Tools\scribe-agent.exe"
  args = @("--mode", "fast")
  scalePolicy = @{
    minInstances = 1
    maxInstances = 3
    targetUtilizationPercent = 70
  }
} | ConvertTo-Json -Depth 5

Invoke-RestMethod -Method POST `
  -Uri "http://localhost:7300/api/pools" `
  -ContentType "application/json" `
  -Body $pool
```

Requires `canCreateSubAgents` privilege or `autonomousMode = true`.

---

## Related pages

[Worker Pools](Worker-Pools) · [Privileges](Privileges) · [Governance](Governance) · [Architecture](Architecture) · [Dashboard](Dashboard) · [Telemetry & Activity](Telemetry-and-Activity) · [Claude Code Plugin](Claude-Code-Plugin)
