# Onboarding

> **Type:** Tutorial · **Audience:** Operators connecting an AI client to MCOS for the first time · **Version:** v0.11.0-alpha.1 · **Time:** 5–10 minutes per client type

MCOS generates a per-client-type **Onboarding Profile** on demand. The profile contains the exact config snippet the client needs, step-by-step manual instructions, verification steps, and any caveats for that client's quirks. Every profile is generated from the live runtime state — the URLs and ports in the snippet always match what is actually running.

Five client types are supported: `claude-code`, `codex`, `grok`, `chatgpt`, and `generic`. An unknown client type falls through to `generic`.

> **LAN-trust posture:** `auth=none, trust=lan`. App-layer authentication is intentionally deferred to the retail build. Do not attempt to add auth to the onboarding flow.

---

## Profile generation flow

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart TB
    classDef core fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef ext fill:#031827,stroke:#5AE8FF,color:#A8DCFF;
    classDef store fill:#0a0a1a,stroke:#5a00e8,color:#d4c4ff;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;

    Req["GET /api/onboarding/{clientType}"]:::ext
    OPS["OnboardingProfileService\nnormalizeClientType()"]:::core
    Config["mcos.config.json\nlistenPort, mcpPath, instanceName"]:::store
    GWState["IMcpGateway.CurrentStatus()\nlive mcpUrl + state"]:::core
    GovURL["governanceBundleUrl\n/api/governance/bundles/{platform}"]:::core
    Template["Per-client template\nsnippet shape + caveats + instructions"]:::core
    Profile["OnboardingProfile\nreturned as JSON"]:::pool

    Req --> OPS
    Config --> OPS
    GWState --> OPS
    GovURL --> OPS
    Template --> OPS
    OPS --> Profile
```

The profile is assembled on every request. No caching — if you change the gateway port and call the endpoint again, the snippet in the response immediately reflects the new port.

---

## Onboarding profile structure

Every profile is a JSON document with these top-level fields:

| Field | Notes |
| --- | --- |
| `clientType` | Slug: `claude-code`, `codex`, `grok`, `chatgpt`, or `generic` |
| `displayName` | Human label shown in the dashboard onboarding tab |
| `discoveryUrl` | `GET /.well-known/mcos.json` — machine-readable discovery document |
| `gatewayMcpUrl` | The MCP URL the client should target — e.g. `http://host:8080/mcp` |
| `governanceBundleUrl` | Points to `/api/governance/bundles/{platform}` |
| `authRequired` | Always `false` — ADR-002 §1 |
| `trust` | Always `lan` |
| `instanceId` | The MCOS instance the client is connecting to |
| `manualInstructions` | Numbered prose steps for human operators |
| `configSnippets[]` | Each has `label`, `description`, optional `fileName`, and `content` |
| `verificationSteps[]` | Numbered prose — how to confirm it worked |
| `caveats[]` | Client-specific constraints or known limitations |

---

## End-to-end: first connect sequence

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
sequenceDiagram
    autonumber
    participant Op as Operator
    participant Client as AI client (LAN)
    participant MCOS as MCOS :7300
    participant GW as MCP Gateway :8080

    Op->>MCOS: GET /api/onboarding/{clientType}
    MCOS-->>Op: OnboardingProfile\n(snippet + instructions + verificationSteps + caveats)

    Op->>Op: read caveats[], read manualInstructions
    Op->>Op: copy configSnippets[0].content
    Op->>Client: paste snippet into client config, save

    Client->>Client: restart / reload config

    Client->>MCOS: GET /.well-known/mcos.json
    MCOS-->>Client: DiscoveryDocument\n(gatewayMcpUrl, governanceBundleUrl, onboardingPaths)

    Client->>GW: POST /mcp  tools/list
    GW-->>Client: 126 tools from registered pools

    Client->>MCOS: POST /api/telemetry/heartbeat\nX-MCOS-Client-Id: {clientId}
    MCOS-->>Client: succeeded=true, isOperatorFallback=false

    note over Client,MCOS: Client now in /api/clients roster.\nOperator can grant privileges via\nPOST /api/clients/{id}/privileges.
