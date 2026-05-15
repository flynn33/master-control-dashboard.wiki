# Client Config Bundle

> **Type:** Reference · **Audience:** Operators issuing bundles to LAN clients; client developers consuming the bundle schema. · **Version:** v0.11.0-alpha.1

The client config bundle is the onboarding document MCOS issues when an AI coding client needs to know how to reach the host's MCP gateway, what governance rules apply, and what onboarding profile to load. It is a server-authored JSON snapshot — derived state, not stored state.

Distinct from the live `/api/onboarding/<type>` fetch: that route generates a config snippet tailored to a specific AI client's native config format (e.g. `.mcp.json` for Claude Code). The config bundle is a platform-neutral record for operators to hand to any LAN client or automation layer.

---

## Bundle composition

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart LR
    classDef core fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef ext fill:#031827,stroke:#5AE8FF,color:#A8DCFF;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef gov fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;
    classDef store fill:#0a0a1a,stroke:#5a00e8,color:#d4c4ff;

    LAN[LanClient record]:::store
    RT[Runtime resolved mcosServer URL]:::core
    PRIV[Privilege snapshot]:::pool
    GOV[Governance pointers]:::gov
    FP[Host fingerprint]:::core
    CSUM[Bundle checksum SHA-256]:::core

    LAN --> BND
    RT --> BND
    PRIV --> BND
    GOV --> BND
    FP --> BND
    CSUM --> BND

    BND{{Config bundle JSON\nschemaVersion 1.0}}:::core

    BND -->|operator hands to| AG[AI Client Host]:::ext
```

Every field in the bundle is resolved at request time from live server state. There is no "last issued bundle" stored on disk — re-fetching always returns a fresh snapshot of the current `LanClient` record.

---

## Offline bundle vs live onboarding fetch

| Aspect | Config bundle | `/api/onboarding/<type>` |
|---|---|---|
| Format | Platform-neutral JSON record | Client-native snippet (e.g. `.mcp.json`, env block) |
| Primary audience | Operators + automation | End-user AI client setup wizard |
| Contains gateway URL | Yes (`gatewayUrl`) | Yes, embedded in the snippet |
| Contains host fingerprint | Yes | No |
| Contains governance pointer | Yes | Yes, as a URL |
| Contains checksum | Yes | No |
| Requires re-fetch after change | Yes — snapshot | Yes — snippet rebuilt on each request |
| Fetched by | Operator / admin surface | Client itself on first connect |

---

## Bundle fetch sequence

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
sequenceDiagram
    autonumber
    participant Op as Operator
    participant MCOS as MCOS :7300
    participant Disk as Operator disk
    participant Host as Client host

    Op->>MCOS: GET /api/clients/{id}/config
    MCOS->>MCOS: Resolve LanClient by id
    MCOS->>MCOS: Resolve mcosServer URL (no 0.0.0.0)
    MCOS->>MCOS: Snapshot privileges + autonomousMode
    MCOS->>MCOS: Compute SHA-256 checksum of payload
    MCOS-->>Op: 200 bundle JSON
    Op->>Disk: Save lan-client-{id}.json
    Op-)Host: Deliver via scp or share
    Host->>Host: Verify SHA-256 checksum
    Host->>MCOS: POST /api/client/heartbeat X-MCOS-Client-Id:{id}
    MCOS-->>Host: 200 privileges snapshot
    Host->>MCOS: POST :8080/mcp initialize
    MCOS-->>Host: 200 MCOS Native Gateway serverInfo
```

**Verification step (step 9):** the client computes `SHA-256` over the bundle JSON body and compares against `bundle.checksum`. A mismatch means the file was truncated or corrupted in transit.

---

## Bundle schema — schemaVersion 1.0

```json
{
  "schemaVersion": "1.0",
  "issuedAtUtc": "2026-05-15T12:00:00.000Z",
  "checksum": "sha256:<hex>",
  "mcosServer": "http://192.168.1.10:7300",
  "gatewayUrl": "http://192.168.1.10:8080/mcp",
  "hostFingerprint": {
    "instanceId": "mcos-jdaley-wks",
    "hostname": "jdaley-wks",
    "product": "MCOS",
    "version": "v0.11.0-alpha.1"
  },
  "clientId": "claude-code-jdaley-wks",
  "displayName": "Claude Code on Jdaley workstation",
  "clientType": "claude_code",
  "enabled": true,
  "identification": {
    "header": "X-MCOS-Client-Id",
    "value": "claude-code-jdaley-wks"
  },
  "privileges": {
    "canCreateMcpServers": true,
    "canModifyMcpServers": false,
    "canRemoveMcpServers": false,
    "canCreateSubAgents": true,
    "canModifySubAgents": false,
    "canRemoveSubAgents": false,
    "canManageClients": false,
    "canManageModules": false,
    "canChangeGovernancePolicy": false
  },
  "autonomousMode": false,
  "governance": {
    "authority": "CLU",
    "framework": "Forsetti Framework for Agentic Coding",
    "bundleUrl": "/api/governance/bundles/windows",
    "profileEndpoint": "/api/client/governance/profile",
    "decisionEndpoint": "/api/client/governance/decisions"
  },
  "onboardingUrl": "/api/onboarding/claude-code"
}
```

