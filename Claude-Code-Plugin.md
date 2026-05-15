# Claude Code Plugin

> **Type:** Reference + Runbook · **Audience:** Operators running Claude Code sessions against a live MCOS instance · **Version:** v0.11.0-alpha.1

![plugin](https://img.shields.io/badge/plugin-mcos--control%20v1.0.0-00f6ff?style=flat-square)
![commands](https://img.shields.io/badge/commands-12-5a00e8?style=flat-square)
![skills](https://img.shields.io/badge/skills-mcos--operations-1cf2c1?style=flat-square)
![bridge](https://img.shields.io/badge/mcos--bridge-stub%20only%20%28Slice%20B%20deferred%29-ff00d9?style=flat-square)

The `mcos-control` plugin gives a Claude Code session direct, real-time control of a running MCOS instance. It bundles 12 slash commands, 1 skill, 5 specialist agents, and an `mcos-bridge` MCP server stub that translates Claude Code tool calls to MCOS admin API HTTP requests.

The plugin ships installed in the MSI at `share\claude-plugins\mcos-control\`. Registration is a one-step post-install action.

---

## Component diagram

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart TB
    classDef accent fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef ext fill:#031827,stroke:#5AE8FF,color:#A8DCFF;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef gov fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;
    classDef store fill:#0a0a1a,stroke:#5a00e8,color:#d4c4ff;

    subgraph Plugin[mcos-control plugin  share/claude-plugins/mcos-control/]
        PJ[plugin.json manifest]:::accent

        subgraph CMD[12 slash commands]
            C1[/mcos:status]:::pool
            C2[/mcos:diagnose]:::pool
            C3[/mcos:pool-add]:::pool
            C4[/mcos:pool-drain]:::pool
            C5[/mcos:pool-scale]:::pool
            C6[/mcos:pool-remove]:::pool
            C7[/mcos:onboard]:::pool
            C8[/mcos:firewall-rules]:::pool
            C9[/mcos:backup]:::pool
            C10[/mcos:governance-approve]:::pool
            C11[/mcos:forsetti-import]:::pool
            C12[/mcos:activity]:::pool
        end

        subgraph AGENTS[5 specialist agents]
            A1[mcos-operator]:::gov
            A2[mcos-installer]:::gov
            A3[mcos-troubleshooter]:::gov
            A4[mcos-pool-architect]:::gov
            A5[mcos-governance-reviewer]:::gov
        end

        SK[skill: mcos-operations]:::store

        subgraph BRIDGE[mcos-bridge MCP server]
            BPY[server.py - stdlib Python stub]:::ext
            NOTE[PHASE-14 Slice B deferred<br/>6 diagnostics tools not yet wired]:::gov
        end
    end

    subgraph MCOS[MCOS Admin HTTP - port 7300]
        API[REST API routes]:::accent
    end

    Plugin -->|HTTP via mcos-bridge| MCOS
    BPY -.->|MCOS_BASE_URL env var| API
```

---

## Plugin manifest

Source: `.claude-plugin/mcos-control/plugin.json` (also installed to `share\claude-plugins\mcos-control\plugin.json`).

```json
{
  "name": "mcos-control",
  "version": "1.0.0",
  "mcpServers": {
    "mcos-bridge": {
      "command": "py",
      "args": ["-3", "${pluginDir}/mcp-servers/mcos-bridge/server.py"],
      "env": {}
    }
  },
  "agents": [
    "agents/mcos-operator.md",
    "agents/mcos-installer.md",
    "agents/mcos-troubleshooter.md",
    "agents/mcos-pool-architect.md",
    "agents/mcos-governance-reviewer.md"
  ],
  "commands": [
    "commands/status.md",     "commands/diagnose.md",
    "commands/pool-add.md",   "commands/pool-drain.md",
    "commands/pool-scale.md", "commands/pool-remove.md",
    "commands/onboard.md",    "commands/firewall-rules.md",
    "commands/backup.md",     "commands/governance-approve.md",
    "commands/forsetti-import.md", "commands/activity.md"
  ],
  "skills": ["skills/mcos-operations/SKILL.md"]
}
```

The `mcos-bridge` server reads two environment variables:

| Variable | Default | Purpose |
|---|---|---|
| `MCOS_BASE_URL` | `http://localhost:7300` | Base URL for the MCOS admin API |
| `MCOS_TIMEOUT` | `10.0` | HTTP timeout in seconds |

The bridge uses only Python stdlib (no pip dependencies) so it runs on any host with Python 3.9+.

---

## Registration

### Option A — GUI toggle (recommended)

Both surfaces expose a **Claude Code Control** card that calls `POST /api/claude-plugin/toggle`:

- **Browser dashboard:** Overview deck → Claude Code Control card → Connect Claude Code.
- **WinUI Shell:** Settings section → Claude Code Control card → Connect.

The runtime drops a directory junction at `%USERPROFILE%\.claude\plugins\mcos-control` pointing at `share\claude-plugins\mcos-control\`. When the service runs as SYSTEM, it recovers the interactive user's `USERPROFILE` via `WTSGetActiveConsoleSessionId` + `WTSQueryUserToken` + `CreateEnvironmentBlock` before writing the junction.

### Option B — `Register-McosControlPlugin.ps1`

```powershell
# Run from the MCOS install directory as the target user
.\Register-McosControlPlugin.ps1
```

Installed at the root of `C:\Program Files\Master Control Orchestration Server\`. Creates the same junction as the GUI toggle. Idempotent — safe to re-run.

### Verify registration

```powershell
# Check junction exists
ls "$env:USERPROFILE\.claude\plugins\mcos-control"

# Check runtime sees the registration
Invoke-RestMethod http://localhost:7300/api/claude-plugin/status
# registered: true, activeUserResolved: true
```

After registration, restart Claude Code. The `mcos:` command prefix and the `mcos-bridge` tools become available.

---

## Command reference

| Command | Argument hint | What it does |
|---|---|---|
| `/mcos:status` | — | Parallel health snapshot: service, gateway, pools, clients, governance posture |
| `/mcos:diagnose` | — | Full diagnostics sweep — hands off to `mcos-troubleshooter` |
| `/mcos:pool-add` | `[poolId] [kind]` | Guided pool registration via `mcos-pool-architect`; confirms diff before applying |
| `/mcos:pool-drain` | `[poolId]` | Drain a pool — confirms before sending; waits for lease count to reach zero |
| `/mcos:pool-scale` | `[poolId] [count]` | Scale a pool to N instances — confirms before applying |
| `/mcos:pool-remove` | `[poolId]` | Remove a pool — drain first, confirm before delete |
| `/mcos:onboard` | `[clientType]` | Generate and display an onboarding profile for the given client type |
| `/mcos:firewall-rules` | — | Inspect and optionally repair Windows Firewall rules for MCOS ports |
| `/mcos:backup` | `[path]` | Export config + log pointers to the given path |
| `/mcos:governance-approve` | — | Show pending governance decisions; approve or reject interactively |
| `/mcos:forsetti-import` | — | Import a Forsetti module or update module state |
| `/mcos:activity` | — | Show the recent activity event ring from `/api/activity` |

### Status output shape

```
MCOS STATUS · <instanceId>
─────────────────────────────────────────────────
Service           : ok
Gateway           : running · healthy · native
Advertised URL    : http://192.168.1.10:8080/mcp
Pools             : 32 pools · 48 ready · 3 active leases
Connected clients : 2
Governance        : active · 0 pending
─────────────────────────────────────────────────
```

---

## The `mcos-operations` skill

The `mcos-operations` skill (`skills/mcos-operations/SKILL.md`) is loaded automatically when the plugin is active. It defines:

- Hard rules (no auto-pass of `confirm:true` on destructive ops, honest `-1.0` sentinel rendering, no direct runtime-state bypass).
- Operator workflow runbooks: daily quick-look, "something is wrong", add a worker pool, apply a config change, onboard an AI client.
- The confirm-gate contract — `mcos_pool_drain`, `mcos_pool_remove`, `mcos_gateway_stop`, `mcos_governance_reject`, `mcos_client_disable`, and `mcos_forsetti_module_disable` all return `errorCode: CONFIRM_REQUIRED` unless `confirm: true` is explicitly passed by the operator.

---

## PHASE-14 Slice B — deferred diagnostics bridge tools

PHASE-14 Slice A shipped the `/api/diagnostics/*` HTTP routes in v0.11.0. PHASE-14 Slice B was planned to add six MCP bridge tools to the `mcos-bridge` server:

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart LR
    classDef accent fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef gov fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;

    subgraph SliceA[Slice A - SHIPPED v0.11.0]
        H1[GET /api/diagnostics/events]:::pool
        H2[GET /api/diagnostics/summary]:::pool
        H3[GET /api/diagnostics/self-test]:::pool
        H4[GET /api/diagnostics/export - markdown and json]:::pool
        H5[POST /api/diagnostics/clear - 501 stub]:::pool
    end

    subgraph SliceB[Slice B - DEFERRED to v0.11.x]
        T1[mcos_diagnostics_summary]:::gov
        T2[mcos_diagnostics_events]:::gov
        T3[mcos_diagnostics_self_test]:::gov
        T4[mcos_diagnostics_export_markdown]:::gov
        T5[mcos_diagnostics_export_json]:::gov
        T6[mcos_diagnostics_clear]:::gov
    end

    SliceA -.->|routes exist, tools not yet wired| SliceB
```

**Current state:** `server.py` is bundled but does not yet implement the six Slice B tool handlers. Calling any `mcos_diagnostics_*` tool from Claude Code returns a not-implemented response. The HTTP routes themselves are fully functional via `curl` or `Invoke-RestMethod`.

**Planned:** Slice B lands in a v0.11.x follow-up. Slices C (WinUI Shell `DiagnosticsSectionControl`), D (browser dashboard Diagnostics tab), and E (`SqliteDiagnosticsStore`) follow in subsequent iterations.

---

## Related pages

[Dashboard](Dashboard) · [Sub-Agents](Sub-Agents) · [Governance](Governance) · [Worker Pools](Worker-Pools) · [Privileges](Privileges) · [API Reference](API-Reference) · [Troubleshooting](Troubleshooting) · [Architecture](Architecture)