```

---

## Client walk-throughs

### Claude Code

**Onboarding URL:** `GET http://<mcos-host>:7300/api/onboarding/claude-code`

The snippet is a `.mcp.json` fragment. Place it at the project root (project-level) or in the user-level Claude Code config directory (user-level).

**Snippet shape:**

```json
{
  "mcpServers": {
    "mcos-gateway": {
      "type": "streamable_http",
      "url": "http://<mcos-host>:8080/mcp"
    }
  }
}
```

**Install steps:**

1. Fetch the profile:
   ```powershell
   $p = Invoke-RestMethod 'http://<mcos-host>:7300/api/onboarding/claude-code'
   $p.configSnippets[0].content
   ```
2. Copy the snippet content.
3. Paste into `.mcp.json` at the project root, or into the user-level config (`%USERPROFILE%\.claude\mcp.json`).
4. Restart Claude Code.
5. Verify: the `mcos-gateway` server appears in Claude Code's connected MCP servers list.

**Verification from PowerShell:**

```powershell
Invoke-RestMethod -Method POST -Uri "http://<mcos-host>:8080/mcp" `
  -ContentType 'application/json' `
  -Body '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

After Claude Code connects, its `clientId` appears in `/api/clients` with a fresh `lastSeenUtc`. See [LAN-Clients](LAN-Clients).

---

### Codex

**Onboarding URL:** `GET http://<mcos-host>:7300/api/onboarding/codex`

Codex speaks the same Streamable HTTP transport. The profile produces a config block shaped for Codex's config directory.

**Install steps:**

1. Fetch the profile:
   ```powershell
   Invoke-RestMethod 'http://<mcos-host>:7300/api/onboarding/codex' |
     Select-Object -ExpandProperty configSnippets | Format-List label, content
   ```
2. Paste the snippet into `~/.codex/config.json` — the `manualInstructions` field specifies the exact path for the detected OS.
3. Restart Codex.
4. Verify with a Codex `tools/list` operation — `mcos-gateway` should appear.

---

### Grok

**Onboarding URL:** `GET http://<mcos-host>:7300/api/onboarding/grok`

Grok's xAI MCP integration uses the same Streamable HTTP path as Claude Code and Codex. The profile carries an explicit `caveats[]` array for any Grok-specific constraints known at time of release.

**Install steps:**

1. Fetch the profile and read the `caveats[]` block first.
2. Apply the snippet to your xAI / Grok MCP integration config per the `manualInstructions` field.
3. Restart Grok.
4. Confirm `mcos-gateway` appears in Grok's MCP server list.

---

### ChatGPT (connector-edge)

**Onboarding URL:** `GET http://<mcos-host>:7300/api/onboarding/chatgpt`

ChatGPT's connector-edge runtime adds constraints the other clients do not have. **Always read the `caveats[]` block before applying the snippet.** The profile includes a usable manual config and verification steps.

**Install steps:**

1. Fetch the profile and read caveats:
   ```powershell
   $p = Invoke-RestMethod 'http://<mcos-host>:7300/api/onboarding/chatgpt'
   $p.caveats
   $p.manualInstructions
   ```
2. Follow the `manualInstructions` for the connector-edge configuration.
3. Verify per `verificationSteps` in the profile.

> **Note:** A companion utility may be required depending on the connector-edge version in use. Check `caveats[]` for current status — this is deferred work tracked against the next retail iteration.

---

### Generic MCP

**Onboarding URL:** `GET http://<mcos-host>:7300/api/onboarding/generic`

For any MCP-compliant client not in the list above. The profile provides:

- `gatewayMcpUrl` — connect here with `transport=streamable_http`
- `authRequired=false`, `trust=lan` — no credentials needed
- `discoveryUrl` — for clients that can consume the discovery document directly
- `governanceBundleUrl` — for clients that support governance bundles

```powershell
$p = Invoke-RestMethod 'http://<mcos-host>:7300/api/onboarding/generic'
Write-Host "Connect to: $($p.gatewayMcpUrl)"
Write-Host "Transport:  streamable_http"
Write-Host "Auth:       $($p.authRequired)"
Write-Host "Trust:      $($p.trust)"
```