### Field reference

| Field | Type | Notes |
|---|---|---|
| `schemaVersion` | string | Pinned at `"1.0"`. Minor bumps add fields; major bumps indicate breaking change. |
| `issuedAtUtc` | ISO-8601 | Server-stamped at request time. Audit only — not a cache key. |
| `checksum` | string | `sha256:<64-char hex>` over the full JSON body. Client must verify before use. |
| `mcosServer` | URL | Admin surface. Never `0.0.0.0` — see resolver below. |
| `gatewayUrl` | URL | AI-client MCP gateway. `auth=none, trust=lan`. Points at in-process `NativeHttpSysGatewayAdapter`. |
| `hostFingerprint` | object | Host identity. `instanceId` is stable across restarts. |
| `clientId` | string | Stable slug chosen at client registration. |
| `enabled` | bool | Disabled clients receive 403 on all gated routes. |
| `identification` | object | Header name + value the client sends on operator-surface requests. |
| `privileges` | object | Nine boolean flags. Snapshot only — server is the source of truth. |
| `autonomousMode` | bool | When `true`, bypasses privilege check for `canCreateMcpServers` and `canCreateSubAgents`. |
| `governance` | object | CLU bundle + decision URLs. |
| `onboardingUrl` | string | Per-client-type native config snippet. |

---

## Server-side URL resolver

`mcosServer` and `gatewayUrl` never expose `0.0.0.0`, even when the service binds to wildcard.

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart TD
    classDef core fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef gov fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;

    Start([bind address]) --> W{== 0.0.0.0 ?}
    W -->|no| Use1[use bindAddress]:::pool
    W -->|yes| PA{preferredBindAddress set?}
    PA -->|yes| Use2[use preferredBindAddress]:::core
    PA -->|no| HN{hostname resolvable?}
    HN -->|yes| Use3[use hostname]:::core
    HN -->|no| LB[fall back to 127.0.0.1]:::gov
    Use1 --> OUT([http://X:port])
    Use2 --> OUT
    Use3 --> OUT
    LB --> OUT
```

Operators with LAN-routable hosts should set `preferredBindAddress` in `mcos.json` to the LAN IP, or ensure DNS resolves the hostname across the LAN.

---

## Re-issue triggers

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart LR
    classDef gov fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef core fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;

    P[Privilege flag toggled]:::gov --> R[Re-fetch + re-deliver]:::core
    A[autonomousMode toggled]:::gov --> R
    Net[Port or bind address changed]:::gov --> R
    Dis[Client disabled]:::gov --> R
    Rename[displayName updated]:::pool --> OPT[Optional — cosmetic only]:::pool
    GOV[CLU profile rewritten]:::pool --> LIVE[Served live at bundleUrl — no re-issue needed]:::pool
```

Bundles do not expire. Re-fetch is operator-driven after any of the warn-tier events above.

---

## Fetch commands

```powershell
# PowerShell — fetch and verify
$id = "claude-code-jdaley-wks"
$resp = Invoke-RestMethod "http://127.0.0.1:7300/api/clients/$id/config"
$resp | ConvertTo-Json -Depth 10 | Set-Content "lan-client-$id.json"
Write-Host "gatewayUrl: $($resp.gatewayUrl)"
Write-Host "checksum:   $($resp.checksum)"
```

```bash
# bash — fetch and save
curl -fsS http://127.0.0.1:7300/api/clients/claude-code-jdaley-wks/config \
  | tee lan-client-claude-code-jdaley-wks.json | python3 -c "
import json,sys; b=json.load(sys.stdin)
print('gatewayUrl:', b['gatewayUrl'])
print('checksum:  ', b['checksum'])
"
```

---

## Bundle invariants

- `checksum` is `sha256` over the full JSON response body exactly as served (before any client-side pretty-printing).
- `schemaVersion` strictly increments. Consumers MUST tolerate unknown fields (forward-compatible).
- `gatewayUrl` always points at the in-process `NativeHttpSysGatewayAdapter`. There is no external gateway binary.
- Bundle issue is idempotent — re-fetching returns a fresh `issuedAtUtc` and recomputed `checksum` but otherwise the same content for an unchanged record.
- Bundles are not signed in v0.11.0-alpha.1. The trusted-LAN posture does not require it; a future hardening track can add detached signatures without changing the schema.

---

## Related pages

[Onboarding](Onboarding) · [LAN Discovery](LAN-Discovery) · [CLU Governance](CLU-Governance) · [Architecture Decisions](Architecture-Decisions) · [ADR-001](ADR-001-lan-client-control-plane) · [Windows Firewall LAN Mode](Windows-Firewall-LAN-Mode) · [API Reference](API-Reference)
