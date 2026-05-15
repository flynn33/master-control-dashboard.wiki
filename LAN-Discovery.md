# LAN Discovery

> **Type:** Reference · **Audience:** Operators verifying LAN presence and integrators building discovery-aware clients · **Version:** v0.11.0-alpha.1

MCOS advertises itself on the LAN through two parallel mechanisms: **DNS-SD service registration** via Win32 `DnsServiceRegister` (the Bonjour-compatible path) and a **UDP JSON beacon** on port 7301. Both surfaces broadcast the same canonical discovery information. The HTTP endpoint `GET /api/discovery` returns the same payload on demand for operators and dashboards that already know the host address.

> **LAN-trust posture:** DNS-SD and the beacon advertise `auth=none, trust=lan`. Clients confirm the trust posture from the TXT record or JSON payload before sending any traffic. No credentials are exchanged during discovery.

---

## Discovery surface map

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart LR
    classDef core fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef ext fill:#031827,stroke:#5AE8FF,color:#A8DCFF;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef gov fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;

    subgraph MCOS[MCOS host - advertises via]
        direction TB
        DNSSD["DNS-SD\nDnsServiceRegister\nmDNS UDP 5353\n3 service types"]:::core
        Beacon["UDP beacon\nBroadcast 255.255.255.255:7301\nJSON payload every N seconds"]:::core
        HTTP["GET /api/discovery\nHTTP :7300\nOn-demand operator pull"]:::core
        WK["GET /.well-known/mcos.json\nHTTP :7300\nClient-facing discovery URL"]:::core
    end

    subgraph Peers[LAN peer probe methods]
        direction TB
        Apple["macOS / Linux\ndns-sd -B\navahi-browse"]:::ext
        WinMDNS["Windows with Bonjour\nResolve-DnsName PTR\nBonjour Browser"]:::ext
        WinBeacon["Windows without mDNS\nUDP listener on 7301"]:::ext
        Manual["Operator knowing host IP\nGET /api/discovery\nor /.well-known/mcos.json"]:::ext
    end

    DNSSD -.-> Apple
    DNSSD -.-> WinMDNS
    Beacon -.-> WinBeacon
    HTTP -.-> Manual
    WK -.-> Apple
    WK -.-> WinMDNS
```

Use DNS-SD for zero-config discovery on Apple and Linux peers, or on Windows peers that have Bonjour installed. Fall back to the UDP beacon on Windows peers without mDNS capability. Use `GET /api/discovery` or `/.well-known/mcos.json` when the host IP is already known.

---

## DNS-SD service registration

MCOS registers three Bonjour-compatible service types on startup via `Win32 DnsServiceRegister`:

| Service type | Advertises | Port |
| --- | --- | --- |
| `_mcos._tcp.local` | MCOS operator surface | `7300` |
| `_mcos-mcp._tcp.local` | MCP gateway — what AI clients connect to | `8080` |
| `_mcos-onboarding._tcp.local` | Onboarding profile base URL | `7300` |

### TXT record fields

All three registrations carry TXT records. Fields relevant to clients are listed below:

| TXT field | Value | Notes |
| --- | --- | --- |
| `product` | `MCOS` | Product identifier |
| `role` | `mcp-gateway` | Role tag for the MCP service type; `mcp-gateway-host` on the operator type |
| `gateway` | `native` | Substrate — reflects v0.11.0 HTTP.sys native adapter |
| `mcp_path` | `/mcp` | Path component of the MCP URL |
| `config_path` | `/api/onboarding` | Base path for onboarding profiles |
| `governance_path` | `/api/governance/bundles` | Base path for CLU/Forsetti governance bundles |
| `protovers` | `2025-03-26` | MCP protocol revision date |
| `auth` | `none` | No app-layer authentication |
| `trust` | `lan` | LAN-trust posture |
| `clu` | `true` | CLU governance is active |
| `forsetti` | `true` | Forsetti compliance is active |

> **Note:** The `gateway=native` TXT field reflects the v0.11.0 substrate change. Peers that cached earlier TXT records containing `gateway=mcpjungle` should re-browse after the host upgrades — the stale record disappears when the previous service registration expires.

---

## LAN peer discovery — DNS-SD sequence

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
sequenceDiagram
    autonumber
    participant Peer as LAN peer (macOS / Linux)
    participant mDNS as mDNS multicast UDP 5353
    participant MCOS as MCOS host

    Peer->>mDNS: browse _mcos-mcp._tcp.local
    mDNS->>MCOS: PTR query
    MCOS-->>mDNS: PTR response\n(mcos-instanceId._mcos-mcp._tcp.local)
    mDNS-->>Peer: PTR record

    Peer->>mDNS: resolve SRV + TXT for instance
    MCOS-->>mDNS: SRV(host, port=8080) + TXT(auth=none, trust=lan, ...)
    mDNS-->>Peer: SRV + TXT records

    Peer->>MCOS: GET /.well-known/mcos.json (resolved host:7300)
    MCOS-->>Peer: DiscoveryDocument\n(gatewayMcpUrl, governanceBundleUrl, onboardingPaths)

    Peer->>MCOS: GET /api/onboarding/claude-code
    MCOS-->>Peer: OnboardingProfile + configSnippet

    note over Peer: Client configures itself from the snippet.\nNo operator intervention needed for capable clients.
```

