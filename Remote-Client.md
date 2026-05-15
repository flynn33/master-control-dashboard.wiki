# Remote Client

> **Type:** Runbook · **Audience:** Operators accessing MCOS from a LAN peer that is not the host machine · **Version:** v0.11.0-alpha.1

![auth](https://img.shields.io/badge/auth-none%20%28trusted%20LAN%29-00f6ff?style=flat-square)
![shell](https://img.shields.io/badge/priority%20surface-WinUI%20Shell%20via%20RDP-5a00e8?style=flat-square)
![browser](https://img.shields.io/badge/browser%20dashboard-http%3A%2F%2FHOST%3A7300%2F-1cf2c1?style=flat-square)
![discovery](https://img.shields.io/badge/discovery-DNS--SD%20%2B%20UDP%20beacon-ff00d9?style=flat-square)

MCOS runs as a Windows service on a dedicated host. Operators and AI clients on other LAN machines connect to it over the local network. This page covers the operator-side remote access paths: RDP into the host, direct browser dashboard access, and LAN AI client connection.

**WinUI Shell is the priority operator surface.** For any feature that could land in either the shell or the browser dashboard, the shell is preferred. Operators who run RDP sessions into the MCOS host get the full native experience without needing a browser.

---

## Remote access topology

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart TB
    classDef accent fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef ext fill:#031827,stroke:#5AE8FF,color:#A8DCFF;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef gov fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;
    classDef store fill:#0a0a1a,stroke:#5a00e8,color:#d4c4ff;

    subgraph HOST[MCOS Host - Windows 11]
        SVC[MasterControlServiceHost.exe]:::accent
        SHELL[MasterControlShell.exe<br/>WinUI Shell - priority surface]:::pool
        GW[MCP Gateway<br/>0.0.0.0:8080 /mcp]:::accent
        ADM[Admin HTTP<br/>0.0.0.0:7300 /api]:::accent
        DISC[DNS-SD + UDP beacon<br/>LAN discovery]:::pool
        SVC --> GW
        SVC --> ADM
        SVC --> DISC
    end

    subgraph LAN[LAN Peers]
        OP_RDP[Operator - RDP client<br/>port 3389]:::gov
        OP_BR[Operator - LAN browser<br/>http://HOST:7300/]:::ext
        CC[Claude Code - LAN AI client]:::ext
        CX[Codex / Grok / ChatGPT]:::ext
        GN[Generic MCP client]:::ext
    end

    OP_RDP -->|RDP port 3389| HOST
    OP_BR -->|TCP port 7300| ADM
    CC -->|DNS-SD discovery then TCP 8080| GW
    CX -->|TCP 8080| GW
    GN -->|TCP 8080| GW

    SHELL -.->|local REST+SSE| ADM
```

---

## Access paths

### Path 1 — RDP into the host (priority)

The operator RDPs into the MCOS host and uses the **WinUI Shell** (`MasterControlShell.exe`) directly. This is the recommended path for day-to-day administration.

**Prerequisites:**

- RDP enabled on the MCOS host (`System Properties → Remote` or `Set-ItemProperty "HKLM:\System\CurrentControlSet\Control\Terminal Server" -Name fDenyTSConnections -Value 0`)
- Port 3389 open through the host's Windows Firewall or network firewall
- Operator account with Remote Desktop Users membership

**After connecting:**

Launch `MasterControlShell.exe` from the Start Menu shortcut **Master Control — Shell** or the Desktop shortcut. The shell connects to `http://localhost:7300/` automatically.

---

### Path 2 — Browser dashboard from a LAN peer

Any browser on the LAN can reach the dashboard directly without RDP.

**URL:** `http://MCOS_HOST_IP:7300/`

**Discovery:** If you do not know the host IP, the Start Menu shortcut **Browser Dashboard (Remote)** on the host displays the LAN IP URL for copying. Alternatively:

```powershell
# On the MCOS host — show the LAN IP the service is bound to
Invoke-RestMethod http://localhost:7300/api/discovery | Select-Object -ExpandProperty lanIp
```

Or use DNS-SD/mDNS discovery from a LAN peer (see below).

---

### Path 3 — LAN AI client connection

LAN AI clients (Claude Code, Codex, Grok, ChatGPT connector, generic MCP) connect to the MCP Gateway on port 8080. They discover MCOS via DNS-SD or by reading an onboarding profile.

**DNS-SD service types:**

| Service type | Purpose |
|---|---|
| `_mcos._tcp.local` | Primary MCOS service record |
| `_mcos-mcp._tcp.local` | MCP Gateway endpoint |
| `_mcos-onboarding._tcp.local` | Onboarding profile endpoint |

**TXT record fields advertised:**

```
product=MCOS
role=mcp-gateway
gateway=native
mcp_path=/mcp
config_path=/api/onboarding
governance_path=/api/governance/bundles
protovers=2025-03-26
auth=none
trust=lan
clu=true
forsetti=true
```

After discovering the host, a client fetches its onboarding profile:

```bash
curl http://MCOS_HOST:7300/api/onboarding/claude-code
```

The profile contains the gateway MCP URL, governance bundle URL, transport type, and trust model.

---

## LAN firewall checklist

Both Windows Firewall and any network-level firewall between the peer and the host must permit these ports.

| Port | Protocol | Direction | Service |
|---|---|---|---|
| **8080** | TCP | Inbound to host | MCP Gateway — AI client connections |
| **7300** | TCP | Inbound to host | Admin HTTP — browser dashboard + operator API |
| **3389** | TCP | Inbound to host | RDP — operator remote desktop (if using Path 1) |
| **5353** | UDP | Multicast | mDNS / DNS-SD — LAN discovery |
| **Beacon port** | UDP | Inbound to host | MCOS UDP JSON beacon (configurable, default varies) |

### Verify Windows Firewall rules

```powershell
# Check MCOS-named rules exist
Get-NetFirewallRule -DisplayName 'MCOS *' | Select DisplayName, Enabled, Direction, Action

# Expected rules
# MCOS MCP Gateway (TCP 8080 inbound)
# MCOS Admin HTTP (TCP 7300 inbound)
# MCOS LAN Discovery (UDP 5353 multicast)
```

If the rules are missing, the bootstrapper can add them:

```powershell
MasterControlBootstrapper.exe firewall-rules --add
```

Or from the WinUI Shell: Settings section → Windows Firewall → Add Rules.

---

## Browser dashboard URL discovery

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart TD
    classDef accent fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef gov fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;
    classDef ext fill:#031827,stroke:#5AE8FF,color:#A8DCFF;

    WANT[Operator wants dashboard URL]:::accent

    DNS{DNS-SD browser available<br/>on LAN peer?}:::accent
    BROWSE[Browse _mcos._tcp.local<br/>read TXT browserPort field]:::pool
    KNOWN{Host IP already known?}:::accent
    DIRECT[Navigate to http://HOST_IP:7300/]:::pool
    RDP_PATH{RDP access to host?}:::accent
    SHORTCUT[Use Start Menu shortcut<br/>Browser Dashboard Remote<br/>copy the displayed URL]:::ext
    DISCO[curl http://HOST:7300/api/discovery<br/>read lanIp + browserPort]:::ext
    FAIL[Ask the host operator for the IP]:::gov

    WANT --> DNS
    DNS -->|yes| BROWSE
    DNS -->|no| KNOWN
    KNOWN -->|yes| DIRECT
    KNOWN -->|no| RDP_PATH
    RDP_PATH -->|yes| SHORTCUT
    RDP_PATH -->|no| DISCO
    DISCO -->|unreachable| FAIL
```

---

## RDP vs browser: when to use each

| Situation | Recommended path |
|---|---|
| Day-to-day administration | RDP + WinUI Shell |
| Quick health check from another machine | Browser dashboard at `http://HOST:7300/` |
| AI client onboarding (Claude Code on another machine) | Browser dashboard or API directly |
| Feature work that could land in either surface | WinUI Shell — it is always the priority |
| Host is headless / no RDP license | Browser dashboard only |
| Diagnosing RDP or shell connectivity issues | Browser dashboard as fallback |

---

## Security posture on the LAN

MCOS operates under the `auth=none, trust=lan` model defined in ADR-001 and ADR-002 §1:

- No application-layer authentication is required on the MCP Gateway (port 8080) or the Admin HTTP surface (port 7300).
- Trust is enforced at the **network layer** — firewall rules define who can reach the host.
- CLU/Forsetti governance gates privileged mutations at the route layer; it does not gate basic connectivity.
- LAN-trust application-layer auth (item 8 from the operator audit) is deferred indefinitely to the retail build.

**Operator responsibility:** scope the Windows Firewall rules to the specific LAN subnet. Do not expose port 7300 or 8080 to untrusted networks. RDP (port 3389) follows the same principle.

```powershell
# Scope MCOS Admin HTTP to your LAN subnet only
Set-NetFirewallRule -DisplayName 'MCOS Admin HTTP' -RemoteAddress '192.168.1.0/24'

# Scope MCP Gateway to your LAN subnet only
Set-NetFirewallRule -DisplayName 'MCOS MCP Gateway' -RemoteAddress '192.168.1.0/24'
```

---

## Related pages

[Dashboard](Dashboard) · [Windows Firewall & LAN Mode](Windows-Firewall-LAN-Mode) · [LAN Discovery](LAN-Discovery) · [Onboarding](Onboarding) · [Architecture](Architecture) · [Quick Start](Quick-Start) · [Troubleshooting](Troubleshooting) · [Governance](Governance)
