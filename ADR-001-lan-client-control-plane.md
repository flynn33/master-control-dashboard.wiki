# ADR-001 — LAN Client Control Plane

> **Type:** ADR · **Audience:** Anyone making structural changes to the client identity model, privilege system, or governance integration.
>
> **Status:** Accepted · **Date:** 2026-04-24 · **Supersedes:** the embedded-provider direction in `docs/wiki/Auto-Connect-AI.md` and the provider-centric framing in `docs/wiki/Architecture.md` · **Superseded in part by:** [ADR-002](ADR-002-gateway-first-mcp-realignment) §3 and §6 (AI-client connection model and catalog-as-tool-path)

---

## Context

The Master Control Orchestration Server was originally intended as a shared orchestration control plane on a trusted LAN. External AI coding clients (Claude Code, Codex, Grok, and any future model) were to run on their own machines, connect to MCOS as governed users of a shared resource fabric, and operate under per-client privileges enforced server-side. The governance authority is the Command Logic Unit module, and the governance principles come from the Forsetti Framework and the Forsetti Framework for Agentic Coding.

The shipped implementation drifted into the opposite shape. A `ProviderIntegrationModule` and three vendor modules (`CodexProviderModule`, `ClaudeCodeProviderModule`, `XAIProviderModule`) embedded AI systems as internal `Provider*` runtime objects. An Auto-Connect pipeline collected credentials, stored them under DPAPI, discovered models, and registered the provider as a first-class MCOS entity. Role assignments bound providers to built-in lanes (`planner`, `architect`, `auditor`). `POST /api/providers/execute` was the sole path for AI work, invoking vendor CLIs or OpenAI-compatible chat endpoints from inside MCOS. This is architecturally inverted relative to the intent.

The parallel thread toward the original intent existed in the repo but was only partially implemented: `plans/dashboard/remote-client-onboarding.md` described LAN discovery, server-generated client configuration, and local application on the client side. Platform config endpoints and gateway export artifacts demonstrated that server-authored client configuration was already a known pattern. The remediation converges on that pattern and removes the provider-centric one.

---

## Decision

MCOS is a LAN client control plane. AI systems connect to MCOS as external clients over a trusted LAN. The server issues each client a configuration bundle containing connection details, a client identifier, a privilege snapshot, catalog URLs, governance pointers, and operating rules. Every authenticated client may use every registered MCP server and sub-agent. Creation, modification, and removal of those resources are gated by per-client privilege flags. CLU enforces Forsetti-framework governance on every privileged mutation.

### Client identity flow

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart LR
    classDef core fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef ext fill:#031827,stroke:#5AE8FF,color:#A8DCFF;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef gov fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;
    classDef store fill:#0a0a1a,stroke:#5a00e8,color:#d4c4ff;

    OP[Operator]:::core
    REG[Register LanClient\nPOST /api/clients]:::core
    PRIV[Set privilege flags\n9 booleans + autonomousMode]:::store
    BUNDLE[Issue config bundle\nGET /api/clients/id/config]:::core

    AG[AI Client on LAN host]:::ext
    HB[POST /api/client/heartbeat\nX-MCOS-Client-Id: id]:::ext
    RESOLVE[Middleware resolves identity\nfrom header - operator-fallback if absent]:::core
    CLU[CLU evaluates privileged mutation\nroutes to approval queue if needed]:::gov
    FAB[Shared MCP + sub-agent fabric\nvisible to all identified clients]:::pool

    OP --> REG --> PRIV --> BUNDLE
    BUNDLE -->|operator hands to client host| AG
    AG --> HB --> RESOLVE --> FAB
    AG -->|privileged mutation| CLU --> FAB