---

## UDP beacon

A `BeaconService` broadcasts the discovery document over UDP on a configurable interval.

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
sequenceDiagram
    autonumber
    participant Beacon as BeaconService
    participant Disc as DiscoveryService
    participant LAN as UDP broadcast 255.255.255.255:7301

    loop Every N seconds
        Beacon->>Disc: currentDocument()
        Disc-->>Beacon: DiscoveryDocument
        Beacon->>Beacon: stamp generatedAtUtc + serverIpAddress
        Beacon->>LAN: sendto(broadcast, 7301, JSON payload)
    end
```

**Port:** UDP 7301 (configurable via `cfg.discovery.beaconPort`).

**Disable the beacon** if LAN broadcast traffic is undesirable — DNS-SD continues independently:

```powershell
$cfg = Invoke-RestMethod http://localhost:7300/api/config
$cfg.discovery.beaconEnabled = $false
Invoke-RestMethod -Method POST -Uri http://localhost:7300/api/config `
  -Body ($cfg | ConvertTo-Json -Depth 12 -Compress) -ContentType 'application/json'
```

> **Warning:** `POST /api/config` replaces the entire document. Always GET first, mutate in memory, then POST the full object. See [Configuration](Configuration) for the GET-mutate-POST pattern.

---

## `GET /api/discovery` — JSON beacon endpoint

Returns the full discovery payload including live gateway state and beacon metadata. Used by the dashboard and operators when the host IP is already known.

```powershell
Invoke-RestMethod http://localhost:7300/api/discovery | ConvertTo-Json -Depth 6
```

Key fields in the response:

| Field | Value in v0.11.0-alpha.1 |
| --- | --- |
| `product` | `MCOS` |
| `role` | `mcp-gateway-host` |
| `trust` | `lan` |
| `auth` | `none` |
| `capabilities[]` | `mcp-gateway, native-adapter, dns-sd, udp-beacon, forsetti-governance, clu, mcp-2025-03-26` |
| `gateway.state` | Live value from `IMcpGateway.CurrentStatus()` |
| `gateway.mcpUrl` | `http://<host>:8080/mcp` |
| `onboarding.paths[]` | URLs for all five client-type profiles |

`GET /.well-known/mcos.json` returns the same document with per-request beacon fields (`generatedAtUtc`, `serverIpAddress`) stripped — that is the canonical client-facing discovery URL.

---

## Peer probe commands

### macOS

```bash
# Browse for all MCOS service types
dns-sd -B _mcos-mcp._tcp
dns-sd -B _mcos._tcp

# Resolve a specific instance
dns-sd -L "mcos-<instanceId>" _mcos-mcp._tcp local
```

### Linux (avahi-utils)

```bash
avahi-browse _mcos-mcp._tcp
avahi-resolve --name mcos-<instanceId>._mcos-mcp._tcp.local
```

### Windows

```powershell
# PTR lookup — requires Bonjour / mDNS responder
Resolve-DnsName -Name _mcos-mcp._tcp.local -Type PTR -LlmnrFallback

# Test TCP reachability directly
Test-NetConnection -ComputerName <mcos-host-ip> -Port 8080

# Pull the discovery document (when host IP is known)
Invoke-RestMethod http://<mcos-host>:7300/api/discovery | ConvertTo-Json -Depth 6
```

