# Privileges

> **Type:** Reference · **Audience:** Operators managing client capabilities, integration engineers consuming the client API · **Version:** v0.11.0-alpha.1

![flags](https://img.shields.io/badge/flags-9-00f6ff?style=flat-square)
![default](https://img.shields.io/badge/default-all--false%20%28read--only%29-5a00e8?style=flat-square)
![enforcement](https://img.shields.io/badge/enforcement-403%20on%20missing%20flag-ff00d9?style=flat-square)
![source](https://img.shields.io/badge/source-include%2FMasterControl%2FLanClient.h-1cf2c1?style=flat-square)

Privileges are nine flat boolean flags on a `LanClient` record. They control which mutations a LAN AI client may perform on the shared MCP and sub-agent fabric and on MCOS administrative state. **Catalog use is never gated** — any registered LAN client can list and invoke every MCP server and sub-agent in the catalog. The flags govern only creation, modification, removal, and three administrative capabilities.

New clients default to **all false** (read-only) until an operator explicitly grants a flag.

---

## The privilege matrix

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart LR
    classDef accent fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef gov fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;
    classDef store fill:#0a0a1a,stroke:#5a00e8,color:#d4c4ff;

    subgraph MCP[MCP Server flags]
        C1[canCreateMcpServers]:::pool
        C2[canModifyMcpServers]:::pool
        C3[canRemoveMcpServers]:::pool
    end

    subgraph SA[Sub-Agent flags]
        C4[canCreateSubAgents]:::pool
        C5[canModifySubAgents]:::pool
        C6[canRemoveSubAgents]:::pool
    end

    subgraph Admin[Administrative flags]
        C7[canManageClients]:::gov
        C8[canManageModules]:::store
        C9[canChangeGovernancePolicy]:::gov
    end

    Client((LAN AI Client)):::accent --> MCP
    Client --> SA
    Client --> Admin
```

---

## Flag definitions

| Flag | Default | Gates |
|---|---|---|
| `canCreateMcpServers` | `false` | `POST /api/runtime/mcp-servers` (new server) |
| `canModifyMcpServers` | `false` | `POST /api/runtime/mcp-servers` (existing server update) |
| `canRemoveMcpServers` | `false` | `POST /api/runtime/mcp-servers/remove` |
| `canCreateSubAgents` | `false` | `POST /api/runtime/subagents` (new sub-agent) |
| `canModifySubAgents` | `false` | `POST /api/runtime/subagents` (existing update), sub-agent group create/remove |
| `canRemoveSubAgents` | `false` | `POST /api/runtime/subagents/remove` |
| `canManageClients` | `false` | `POST /api/clients`, enable/disable, privileges, autonomous-mode, `DELETE /api/clients/<id>` |
| `canManageModules` | `false` | `POST /api/forsetti/modules/state` |
| `canChangeGovernancePolicy` | `false` | Reserved — governance profile edit (no public route in v0.11.0-alpha.1) |

> **Autonomous mode** (`LanClient::autonomousMode`) is a separate axis. When `true`, a client may create MCP servers and sub-agents without holding `canCreateMcpServers` / `canCreateSubAgents`. It does not widen modify, remove, or administrative flags.

---

## Privilege check decision tree

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart TD
    classDef accent fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef gov fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;
    classDef store fill:#0a0a1a,stroke:#5a00e8,color:#d4c4ff;

    REQ[Incoming request with X-MCOS-Client-Id header]:::accent
    LOOKUP{Client found in roster?}:::accent
    ENABLED{Client enabled?}:::accent
    READONLY{Read-only route?}:::accent
    FLAGCHECK{Required privilege flag true?}:::accent
    AUTOMODE{autonomousMode true AND action is create?}:::pool
    GOVCHECK{CLU governance allows?}:::pool
    ALLOW[Proceed - route handler executes]:::pool
    DENY403[403 Forbidden - missing privilege name in body]:::gov
    DENY403B[403 Forbidden - disabled client]:::gov
    DENY404[404 - client not found]:::store

    REQ --> LOOKUP
    LOOKUP -->|not found| DENY404
    LOOKUP -->|found| ENABLED
    ENABLED -->|false| DENY403B
    ENABLED -->|true| READONLY
    READONLY -->|yes - GET catalog/telemetry/etc| ALLOW
    READONLY -->|no - mutation| FLAGCHECK
    FLAGCHECK -->|true| GOVCHECK
    FLAGCHECK -->|false| AUTOMODE
    AUTOMODE -->|yes| GOVCHECK
    AUTOMODE -->|no| DENY403
    GOVCHECK -->|allow| ALLOW
    GOVCHECK -->|block| DENY403
    GOVCHECK -->|requires_operator_approval| ALLOW
```

When a privilege check fails, the route returns HTTP 403 with:

```json
{
  "succeeded": false,
  "errorMessage": "Client does not have the canModifyMcpServers privilege."
}
```

---

## Route reference

### GET /api/clients/`<id>`/privileges

Returns the `LanClientPrivileges` object for the identified client.

```json
{
  "canCreateMcpServers": false,
  "canModifyMcpServers": true,
  "canRemoveMcpServers": false,
  "canCreateSubAgents": false,
  "canModifySubAgents": false,
  "canRemoveSubAgents": false,
  "canManageClients": false,
  "canManageModules": false,
  "canChangeGovernancePolicy": false
}
```

Requires the calling client to hold `canManageClients`, or for the request to come from the operator-trusted surface (no `X-MCOS-Client-Id` header = operator fallback context with full access).

### POST /api/clients/`<id>`/privileges

Replaces the privilege set for the identified client. The full nine-flag object must be submitted; omitted flags default to `false`.

```json
{
  "canCreateMcpServers": true,
  "canModifyMcpServers": true,
  "canRemoveMcpServers": false,
  "canCreateSubAgents": false,
  "canModifySubAgents": false,
  "canRemoveSubAgents": false,
  "canManageClients": false,
  "canManageModules": false,
  "canChangeGovernancePolicy": false
}
```

#### v0.10.20 dropped-key diagnostic

As of v0.10.20, an unknown top-level key in the POST body produces an additive `droppedKeys` array in the response without rejecting the request:

```json
{
  "succeeded": true,
  "droppedKeys": ["canDoEverything"]
}
```

This uses `collectDroppedTopLevelKeys` from `include/MasterControl/JsonStrictness.h`. See [API Reference](API-Reference) for the full dropped-key contract.

---

## Granting privileges from the browser dashboard

**Browser dashboard:** LAN Identity section → select a client → Privileges card → toggle flags → Save.

**WinUI Shell:** LAN Identity deck → client detail → Privileges panel.

**Direct API (operator surface — no client auth header):**

```powershell
Invoke-RestMethod -Method POST `
  -Uri "http://localhost:7300/api/clients/my-claude-client/privileges" `
  -ContentType "application/json" `
  -Body '{"canCreateMcpServers":true,"canModifyMcpServers":true,"canRemoveMcpServers":false,"canCreateSubAgents":false,"canModifySubAgents":false,"canRemoveSubAgents":false,"canManageClients":false,"canManageModules":false,"canChangeGovernancePolicy":false}'
```

---

## Privilege and autonomous mode interaction

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart LR
    classDef accent fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef gov fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;

    CREATE_MCP[Create MCP server]:::gov
    CREATE_SA[Create sub-agent]:::gov
    MODIFY[Modify any endpoint]:::gov
    REMOVE[Remove any endpoint]:::gov
    MANAGE_C[Manage clients]:::gov
    MANAGE_M[Manage modules]:::gov
    CHANGE_G[Change governance policy]:::gov

    FLAG1[canCreateMcpServers OR autonomousMode]:::pool
    FLAG2[canCreateSubAgents OR autonomousMode]:::pool
    FLAG3[canModifyMcpServers / canModifySubAgents]:::accent
    FLAG4[canRemoveMcpServers / canRemoveSubAgents]:::accent
    FLAG5[canManageClients]:::accent
    FLAG6[canManageModules]:::accent
    FLAG7[canChangeGovernancePolicy]:::accent

    CREATE_MCP --> FLAG1
    CREATE_SA --> FLAG2
    MODIFY --> FLAG3
    REMOVE --> FLAG4
    MANAGE_C --> FLAG5
    MANAGE_M --> FLAG6
    CHANGE_G --> FLAG7
```

---

## Related pages

[Governance](Governance) · [CLU Governance](CLU-Governance) · [Onboarding](Onboarding) · [Worker Pools](Worker-Pools) · [Sub-Agents](Sub-Agents) · [API Reference](API-Reference) · [Troubleshooting](Troubleshooting)
