# LAN Clients

> **Type:** Reference · **Audience:** Operators managing AI client identity and privileges on the LAN · **Version:** v0.11.0-alpha.1

A **LAN client** is a server-side record representing one external AI agent that connects to MCOS over the trusted LAN. The record tracks identity, privileges, enabled/disabled state, and last-seen timestamps. Identity is by `id` alone — the LAN is trusted, no tokens or shared secrets are exchanged. App-layer authentication is intentionally deferred to the retail build.

A client record is **created automatically** the first time an agent makes an MCP request through the gateway carrying an `X-MCOS-Client-Id` header. The operator then controls the record: enabling, disabling, adjusting privileges, or removing it.

---

## Client data model

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
classDiagram
    class Client {
        +string id
        +string name
        +string clientType
        +bool enabled
        +LanClientPrivileges privileges
        +string firstSeenUtc
        +string lastSeenUtc
        +string disabledAtUtc
    }

    class LanClientPrivileges {
        +bool canCreateMcpServers
        +bool canModifyMcpServers
        +bool canRemoveMcpServers
        +bool canCreateSubAgents
        +bool canModifySubAgents
        +bool canRemoveSubAgents
        +bool canManageClients
        +bool canManageModules
        +bool canChangeGovernancePolicy
    }

    Client *-- LanClientPrivileges : embedded
```

| Field | Notes |
| --- | --- |
| `id` | Operator-defined slug, lower-case normalized. Also the `X-MCOS-Client-Id` header value. |
| `name` | Human-readable display label |
| `clientType` | Free-form tag: `claude-code`, `codex`, `grok`, or any string |
| `enabled` | When `false`, the gateway rejects the client's header with HTTP 403 |
| `privileges` | Nine boolean capability flags — all default to `false` on auto-registration |
| `lastSeenUtc` | Updated on every authenticated request or heartbeat |
| `firstSeenUtc` | Set when the record is first created |
| `disabledAtUtc` | Set by `POST /api/clients/{id}/disable`; cleared on re-enable |

---

## Client lifecycle

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
stateDiagram-v2
    direction LR
    [*] --> AutoRegistered : First MCP request with X-MCOS-Client-Id\n(auto-registration, enabled=true, all privileges=false)
    AutoRegistered --> Privileged : POST /api/clients/id/privileges\n(operator grants flags)
    Privileged --> AutoRegistered : POST /api/clients/id/privileges\n(all flags revoked)
    AutoRegistered --> Disabled : POST /api/clients/id/disable
    Privileged --> Disabled : POST /api/clients/id/disable
    Disabled --> AutoRegistered : POST /api/clients/id/enable
    Disabled --> Removed : DELETE /api/clients/id
    AutoRegistered --> Removed : DELETE /api/clients/id
    Privileged --> Removed : DELETE /api/clients/id
    Removed --> [*]
```

| State | `enabled` | Effect on requests |
| --- | --- | --- |
| `AutoRegistered` | `true` | Requests proceed with default (read-only) privileges |
| `Privileged` | `true` | Requests proceed with operator-granted privilege flags |
| `Disabled` | `false` | `X-MCOS-Client-Id` header rejected with HTTP 403 before handler runs |
| `Removed` | record gone | Header falls through to operator-fallback context (full privileges) |

> **Warning:** Removing a client record is not the same as disabling it. A removed `id` is unknown to the roster and falls through to operator-fallback with full privileges. Use **disable**, not delete, when revoking access.

---

## First connect — how a client appears

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
sequenceDiagram
    autonumber
    participant Agent as AI agent (LAN)
    participant GW as MCP Gateway :8080
    participant MCOS as MCOS admin :7300
    participant Op as Operator

    Agent->>GW: POST /mcp  tools/list\n(no X-MCOS-Client-Id yet)
    GW-->>Agent: tool list (operator-fallback context)

    note over Agent: Agent onboards via /api/onboarding/{type}\nand gets its assigned clientId.

    Agent->>GW: POST /mcp  tools/call\nX-MCOS-Client-Id: claude-code-jd-wks
    GW->>MCOS: resolve clientId
    MCOS->>MCOS: id unknown -- auto-register\n(enabled=true, all privileges=false)
    GW-->>Agent: tool result

    Op->>MCOS: GET /api/clients
    MCOS-->>Op: [..., {id: claude-code-jd-wks, enabled: true, privileges: all false}]

    Op->>MCOS: POST /api/clients/claude-code-jd-wks/privileges\n{canCreateMcpServers: true}
    MCOS-->>Op: 200 privileges updated

    Agent->>MCOS: POST /api/runtime/mcp-servers\nX-MCOS-Client-Id: claude-code-jd-wks
    MCOS->>MCOS: privilege check: canCreateMcpServers=true -- allow
    MCOS-->>Agent: 200 created