**Generic snippet shape** (from `onboarding-profile.generic.template.json`):

```json
{
  "mcpServers": {
    "mcos": {
      "url": "http://{mcosHost}:8080/mcp"
    }
  }
}
```

---

## Profile-fetch, install, verify sequence

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart LR
    classDef core fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef ext fill:#031827,stroke:#5AE8FF,color:#A8DCFF;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef bad fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;

    Fetch["1. Fetch profile\nGET /api/onboarding/{type}"]:::core
    ReadCaveats["2. Read caveats[]\nbefore touching client config"]:::core
    Install["3. Install snippet\nto client config file"]:::ext
    Restart["4. Restart client"]:::ext
    Verify1["5a. Client lists tools\nGET /mcp tools/list - 126 tools"]:::pool
    Verify2["5b. Check roster\nGET /api/clients"]:::pool
    Verify3["5c. Heartbeat check\nPOST /api/telemetry/heartbeat"]:::pool
    GovBundle["6. Optional: deliver\ngovernance bundle"]:::core
    Done([Client connected and attributed]):::pool

    Fail["Retry or check\n/api/diagnostics/events"]:::bad

    Fetch --> ReadCaveats
    ReadCaveats --> Install
    Install --> Restart
    Restart --> Verify1
    Verify1 -->|126 tools visible| Verify2
    Verify1 -->|tools missing| Fail
    Verify2 --> Verify3
    Verify3 --> GovBundle
    GovBundle --> Done
```

---

## Verifying a successful connection

After the client restarts, confirm it appears in the client roster:

```powershell
# List all known clients — new client should appear here
Invoke-RestMethod http://localhost:7300/api/clients |
  Format-Table id, name, lastSeenUtc -AutoSize
```

A client auto-registers on its first MCP request through the gateway. The `lastSeenUtc` timestamp updates on every heartbeat or request.

If the client does not appear after reconnecting:

1. Confirm the MCP request reached the gateway:
   ```powershell
   Invoke-RestMethod http://localhost:8080/health
   ```
2. Confirm the pool has Ready instances:
   ```powershell
   Invoke-RestMethod http://localhost:7300/api/pools | Format-Table poolId, state -AutoSize
   ```
3. Check diagnostics for connection-related errors:
   ```powershell
   Invoke-RestMethod 'http://localhost:7300/api/diagnostics/events?severity=error' |
     ConvertTo-Json -Depth 4
   ```

---

## Governance bundle delivery

If the client supports governance bundles, deliver the bundle after onboarding:

```powershell
# Download the Windows-platform CLU/Forsetti bundle
Invoke-RestMethod 'http://<mcos-host>:7300/api/governance/bundles/windows' |
  ConvertTo-Json -Depth 6 | Out-File 'mcos-governance-windows.json' -Encoding utf8
```

See [CLU-Governance](CLU-Governance) for what the bundle contains and how clients consume it.

---

## API surface

| Method | Route | Returns |
| --- | --- | --- |
| `GET` | `/api/onboarding` | Index of all five profile slugs |
| `GET` | `/api/onboarding/claude-code` | `OnboardingProfile` for Claude Code |
| `GET` | `/api/onboarding/codex` | `OnboardingProfile` for Codex |
| `GET` | `/api/onboarding/grok` | `OnboardingProfile` for Grok |
| `GET` | `/api/onboarding/chatgpt` | `OnboardingProfile` for ChatGPT connector-edge |
| `GET` | `/api/onboarding/generic` | `OnboardingProfile` for any MCP-compliant client |

An unrecognized `{clientType}` slug falls through to the `generic` profile — no 404.

---

## Related pages

[LAN-Discovery](LAN-Discovery) · [LAN-Clients](LAN-Clients) · [Client-Config-Bundle](Client-Config-Bundle) · [Claude-Code-Plugin](Claude-Code-Plugin) · [CLU-Governance](CLU-Governance) · [Privileges](Privileges) · [Gateway](Gateway) · [Troubleshooting](Troubleshooting)