```

### Specific consequences locked by this decision

**§1 — Provider stack removed in full.** Four module classes (`ProviderIntegrationModule`, `CodexProviderModule`, `ClaudeCodeProviderModule`, `XAIProviderModule`), their manifests and registrations, all `Provider*` and `AutoConnect*` data types, the provider registry and credential store, the Auto-Connect pipeline, the assignment service, the execution service and its CLI transports, every `/api/providers/*` and `/api/provider-assignment-targets` route, the browser `Providers` destination, and the shell `ProvidersSectionControl` UI are removed.

**§2 — MCOS never calls out to AI models.** The outbound CLI transports (`executeClaudeCodeCli`, `executeCodexCli`, `executeOpenAICompatibleChat`) are deleted, not repositioned.

**§3 — No application-layer authentication to reach the admin API.** The LAN is trusted. Client identity for privilege resolution is a bare `X-MCOS-Client-Id` header read by a lightweight middleware. Missing or unknown headers yield an operator-equivalent context so the browser dashboard continues to function. *(Note: this section is superseded for the AI-client gateway surface by ADR-002 §1. It remains in force on the operator surface.)*

**§4 — Privileges are flat booleans on a `LanClient` record.** The set is: `canCreateMcpServers`, `canModifyMcpServers`, `canRemoveMcpServers`, `canCreateSubAgents`, `canModifySubAgents`, `canRemoveSubAgents`, `canManageClients`, `canManageModules`, `canChangeGovernancePolicy`. Plus a separate `autonomousMode` flag.

**§5 — Autonomous mode has a narrow, explicit meaning.** When `autonomousMode = true` on a client, that client may create MCP servers and sub-agents without limit, bypassing both the matching create privilege and any CLU operator-approval gate for those two action kinds. All other privileged actions continue to honor privileges and CLU.

**§6 — The shared fabric rule is absolute.** `GET /api/client/mcp-servers` and `GET /api/client/sub-agents` return the full catalog to any identified client. Use is never privilege-gated. *(Note: this section is superseded for the AI-client surface by ADR-002 §2. AI clients reach tools through the single MCP gateway URL, not by individually addressing catalog entries.)*

**§7 — CLU's governance profile is rewritten in Forsetti terms as applied to LAN clients and shared resources.** The `GovernanceActionKind` enum expands to cover every privileged mutation.

---

## Privilege model reference

| Flag | Default | Bypassed by autonomousMode |
|---|---|---|
| `canCreateMcpServers` | false | Yes |
| `canModifyMcpServers` | false | No |
| `canRemoveMcpServers` | false | No |
| `canCreateSubAgents` | false | Yes |
| `canModifySubAgents` | false | No |
| `canRemoveSubAgents` | false | No |
| `canManageClients` | false | No |
| `canManageModules` | false | No |
| `canChangeGovernancePolicy` | false | No |

---

## What this ADR does NOT change from the original intent

- The product's stated purpose: a shared orchestration control plane for LAN AI clients.
- Forsetti framework compliance as a mandatory constraint.
- CLU as the central governance authority.
- The operator-surface identity model (browser dashboard, shell, REST API).

## What this ADR explicitly changes from the shipped state

- Removes the entire provider-era execution stack.
- Replaces provider-centric role assignment with flat per-client privilege flags.
- Establishes LAN-trust as the load-bearing auth boundary (no DPAPI credential store, no vendor auth).
- Reframes CLU as a governance distributor and decision module, not a provider-authentication mechanism.

---

## Consequences

**Positive.** The product matches its stated intent. Multiple AI clients can collaborate on a shared fabric with per-client privilege control. Governance is central rather than decorative. The server's surface area shrinks: no credential store, no auto-connect pipeline, no vendor-specific transports, no protected provider module.

**Negative.** Existing installs that relied on the provider flow must re-register their models as LAN clients. Operators lose the "Sign in with Claude / OpenAI" shortcut. The shell `ProvidersSectionControl` is deleted without an immediate replacement; the browser becomes the sole operator surface until a follow-on shell track lands.

**Neutral.** Sub-agents remain catalogued. Making sub-agents invocable as specialist modes is orthogonal to this ADR and can land on a separate track.

---

## What ADR-002 superseded from this ADR

ADR-002 §1 and §2 extend and reaffirm this ADR's core stance. ADR-002 supersedes:

- **§3** for the AI-client surface: the gateway carries `auth=none, trust=lan` with no per-request client identity — `X-MCOS-Client-Id` stays on the operator surface only.
- **§6** for the AI-client surface: AI clients reach tools through the single gateway URL (`NativeHttpSysGatewayAdapter` on TCP 8080/mcp), not by individually addressing catalog entries.

Both §3 and §6 remain fully in force on the operator surface (`/api/*` on TCP 7300).

---

## References

- Remediation plan: `plans/remediation/01-gut-and-rebuild.md`
- Removal inventory: `plans/remediation/02-removal-inventory.md`
- Parallel architectural thread: `plans/dashboard/remote-client-onboarding.md`
- [ADR-002](ADR-002-gateway-first-mcp-realignment) — gateway-first realignment builds on this decision
- [Client Config Bundle](Client-Config-Bundle) — the bundle format this ADR's identity model produces
- [Privileges](Privileges) — the nine flags in detail

---

## Related pages

[Architecture Decisions](Architecture-Decisions) · [ADR-002](ADR-002-gateway-first-mcp-realignment) · [ADR-003](ADR-003-mcp-gateway-substrate-decision) · [Client Config Bundle](Client-Config-Bundle) · [CLU Governance](CLU-Governance) · [Gateway](Gateway) · [Architecture](Architecture)
