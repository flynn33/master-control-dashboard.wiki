# CLU Governance

> **Type:** Reference + Runbook · **Audience:** LAN AI clients, integration engineers, operators verifying bundle integrity · **Version:** v0.11.0-alpha.1

![authority](https://img.shields.io/badge/authority-CLU-00f6ff?style=flat-square)
![platforms](https://img.shields.io/badge/platforms-Windows%20%E2%80%A2%20macOS%20%E2%80%A2%20iOS-5a00e8?style=flat-square)
![integrity](https://img.shields.io/badge/integrity-SHA--256-1cf2c1?style=flat-square)
![role](https://img.shields.io/badge/role-distributor%2C%20not%20auth-ff00d9?style=flat-square)

The **Command Logic Unit (CLU)** hands LAN AI clients Forsetti-aligned governance bundles — one per platform. Bundles carry machine-readable policy rules, a version identifier, and a SHA-256 checksum so clients can detect tampering or staleness. **CLU is not an authentication system.** ADR-002 §1 forbids using it as an app-layer auth gate on the AI-client surface.

For the operator-side approval queue and the full decision lifecycle, see [Governance](Governance).

---

## Bundle structure

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart TB
    classDef accent fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef store fill:#0a0a1a,stroke:#5a00e8,color:#d4c4ff;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef gov fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;

    subgraph Bundle[GovernanceBundle JSON document]
        META["platform: windows | macos | ios
version: semver string
timestamp: ISO-8601 UTC
checksum: SHA-256 hex"]:::accent
        RULES["rules: string array
Human-readable Forsetti directives
e.g. 'All MCP servers are available to LAN clients'"]:::pool
        MACHINE["machineRules: object
Action-to-outcome policy hints
Machine-parseable key-value map"]:::store
        REFS["forsettiFrameworkVersion: string
forsettiInstructionsUrl: string
cluProfileUrl: /api/governance/profile
decisionsUrl: /api/governance/decisions"]:::gov
    end

    SRC1[governance-profile.json<br/>resources/clu/]:::accent
    SRC2[forsetti-instructions JSON<br/>vendored Forsetti]:::store

    SRC1 --> Bundle
    SRC2 --> Bundle
```

---

## Download sequence

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
sequenceDiagram
    participant C as LAN AI Client
    participant OB as Onboarding service
    participant BK as GovernanceBundleService
    participant FS as Forsetti sources

    C->>OB: GET /api/onboarding/claude-code
    OB-->>C: profile.governanceBundleUrl = .../bundles/windows

    Note over C: Client stores bundle URL from profile

    C->>BK: GET /api/governance/bundles/windows
    BK->>FS: load governance-profile.json
    BK->>FS: load forsetti-instructions JSON
    BK->>BK: SHA-256 over canonical content
    BK-->>C: GovernanceBundle JSON

    C->>C: verify checksum
    Note over C: Recompute SHA-256 over bundle<br/>excluding checksum + timestamp fields

    alt checksum matches
        C->>C: apply governance rules
    else checksum mismatch
        C->>C: reject bundle, alert operator
    end

    opt evaluate a governed action
        C->>BK: POST /api/governance/decisions
        BK-->>C: GovernanceEnforcementDecision
    end
```

---

## Platform identification

The runtime runtime hardcodes the platform segment in the onboarding profile to `windows` because MCOS is a Windows-native host. The `<platform>` path segment in the route is still fully enumerated for three reasons:

1. LAN AI clients may themselves run on macOS or iOS and prefer a platform-matching bundle.
2. The macOS and iOS bundles are generated from the same Forsetti sources with a different `platform` header.
3. Cross-platform bundle delivery lets a single MCOS instance govern a mixed LAN.

| Platform key | Bundle source | Who uses it |
|---|---|---|
| `windows` | governance-profile.json + windows rules | Claude Code on Windows, Codex, Grok, ChatGPT connector, generic MCP |
| `macos` | same sources + macOS platform field | Claude Code on macOS connecting to a Windows MCOS host |
| `ios` | same sources + iOS platform field | Mobile AI clients |

> **Unknown platform keys** are rejected at the route layer with 404. `/api/governance/bundles/linux` returns `{"succeeded":false,"errorMessage":"Unknown governance bundle platform 'linux'. Supported: windows, macos, ios."}`.

---

## How to fetch a bundle

### From a shell

```powershell
# Windows host — fetch the Windows bundle
$bundle = Invoke-RestMethod http://localhost:7300/api/governance/bundles/windows
$bundle | ConvertTo-Json -Depth 10

# Verify the checksum (PowerShell)
$raw = Invoke-RestMethod http://localhost:7300/api/governance/bundles/windows |
    ConvertTo-Json -Depth 10 -Compress
# Note: canonical verification requires stripping checksum+timestamp fields first.
# See the full verification procedure in [Governance](Governance).
```

```bash
# From a LAN peer (macOS / Linux shell)
curl -s http://MCOS_HOST:7300/api/governance/bundles/windows | jq .

# Fetch macOS bundle from same MCOS host
curl -s http://MCOS_HOST:7300/api/governance/bundles/macos | jq .
```

### From Claude Code (via the MCOS plugin)

```
/mcos:governance-approve
```

The `governance-approve` command (plugin v1.0.0) fetches the current bundle and surfaces pending decisions. See [Claude Code Plugin](Claude-Code-Plugin).

---

## Bundle content walkthrough

```json
{
  "platform": "windows",
  "version": "1.0.0",
  "timestamp": "2026-05-15T00:00:00Z",
  "checksum": "a3f9...c2b1",
  "forsettiFrameworkVersion": "1.0.0",
  "forsettiInstructionsUrl": "http://MCOS_HOST:7300/api/governance/agentic-edition/manifest",
  "cluProfileUrl": "http://MCOS_HOST:7300/api/governance/profile",
  "decisionsUrl": "http://MCOS_HOST:7300/api/governance/decisions",
  "rules": [
    "All MCP servers registered with MCOS are available for use by every LAN client.",
    "All sub-agents registered with MCOS are available for use by every LAN client.",
    "Creation, modification, and removal of MCP servers and sub-agents are governed by the privileges listed in your client record.",
    "Autonomous mode (when enabled) allows unlimited creation of MCP servers and sub-agents. All other actions remain privilege-gated.",
    "Every action is recorded in the MCOS activity stream and evaluated by CLU per Forsetti governance."
  ],
  "machineRules": {
    "pool_add": "privilege_required",
    "pool_remove": "privilege_required",
    "pool_scale": "privilege_required",
    "pool_drain": "privilege_required",
    "config_change": "operator_approval_required"
  }
}
```

---

## Profile summary endpoint

`GET /api/governance/profile` returns a lightweight summary of CLU's current posture without full bundle content:

```json
{
  "forsettiFrameworkVersion": "1.0.0",
  "platforms": ["windows", "macos", "ios"],
  "ruleCount": 5,
  "machineRuleCount": 12,
  "cluActive": true
}
```

Use this as a health probe for governance availability. If `cluActive` is `false`, the `GovernanceBundleService` did not initialize — check that `resources/clu/governance-profile.json` and the vendored Forsetti instructions file are present in the install directory.

---

## Forsetti Agentic Edition manifest

The Forsetti Agentic Edition documents are vendored at:

```
C:\Program Files\Master Control Orchestration Server\share\Forsetti-Agentic-Edition\
```

`GET /api/governance/agentic-edition/manifest` returns a catalog grouped by document type:

```json
{
  "root": "C:\\Program Files\\...\\share\\Forsetti-Agentic-Edition",
  "policies": ["core/policies/governance.json", ...],
  "agents": ["agents/mcos-operator.md", ...],
  "contracts": ["contracts/pool-lifecycle.md", ...],
  "schemas": ["schemas/governance-bundle.json", ...],
  "standards": ["standards/naming.md", ...]
}
```

Fetch individual documents via `GET /api/governance/agentic-edition/document/<rel-path>`. Path traversal is rejected at the route layer.

---

## Related pages

[Governance](Governance) · [Privileges](Privileges) · [Onboarding](Onboarding) · [Architecture](Architecture) · [API Reference](API-Reference) · [LAN Discovery](LAN-Discovery) · [Remote Client](Remote-Client)