```

---

## API route catalog

All routes are on the admin listener (`:7300`).

| Method | Route | Purpose |
| --- | --- | --- |
| `GET` | `/api/clients` | List all client records |
| `GET` | `/api/clients/{id}` | Single client lookup |
| `POST` | `/api/clients` | Manually register or update a client record |
| `POST` | `/api/clients/{id}/privileges` | Replace the full privilege struct (POST replaces; omitted flags default to `false`) |
| `POST` | `/api/clients/{id}/enable` | Re-enable a disabled client |
| `POST` | `/api/clients/{id}/disable` | Soft-disable (preserves record, sets `disabledAtUtc`) |
| `DELETE` | `/api/clients/{id}` | Remove the client record entirely |

> **Note (v0.10.20):** `POST /api/clients/{id}/privileges` and `POST /api/clients` support the `droppedKeys` diagnostic. If the request body contains unknown top-level keys, the response includes an additive `droppedKeys` array listing them. The update still proceeds for the known fields — this is informational only.

---

## Privilege flags

`POST /api/clients/{id}/privileges` **replaces** the entire privilege struct atomically. Fields you omit default to `false`.

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart LR
    classDef core fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef gov fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;

    Req[Privileged request\nX-MCOS-Client-Id]:::core
    PrivGate{Privilege gate\nclientId resolved?}:::core
    P1[canCreateMcpServers\ncanModifyMcpServers\ncanRemoveMcpServers]:::pool
    P2[canCreateSubAgents\ncanModifySubAgents\ncanRemoveSubAgents]:::pool
    P3[canManageClients\ncanManageModules\ncanChangeGovernancePolicy]:::gov
    CLU[CLU enforcement\nlayered above privilege gate]:::gov
    Allow[Handler proceeds]:::pool
    Deny[HTTP 403]:::gov

    Req --> PrivGate
    PrivGate -->|enabled=false| Deny
    PrivGate -->|flag=false| Deny
    PrivGate -->|flag=true| P1
    PrivGate -->|flag=true| P2
    PrivGate -->|flag=true| P3
    P1 --> CLU
    P2 --> CLU
    P3 --> CLU
    CLU --> Allow
```

| Flag | What it gates |
| --- | --- |
| `canCreateMcpServers` | `POST /api/runtime/mcp-servers` |
| `canModifyMcpServers` | PATCH/PUT on existing MCP server entries |
| `canRemoveMcpServers` | `DELETE /api/runtime/mcp-servers/{id}` |
| `canCreateSubAgents` | `POST /api/runtime/sub-agents` |
| `canModifySubAgents` | Modify sub-agent definitions |
| `canRemoveSubAgents` | Remove sub-agent definitions |
| `canManageClients` | All `/api/clients` mutation routes |
| `canManageModules` | Module-level management routes |
| `canChangeGovernancePolicy` | Governance bundle and policy mutation |

All mutation routes additionally pass through CLU enforcement after the privilege gate. See [Governance](Governance).

---

## Operator workflows

### List all clients

```powershell
Invoke-RestMethod http://localhost:7300/api/clients |
  Format-Table id, name, enabled, lastSeenUtc -AutoSize
```

### Manually pre-register a client

Auto-registration happens on first MCP request, but you can pre-register before the client connects:

```powershell
$body = @{
  id         = 'claude-code-jd-wks'
  name       = 'Claude Code on JD workstation'
  clientType = 'claude-code'
} | ConvertTo-Json
Invoke-RestMethod -Method POST -Uri http://localhost:7300/api/clients `
  -Body $body -ContentType 'application/json'
