# Governance

> **Type:** Reference · **Audience:** Operators, integration engineers, anyone consuming or enforcing CLU/Forsetti governance · **Version:** v0.11.0-alpha.1

![authority](https://img.shields.io/badge/authority-CLU-00f6ff?style=flat-square)
![framework](https://img.shields.io/badge/framework-Forsetti-5a00e8?style=flat-square)
![outcomes](https://img.shields.io/badge/outcomes-Allow%20%7C%20Block%20%7C%20RequiresApproval-1cf2c1?style=flat-square)
![platforms](https://img.shields.io/badge/bundles-Windows%20%E2%80%A2%20macOS%20%E2%80%A2%20iOS-ff00d9?style=flat-square)

The **Command Logic Unit (CLU)** is the runtime governance authority for MCOS. Every privileged mutation — adding a pool, changing configuration, modifying a client record — passes through CLU's `enforceAction` and resolves to one of three outcomes before the route handler applies it. CLU distributes Forsetti-aligned governance bundles to LAN AI clients and evaluates decisions. It is not an authentication system.

---

## How CLU and Forsetti relate

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart TB
    classDef accent fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef ext fill:#031827,stroke:#5AE8FF,color:#A8DCFF;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef gov fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;
    classDef store fill:#0a0a1a,stroke:#5a00e8,color:#d4c4ff;

    subgraph Forsetti[Forsetti Framework - vendored]
        FM[ForsettiManifests<br/>Policies + Agents + Contracts<br/>Schemas + Standards]:::store
        FAE[Forsetti Agentic Edition<br/>share/Forsetti-Agentic-Edition/]:::store
    end

    subgraph CLU[Command Logic Unit]
        GBS[GovernanceBundleService<br/>composes per-platform bundles]:::accent
        GDS[Decisions service<br/>enforceAction]:::accent
        GPS[Profile summary<br/>profileSummary]:::accent
    end

    subgraph Routes[Admin HTTP - port 7300]
        R1[GET /api/governance/bundles/windows]:::gov
        R2[GET /api/governance/bundles/macos]:::gov
        R3[GET /api/governance/bundles/ios]:::gov
        R4[GET /api/governance/decisions]:::gov
        R5[POST /api/governance/decisions]:::gov
        R6[GET /api/governance/profile]:::gov
        R7[GET /api/governance/agentic-edition/manifest]:::gov
    end

    Forsetti --> CLU
    CLU --> Routes
```

**Key distinction:** Forsetti is the *framework* — it defines policies, agents, contracts, schemas, and standards. CLU is the *runtime distributor* — it packages that material into versioned, checksummed bundles per platform and evaluates actions against it.

---

## Governance request flow

This is the complete path from an AI client request to bundle delivery and optional callback.

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
sequenceDiagram
    participant C as LAN AI Client
    participant OB as Onboarding Profile
    participant GW as Admin HTTP port 7300
    participant CLU as GovernanceBundleService
    participant FS as Forsetti Manifests
    participant Q as Operator Decision Queue

    C->>OB: GET /api/onboarding/claude-code
    OB-->>C: profile with governanceBundleUrl
    Note over C,OB: profile.governanceBundleUrl = .../bundles/windows

    C->>GW: GET /api/governance/bundles/windows
    GW->>CLU: bundleFor("windows")
    CLU->>FS: load governance-profile.json + forsetti instructions
    CLU-->>GW: GovernanceBundle (manifest + checksum + version)
    GW-->>C: 200 JSON bundle

    C->>GW: POST /api/governance/decisions
    Note right of C: GovernanceEnforcementRequest body
    GW->>CLU: enforceAction(request)
    CLU-->>GW: GovernanceEnforcementDecision

    alt Allow
        GW-->>C: 200 allowed decision
    else Block
        GW-->>C: 200 blocked decision
    else RequiresOperatorApproval
        GW->>Q: queue for operator review
        GW-->>C: 200 deferred decision
        Q-->>GW: operator approves/rejects via dashboard
    end
```

---

## Bundle delivery contract

A `GovernanceBundle` is a self-describing JSON document. Every field is machine-readable. Clients must validate the checksum before acting on bundle contents.

| Field | Type | Description |
|---|---|---|
| `platform` | string | `windows`, `macos`, or `ios` |
| `version` | string | Semver of the governance snapshot (e.g. `1.0.0`) |
| `checksum` | string | SHA-256 hex digest over canonical content (excludes `checksum` + `timestamp`) |
| `timestamp` | string | ISO-8601 UTC generation time |
| `rules` | array of string | Human-readable governance directives |
| `machineRules` | object | Machine-readable policy keys (action → outcome hints) |
| `forsettiFrameworkVersion` | string | Vendored Forsetti version string |
| `forsettiInstructionsUrl` | string | URL to fetch the full Forsetti instructions document |
| `cluProfileUrl` | string | Back-reference to `/api/governance/profile` |
| `decisionsUrl` | string | Back-reference to `/api/governance/decisions` |

### Checksum verification

```bash
# Fetch the bundle
curl -s http://MCOS_HOST:7300/api/governance/bundles/windows -o bundle.json

# Extract checksum from bundle
EXPECTED=$(jq -r '.checksum' bundle.json)

# Recompute over canonical fields (strip checksum + timestamp, sort keys)
jq 'del(.checksum, .timestamp)' bundle.json | jq -cS . | sha256sum
```

The SHA-256 is computed over a canonical JSON representation with `checksum` and `timestamp` fields excluded and keys in deterministic order.

---

## Route reference

| Route | Method | Description |
|---|---|---|
| `/api/governance/bundles` | GET | List supported platforms (`["windows","macos","ios"]`) |
| `/api/governance/bundles/windows` | GET | Windows Forsetti governance bundle |
| `/api/governance/bundles/macos` | GET | macOS Forsetti governance bundle |
| `/api/governance/bundles/ios` | GET | iOS Forsetti governance bundle |
| `/api/governance/bundles/<unknown>` | GET | 404 — unknown platform rejected at the route layer |
| `/api/governance/decisions` | GET | Contract documentation (action enum, outcome enum, request shape) |
| `/api/governance/decisions` | POST | Evaluate a `GovernanceEnforcementRequest` through CLU |
| `/api/governance/profile` | GET | Summary of CLU posture (version, platform count, rule count) |
| `/api/governance/agentic-edition/manifest` | GET | Forsetti Agentic Edition document manifest (catalog by type) |
| `/api/governance/agentic-edition/document/<rel-path>` | GET | Fetch individual Forsetti document by relative path |

> **Platform validation** was added in v0.9.35. Before that, unknown platform keys silently returned the Windows bundle. Now `/api/governance/bundles/freebsd` returns 404 with a clear error.

---

## Decision endpoint

`POST /api/governance/decisions` accepts a `GovernanceEnforcementRequest` and returns a `GovernanceEnforcementDecision`.

### Request shape

```json
{
  "action": "pool_add",
  "actor": "claude-code-client-abc123",
  "context": {
    "poolId": "my-new-sqlite-pool",
    "kind": "mcp-server"
  }
}
```

### Response shape

```json
{
  "action": "pool_add",
  "outcome": "allow",
  "reason": "Action is within CLU governance scope for this actor.",
  "requiresOperatorApproval": false
}
```

### Outcome values

| Outcome | Meaning |
|---|---|
| `allow` | CLU permits the action; route handler proceeds |
| `block` | CLU denies; route returns 403 |
| `requires_operator_approval` | Queued to the operator decision queue; action deferred |

### Action enum (partial — GET /api/governance/decisions for full list)

`pool_add`, `pool_remove`, `pool_scale`, `pool_drain`, `client_register`, `client_remove`, `remote_install`, `config_change`, `governance_bundle_request`, `mcp_server_add`, `sub_agent_add`, `privilege_grant`, `privilege_revoke`, `autonomous_mode_enable`, `autonomous_mode_disable`

---

## Operator decision queue

When CLU resolves an action to `requires_operator_approval`, the request is held in an in-memory queue. The operator approves or rejects from either surface.

**Browser dashboard:** Governance section → Approval queue card.

**WinUI Shell:** Governance deck → Pending decisions.

**API:** No direct approval route is exposed in v0.11.0-alpha.1; approvals flow through the dashboard surfaces. The decision queue is advisory — requests are not automatically retried after approval.

---

## Forsetti manifest compliance

The `scripts\check-mastercontrol-forsetti.ps1` script validates that MCOS module boundaries are intact and that the vendored Forsetti framework code has not been modified. This runs as a release-gate check before every version tag.

Forsetti Agentic Edition documents live at:

```
C:\Program Files\Master Control Orchestration Server\share\Forsetti-Agentic-Edition\
```

The runtime exposes a manifest and per-document fetch surface (`/api/governance/agentic-edition/manifest` and `/api/governance/agentic-edition/document/<rel-path>`). Path traversal (any `..` or backslash in the relative path) is rejected with 400.

---

## Governance in DNS-SD TXT records

When MCOS advertises itself on the LAN via DNS-SD, it includes these governance-relevant TXT fields:

```
clu=true
forsetti=true
governance_path=/api/governance/bundles
```

LAN clients that do DNS-SD discovery can bootstrap their governance bundle URL from the TXT records without a prior onboarding call.

---

## Related pages

[CLU Governance](CLU-Governance) · [Privileges](Privileges) · [Architecture](Architecture) · [API Reference](API-Reference) · [Onboarding](Onboarding) · [LAN Discovery](LAN-Discovery) · [Worker Pools](Worker-Pools) · [Versions](Versions)
