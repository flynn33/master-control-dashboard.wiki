# Architecture Decisions

> **Type:** Reference · **Audience:** Anyone changing MCOS structure, adding a phase, or understanding why a design choice was made. · **Version:** v0.11.0-alpha.1

Architecture Decision Records (ADRs) capture the *why* behind every architectural commitment. Each ADR is dated, status-tracked, and pins concrete consequences in the code and contracts. New decisions either supersede or build on prior ones — they never quietly contradict.

If a decision is reversed, the original ADR is **not** edited. A new ADR is written that supersedes it and both stay in the record. This preserves the audit trail.

---

## Decision graph

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart TB
    classDef core fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef gov fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;
    classDef store fill:#0a0a1a,stroke:#5a00e8,color:#d4c4ff;

    A001[ADR-001\nLAN Client Control Plane\nAccepted 2026-04-24]:::pool
    A002[ADR-002\nGateway-First MCP Realignment\nAccepted 2026-04-30]:::core
    A003[ADR-003\nNative HTTP.sys Substrate\nAccepted 2026-05-02 - shipped v0.9.0]:::pool

    PHASE[PHASE-00 through PHASE-14\n12+ delivery phases]:::store

    A001 -->|"builds on - extends\nprovider removal + identity model"| A002
    A002 -->|"§2 leaves substrate open\nfor evaluation in PHASE-11"| A003
    A002 --> PHASE
    A003 -->|"NativeHttpSysGatewayAdapter\nis the only shipping substrate"| PHASE

    LEGACY[Provider-era execution\nembedded AI providers\nAutoConnect pipeline]:::gov
    A001 -->|removes| LEGACY
```

ADR-002 supersedes ADR-001 §3 and §6 (the AI-client connection model), while preserving the operator surface and the identity model verbatim. ADR-003 does not supersede ADR-002 — it resolves the one question (substrate choice) that ADR-002 deferred to PHASE-11.

---

## ADR-001 — LAN Client Control Plane

[Full ADR →](ADR-001-lan-client-control-plane)

| Field | Value |
|---|---|
| Status | Accepted — §3 and §6 superseded in part by ADR-002 |
| Date | 2026-04-24 |
| Topic | The LAN client identity, privilege, and governance model |

**Core decision:** MCOS is a LAN client control plane. AI systems connect as external clients over a trusted LAN. The server issues each client a configuration bundle containing connection details, a client identifier, a privilege snapshot, catalog URLs, governance pointers, and operating rules. CLU enforces Forsetti-framework governance on every privileged mutation.

**What it locks:**

- Provider stack removed in full — no `Provider*`, `AutoConnect*`, `/api/providers/*`, outbound CLI transports.
- MCOS never calls out to AI models.
- No application-layer authentication on the LAN. Client identity for privilege resolution uses `X-MCOS-Client-Id` header on the operator surface.
- Nine-flag privilege model gates mutation (`canCreateMcpServers`, `canModifyMcpServers`, `canRemoveMcpServers`, `canCreateSubAgents`, `canModifySubAgents`, `canRemoveSubAgents`, `canManageClients`, `canManageModules`, `canChangeGovernancePolicy`).
- Autonomous mode bypasses privilege check for MCP-server-create and sub-agent-create only.
- CLU governance profile rewritten in Forsetti terms; `GovernanceActionKind` enum covers every privileged mutation.

**What ADR-002 superseded from ADR-001:** the model where every AI client identifies via `X-MCOS-Client-Id` and reads tools from `/api/client/mcp-servers`. ADR-002's gateway-first model replaces this for the AI-client surface. The operator surface keeps the original model verbatim.

---

## ADR-002 — Gateway-First MCP Realignment

[Full ADR →](ADR-002-gateway-first-mcp-realignment)

| Field | Value |
|---|---|
| Status | Accepted |
| Date | 2026-04-30 |
| Topic | MCOS becomes a Windows-native LAN MCP gateway host |

**Core decision:** MCOS advertises one MCP endpoint to AI clients and operates the supervised worker fabric behind it. AI clients consume aggregated tools through a single gateway URL; MCOS owns discovery, governance, telemetry, worker supervision, autoscaling, dashboarding, and packaging.

**Twelve consequences locked (§§1–12):**

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart LR
    classDef core fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef store fill:#0a0a1a,stroke:#5a00e8,color:#d4c4ff;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef gov fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;

    ROOT[ADR-002]:::core

    S1[1 No provider execution]:::gov
    S2[2 IMcpGateway abstraction]:::core
    S3[3 LAN trust at network layer\nauth=none trust=lan]:::store
    S4[4 DNS-SD plus UDP beacon]:::pool
    S5[5 Onboarding profiles per client type]:::pool
    S6[6 CLU governance bundles per platform]:::gov
    S7[7 Managed worker pools]:::core
    S8[8 Sticky-session leases\nand same-type scale-out]:::core
    S9[9 Honest telemetry\n-1.0 = unavailable]:::store
    S10[10 Windows CI release gate]:::pool
    S11[11 Forsetti vendoring sealed]:::gov
    S12[12 Phased delivery PHASE-00 to PHASE-14]:::pool

    ROOT --> S1 & S2 & S3 & S4
    ROOT --> S5 & S6 & S7 & S8
    ROOT --> S9 & S10 & S11 & S12
```

**Delivery phases:** PHASE-00 through PHASE-14 carry out this realignment. PHASE-12 shipped the `NativeHttpSysGatewayAdapter`. PHASE-14 Slice A ships the diagnostics route surface (v0.11.0-alpha.1).

---

## ADR-003 — Native HTTP.sys Gateway Substrate

[Full ADR →](ADR-003-mcp-gateway-substrate-decision)

| Field | Value |
|---|---|
| Status | Accepted — shipped at v0.9.0 (PHASE-12) |
| Date | 2026-05-02 |
| Topic | The only shipping gateway substrate is `NativeHttpSysGatewayAdapter` |

**Core decision:** The in-process Win32 HTTP.sys adapter (`NativeHttpSysGatewayAdapter` behind `IMcpGateway`) is the only shipping MCP gateway substrate. The legacy external gateway binary approach was retired at v0.9.0 when PHASE-12 landed. `cfg.mcpGateway.type` is retained for backward-compatible JSON deserialization only — the runtime always constructs `NativeHttpSysGatewayAdapter`.

**Why native HTTP.sys:**

- Zero external binary to install — gateway ships inside `MasterControlServiceHost.exe`.
- Windows-native first principle (ADR-002 §10 / `.claude/rules/10-windows-native-cpp.md`).
- Operator install friction trigger from ADR-003's §"triggers" was observed — PHASE-12 was activated.
- Full adapter abstraction (`IMcpGateway`) ensures substrate-agnosticism of all prior phases.

**What this means for operators:** no separate gateway binary to download, configure, or keep updated. Install the MSI and the gateway is live on TCP 8080 immediately.

---

## ADR format

Every ADR follows the Nygard template:

```markdown
## ADR-NNN — Short title

- Status: Proposed | Accepted | Deprecated | Superseded by ADR-XXX
- Date: YYYY-MM-DD
- Deciders: who signed off
- Builds on / Supersedes / Related: cross-links

### Context
### Decision
### What this ADR does NOT change
### What this ADR explicitly changes
### Consequences
### References
```

---

## Related pages

[ADR-001](ADR-001-lan-client-control-plane) · [ADR-002](ADR-002-gateway-first-mcp-realignment) · [ADR-003](ADR-003-mcp-gateway-substrate-decision) · [Architecture](Architecture) · [Gateway](Gateway) · [Versions](Versions)