```

### Grant privileges (safe partial update)

`POST /api/clients/{id}/privileges` replaces the full struct. To avoid clobbering existing flags, read-mutate-post:

```powershell
$c = Invoke-RestMethod "http://localhost:7300/api/clients/claude-code-jd-wks"
$c.privileges.canCreateMcpServers = $true
$c.privileges.canModifyMcpServers = $true
Invoke-RestMethod -Method POST `
  -Uri "http://localhost:7300/api/clients/claude-code-jd-wks/privileges" `
  -Body ($c.privileges | ConvertTo-Json) -ContentType 'application/json'
```

### Disable and re-enable

```powershell
# Soft-disable — record preserved, header returns 403
Invoke-RestMethod -Method POST http://localhost:7300/api/clients/claude-code-jd-wks/disable

# Re-enable
Invoke-RestMethod -Method POST http://localhost:7300/api/clients/claude-code-jd-wks/enable
```

### Remove (last resort)

```powershell
# Record is gone — id falls through to operator-fallback with full privileges
Invoke-RestMethod -Method DELETE http://localhost:7300/api/clients/claude-code-jd-wks
```

---

## `lastSeenUtc` and heartbeat

Any request carrying a recognized, enabled `X-MCOS-Client-Id` updates `lastSeenUtc` in memory. The value is flushed to `mcos.config.json` only when the client record is otherwise mutated (privilege change, enable/disable). Idle agents that want to remain on the live roster without making a substantive request should use the heartbeat endpoint:

```powershell
Invoke-RestMethod -Method POST http://localhost:7300/api/telemetry/heartbeat `
  -Headers @{ 'X-MCOS-Client-Id' = 'claude-code-jd-wks' }
```

Response includes `isOperatorFallback: true` if the `id` was not recognized — a useful drift-detection signal after operator changes.

---

## Activity attribution

Every client lifecycle event emits an activity record to the event stream (`GET /api/events` SSE or `GET /api/diagnostics/events`):

| Event kind | Trigger |
| --- | --- |
| `lan-client-registered` | Auto-registration on first request, or manual `POST /api/clients` |
| `lan-client-updated` | Subsequent upsert via `POST /api/clients` |
| `lan-client-privileges-changed` | `POST /api/clients/{id}/privileges` |
| `lan-client-enabled` | `POST /api/clients/{id}/enable` |
| `lan-client-disabled` | `POST /api/clients/{id}/disable` |
| `lan-client-removed` | `DELETE /api/clients/{id}` |

---

## v0.10.17 `droppedKeys` diagnostic

`POST /api/clients` and `POST /api/clients/{id}/privileges` emit a `droppedKeys` array when the request body contains unknown top-level keys. The update proceeds for known fields — the diagnostic is additive and informational.

```json
{
  "succeeded": true,
  "droppedKeys": ["legacyField", "typoedFlag"]
}
```

This catches operator typos and stale config-file fields from older MCOS versions. The `droppedKeys` pattern is also present on `POST /api/pools` and `POST /api/telemetry/heartbeat`.

---

## Common questions

**Q: What is the difference between disabling and removing?**

| Action | Record | Header behavior | Reversible |
| --- | --- | --- | --- |
| Disable | Preserved | HTTP 403 | Yes — `enable` restores it |
| Remove | Gone | Falls through to operator-fallback (full privileges) | No |

Disable is almost always the right choice. Remove only when the `id` will never be reused and you need the roster clean.

**Q: Can two agents share a `clientId`?**

Operationally yes, but both identify as the same actor. The activity stream cannot distinguish them, and disabling the shared `id` disables both. Use one `id` per agent.

**Q: What happens if `X-MCOS-Client-Id` is missing?**

The request runs under operator-fallback context: all privileges granted, no attribution. This is correct for browser dashboard use and `curl` from the MCOS host. From a remote AI agent it means every request is unattributed — ensure agents always send the header when attribution and privilege scoping are required.

---

## Related pages

[Onboarding](Onboarding) · [Privileges](Privileges) · [Client-Config-Bundle](Client-Config-Bundle) · [Governance](Governance) · [ADR-001-lan-client-control-plane](ADR-001-lan-client-control-plane) · [Telemetry-and-Activity](Telemetry-and-Activity) · [API-Reference](API-Reference) · [Troubleshooting](Troubleshooting)