### Generic UDP beacon listener (Python — Windows peers without mDNS)

```python
import socket, json
s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
s.bind(('', 7301))
data, addr = s.recvfrom(65535)
print(json.loads(data))
```

Expected output includes `product=MCOS`, `auth=none`, `trust=lan`, and the live gateway URL.

---

## Instance ID and DNS-SD label

Every MCOS host gets a stable `instanceName` written into `mcos.config.json` on first run. This value is used as the DNS-SD instance label so multiple MCOS hosts on the same LAN do not collide.

Override to a recognizable name:

```powershell
$cfg = Invoke-RestMethod http://localhost:7300/api/config
$cfg.instanceName = 'mcos-eng-lab-1'
Invoke-RestMethod -Method POST -Uri http://localhost:7300/api/config `
  -Body ($cfg | ConvertTo-Json -Depth 12 -Compress) -ContentType 'application/json'
Restart-Service MasterControlOrchestrationServer
```

After restart, peers browse `mcos-eng-lab-1._mcos._tcp.local`.

---

## Firewall requirements

| Traffic | Protocol / Port | Profile |
| --- | --- | --- |
| mDNS (DNS-SD) | UDP 5353 inbound | Private, Domain |
| UDP beacon | UDP 7301 inbound | Private, Domain |
| MCP gateway | TCP 8080 inbound | Private, Domain |
| Admin surface | TCP 7300 inbound | Private, Domain |

The MSI installer's "Configure Windows Firewall rules" checkbox creates four `MCOS *` rules covering all of the above. If the checkbox was skipped, apply them manually — see [Windows-Firewall-LAN-Mode](Windows-Firewall-LAN-Mode).

> **Warning:** Without inbound UDP 5353, `DnsServiceRegister` sends announcements but peers cannot resolve PTR queries. DNS-SD appears to work from the host but is invisible to LAN peers.

---

## Win32 API path

MCOS uses the following Win32 DNS-SD sequence to register services:

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart TB
    classDef core fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;

    Boot[Service startup]:::core
    Build["Build DNS_SERVICE_INSTANCE\nper service type\n(3 types total)"]:::core
    TXT["Populate TXT record fields\nfrom live config + gateway state"]:::core
    Reg["DnsServiceRegister(\nDNS_SERVICE_INSTANCE,\ncallback, context)"]:::core
    Running["Service registered\nResponding to mDNS PTR queries"]:::pool
    Stop["Service shutdown\nDnsServiceDeRegister()"]:::core

    Boot --> Build
    Build --> TXT
    TXT --> Reg
    Reg --> Running
    Running --> Stop
```

The registration callback updates the MCOS internal discovery state. If `DnsServiceRegister` fails (e.g. Bonjour service not running on the host), MCOS logs the error to `runtime/events.jsonl` and continues — the UDP beacon remains active as the fallback.

---

## Troubleshooting discovery

| Symptom | Likely cause | Check |
| --- | --- | --- |
| `dns-sd -B` returns nothing | UDP 5353 blocked or service not running | `Get-Service MasterControlOrchestrationServer`; check firewall |
| PTR resolves but SRV fails | Instance ID collision with another mDNS host | Check `instanceName` in config; rename if needed |
| `GET /api/discovery` returns 200 but peer cannot browse | Public network profile active | `Get-NetConnectionProfile`; reclassify to Private |
| UDP beacon not received on peer | UDP 7301 blocked or `beaconEnabled=false` | Check firewall rule; verify `cfg.discovery.beaconEnabled` |
| TXT shows `gateway=mcpjungle` | Stale DNS-SD registration from pre-v0.11.0 | Restart MCOS service to re-register with updated TXT |
| `/.well-known/mcos.json` returns wrong IP | Multi-homed host; auto-detect picked wrong NIC | Set `activeProfile.preferredBindAddress` to the correct LAN IP |

See [Troubleshooting](Troubleshooting) for the full discovery diagnosis chain.

---

## Related pages

[Onboarding](Onboarding) · [Configuration](Configuration) · [LAN-Clients](LAN-Clients) · [Gateway](Gateway) · [Windows-Firewall-LAN-Mode](Windows-Firewall-LAN-Mode) · [Architecture](Architecture) · [Troubleshooting](Troubleshooting)
