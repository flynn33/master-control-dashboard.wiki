# Quick Start

> **Type:** Tutorial · **Audience:** Operator on a fresh Windows host · **Time:** ~10 minutes (+ ~3 minutes if enabling HTTPS).

End-to-end: install the MCOS MSI, verify the service comes up healthy, advertise the gateway on the LAN, onboard one AI client, and confirm a tool round-trip.

> **HTTPS shortcut (v0.11.0-alpha.2+):** if your clients (ChatGPT connector-edge, Claude.ai, security-conscious extensions) refuse plain HTTP, run `scripts\Configure-LocalServerCert.ps1 -RestartService` from an elevated shell after step 1 and set `cfg.mcpGateway.tlsEnabled=true` before step 4. The onboarding profile in step 4 will then emit `https://host:8443/mcp` automatically. Full flow: [TLS & HTTPS](TLS-and-HTTPS).

---

## Prerequisites

| Requirement | Detail |
|---|---|
| **OS** | Windows 11 (22H2+) or Windows Server 2022 / 2025 |
| **Privileges** | Local administrator on the host (MSI registers a service + firewall rule) |
| **Network** | Host and LAN clients on the same trusted subnet. No NAT / VPN traversal between them. mDNS UDP/5353 reachable peer-to-peer. |
| **MSI** | `MasterControlOrchestrationServer-v0.11.0-alpha.1-win-x64.msi` from the [release artifact](https://github.com/flynn33/Master-Control-Orchestration-Server/releases) (23 MB, ProductVersion `0.11.0.1`) |
| **VC++ Redist** | Bundled in the MSI — no separate install. |
| **WiX / .NET** | **Not** required to install — only required to *build* the MSI from source. |

> **LAN-trust posture.** MCOS advertises `auth=none, trust=lan`. Run it only on a subnet you control. Application-layer authentication is intentionally deferred to the retail build per the [LAN client control plane ADR](ADR-001-lan-client-control-plane).

---

## The install-to-first-call flow

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#00f6ff', 'actorBkg': '#031827', 'actorBorder': '#5AE8FF', 'actorTextColor': '#A8DCFF', 'noteBkgColor': '#1a0a18', 'noteBorderColor': '#ff00d9', 'noteTextColor': '#ffd1f3'}}}%%
sequenceDiagram
    autonumber
    actor Op as 👤 Operator
    participant MSI as Windows Installer
    participant SCM as Service Control Manager
    participant Host as MCOS Service Host
    participant LANC as LAN AI client
    participant GW as MCP Gateway (8080/mcp)

    Op->>MSI: msiexec /i ...-alpha.1.msi /qn /l*v install.log
    MSI->>SCM: Register MasterControlProgram (auto-start)
    MSI->>Op: Create Start Menu + Desktop shortcuts
    MSI->>SCM: Open firewall rules (TCP 7300 admin, TCP 8080 MCP, UDP 5353 mDNS)
    SCM->>Host: Start MasterControlServiceHost.exe
    Host->>Host: Boot self-test (40 rows)
    Host->>Host: Bind admin HTTP :7300 + gateway HTTP.sys :8080
    Host->>Host: Spawn 25 MCP + 7 sub-agent pools
    Host-->>Op: GET /api/version → "0.11.0-alpha.1"
    Op->>Op: Open WinUI Shell from Start Menu
    Op->>Host: GET /api/onboarding/<client-type> (chatgpt / claude-code / codex / grok / generic)
    Host-->>Op: Onboarding profile JSON (.mcp.json snippet)
    Op->>LANC: Paste profile into client's MCP config
    LANC->>GW: tools/list
    GW->>Host: Route through IMcpGateway + lease router
    Host-->>LANC: 126 tools
    LANC->>GW: tools/call baseline-tools__mcos.echo
    GW-->>LANC: echo response
    Note over LANC,Host: Client now appears in /api/clients with fresh lastSeenUtc
```

---

## Step 1 — Install

```cmd
:: From an elevated cmd / pwsh on the host
msiexec /i MasterControlOrchestrationServer-v0.11.0-alpha.1-win-x64.msi /qn /l*v install.log
```

The MSI is silent (`/qn`); the verbose log lands at `install.log` next to the MSI. For an interactive install, double-click the MSI and walk the wizard.

When the install finishes:

| Side effect | Where to verify |
|---|---|
| `MasterControlProgram` service registered + started | `sc query MasterControlProgram` |
| Start Menu shortcuts | `Start → Master Control Orchestration Server` |
| Firewall rules | `Get-NetFirewallRule -DisplayName 'MCOS *'` |
| Persistent logs root | `%PUBLIC%\Documents\Master Control Orchestration Server\logs\` |

See [Maintenance § Install](Maintenance) for repair / uninstall.

---

## Step 2 — Verify the runtime

```powershell
# Admin HTTP listener (port 7300)
Invoke-RestMethod http://127.0.0.1:7300/api/version
# → version=0.11.0-alpha.1

Invoke-RestMethod http://127.0.0.1:7300/api/health/summary
# → ok=true · gateway.state=running · pools.totalHealthyInstances=32

Invoke-RestMethod http://127.0.0.1:7300/api/diagnostics/self-test
# → passed=40 · failed=0
```

If any of these fail, jump to [Troubleshooting § Service won't start](Troubleshooting).

---

## Step 3 — Confirm LAN discovery is advertising

The runtime publishes a JSON beacon at `/api/discovery` listing the DNS-SD service types, the gateway URL, and the per-client onboarding endpoints.

```powershell
Invoke-RestMethod http://127.0.0.1:7300/api/discovery |
    Select-Object product, role, trust, auth, serverIpAddress, version,
                  @{n='gatewayUrl';     e={$_.gateway.mcpUrl}},
                  @{n='capabilities';   e={$_.capabilities -join ','}}
```

Expected output:

```text
product         : MCOS
role            : mcp-gateway-host
trust           : lan
auth            : none
serverIpAddress : 192.168.1.7
version         : 0.11.0-alpha.1
gatewayUrl      : http://192.168.1.7:8080/mcp
capabilities    : mcp-gateway,native-adapter,dns-sd,udp-beacon,forsetti-governance,clu,mcp-2025-03-26
```

From a LAN peer, the gateway should resolve via `_mcos-mcp._tcp.local` (macOS / iOS Bonjour stack) or via the UDP-5353 beacon (Windows). See [LAN Discovery](LAN-Discovery) for the full TXT-field list.

---

## Step 4 — Onboard one AI client

Pick the client type and pull its onboarding profile:

| Client | URL |
|---|---|
| Claude Code | `GET http://<host>:7300/api/onboarding/claude-code` |
| Codex | `GET http://<host>:7300/api/onboarding/codex` |
| Grok | `GET http://<host>:7300/api/onboarding/grok` |
| ChatGPT (connector-edge) | `GET http://<host>:7300/api/onboarding/chatgpt` |
| Generic MCP | `GET http://<host>:7300/api/onboarding/generic` |

Each profile contains a ready-to-paste `.mcp.json` snippet (or equivalent config) plus verification steps. See [Onboarding](Onboarding) for per-client walk-throughs.

For Claude Code specifically, you can drive the entire onboarding from inside a Claude Code session via the bundled plugin — see [Claude Code Plugin](Claude-Code-Plugin).

---

## Step 5 — Round-trip one MCP tool

From the LAN-peer client, after the profile is installed:

1. List tools — should return **126** entries (25 MCP pools × N tools + 7 sub-agent pools × N tools).
2. Call `baseline-tools__mcos.echo` with `{ "message": "hello mcos" }`.
3. Receive `{ "echoed": "hello mcos", "atUtc": "<timestamp>" }`.

Back on the host:

```powershell
Invoke-RestMethod http://127.0.0.1:7300/api/clients |
    Select-Object -ExpandProperty clients |
    Format-Table id, name, enabled, lastSeenUtc
```

The connected client should appear with `lastSeenUtc` within the last few seconds. That is the **alpha acceptance signal** — protocol handshake works, tool routing works, lease router awards leases correctly, telemetry records the session.

---

## What's running now

After a successful Quick Start the host has:

| Surface | Port | Purpose |
|---|---|---|
| Admin HTTP listener | TCP 7300 | Operator-facing REST API + browser dashboard |
| MCP Gateway (HTTP.sys) | TCP 8080 | LAN AI clients connect here for `tools/list` and `tools/call` |
| mDNS responder | UDP 5353 | DNS-SD advertisement for `_mcos-mcp._tcp.local` |
| UDP beacon | UDP 7301 | Lightweight discovery beacon for non-mDNS hosts |
| Persistent diagnostics | filesystem | `%PUBLIC%\Documents\Master Control Orchestration Server\logs\<component>\events.jsonl` |

---

## Where to next

- [Configuration](Configuration) — every field of `mcos.config.json` and what changing it does.
- [Worker Pools](Worker-Pools) — the 7-state lifecycle, lease routing, and how to add / drain / scale a pool.
- [Gateway](Gateway) — `IMcpGateway` substrate detail, request lifecycle, why the native adapter is the only shipping option.
- [Telemetry & Activity](Telemetry-and-Activity) — what's persisted, what's in-memory-only, and how the v0.11.0 `/api/diagnostics/*` surface aggregates / exports it.
- [Dashboard](Dashboard) — the WinUI Shell and the browser dashboard. Tron palette, live activity, per-pool sparklines.
- [Troubleshooting](Troubleshooting) — symptom → root cause → fix.

---

## Related pages

[Configuration](Configuration) · [Maintenance](Maintenance) · [Onboarding](Onboarding) · [LAN Discovery](LAN-Discovery) · [Windows Firewall & LAN Mode](Windows-Firewall-LAN-Mode) · [Troubleshooting](Troubleshooting)
