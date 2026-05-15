# Windows Firewall and LAN Mode

> **Type:** Runbook · **Audience:** Operators installing MCOS on a new host or troubleshooting LAN connectivity. · **Version:** v0.11.0-alpha.1

MCOS exposes two logically distinct network surfaces. Both run inside `MasterControlServiceHost.exe`, scoped to the **Private** and **Domain** firewall profiles only. Neither surface should be reachable from a **Public** profile — that is a misconfiguration, not a supported posture.

---

## Trust model

| Surface | Audience | Auth | Trust | Default port |
|---|---|---|---|---|
| MCP Gateway | LAN AI clients | `auth=none` | `trust=lan` | TCP 8080 |
| Admin / operator | Host operator + dashboard | `auth=none` (LAN-trusted) | `trust=lan` | TCP 7300 |
| UDP discovery beacon | LAN AI clients | n/a | `trust=lan` | UDP 7301 |
| DNS-SD / mDNS | LAN AI clients | n/a | `trust=lan` | UDP 5353 |

Trust is enforced at the **network layer** (Windows Firewall profile scoping), not the application layer. The LAN-trust posture established in [ADR-001](ADR-001-lan-client-control-plane) and [ADR-002](ADR-002-gateway-first-mcp-realignment) is load-bearing — application-layer auth is deferred to the retail build.

---

## Firewall state decision tree

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart TD
    classDef core fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef gov fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;
    classDef store fill:#0a0a1a,stroke:#5a00e8,color:#d4c4ff;

    Start([New MCOS install]):::core
    RuleCheck{Get-NetFirewallRule\nDisplayName MCOS * found?}:::core
    AllFour{All 4 rules present\nTCP 7300 8080\nUDP 5353 7301?}:::core
    ProfCheck{Rules scoped to\nPrivate and Domain only?}:::core
    PubCheck{LAN NIC on Public profile?}:::gov

    OK[Firewall posture correct]:::pool
    AddRules[Run one-shot apply block below]:::core
    FixProfile[Add Private or Domain to rules\nRemove Public scoping if present]:::core
    ReclassNIC[Reclassify NIC to Private in\nSettings - Network - Properties\nor set mcos.json bindAddress to LAN NIC]:::gov

    Start --> RuleCheck
    RuleCheck -->|no rules| AddRules
    RuleCheck -->|rules found| AllFour
    AllFour -->|no| AddRules
    AllFour -->|yes| ProfCheck
    ProfCheck -->|no| FixProfile
    ProfCheck -->|yes| PubCheck
    PubCheck -->|yes| ReclassNIC
    PubCheck -->|no| OK
```

---

## One-shot apply (recommended)

Run from any non-elevated PowerShell. A UAC prompt appears, rules are applied in the elevated child shell, then the parent shell prints the verification table.

```powershell
$prog = 'C:\Program Files\Master Control Orchestration Server\MasterControlServiceHost.exe'
$rules = @(
  @{ Name = 'MCOS - Operator Surface (LAN)';  Protocol = 'TCP'; Port = 7300 },
  @{ Name = 'MCOS - MCP Gateway (LAN)';       Protocol = 'TCP'; Port = 8080 },
  @{ Name = 'MCOS - Discovery Beacon (LAN)';  Protocol = 'UDP'; Port = 7301 },
  @{ Name = 'MCOS - DNS-SD / mDNS (LAN)';     Protocol = 'UDP'; Port = 5353 }
)
$inner = $rules | ForEach-Object {
    "New-NetFirewallRule -DisplayName '$($_.Name)' -Direction Inbound -Action Allow ` " +
    " -Protocol $($_.Protocol) -LocalPort $($_.Port) -Profile Private,Domain ` " +
    " -Program '$prog' | Out-Null ; Write-Host 'Created: $($_.Name)'"
}
$tmp = [IO.Path]::ChangeExtension([IO.Path]::GetTempFileName(), '.ps1')
$inner -join "`n" | Set-Content -LiteralPath $tmp -Encoding UTF8
Start-Process powershell -ArgumentList '-NoProfile','-ExecutionPolicy','Bypass','-File',$tmp -Verb RunAs -Wait
Remove-Item -LiteralPath $tmp -Force
Get-NetFirewallRule -DisplayName 'MCOS *' | Format-Table DisplayName, Enabled, Direction, Action -AutoSize
```

---

## Individual rules (elevated PowerShell)

Adjust `LocalPort` values if you have edited the defaults in `mcos.json`.

### TCP 8080 — MCP Gateway

```powershell
New-NetFirewallRule `
  -DisplayName "MCOS - MCP Gateway (LAN)" `
  -Direction Inbound -Action Allow `
  -Protocol TCP -LocalPort 8080 `
  -Profile Private,Domain `
  -Program "C:\Program Files\Master Control Orchestration Server\MasterControlServiceHost.exe"
```

The in-process `NativeHttpSysGatewayAdapter` binds this port at startup. No external binary is involved — the gateway lives inside `MasterControlServiceHost.exe`.

### TCP 7300 — Admin / operator surface

```powershell
New-NetFirewallRule `
  -DisplayName "MCOS - Operator Surface (LAN)" `
  -Direction Inbound -Action Allow `
  -Protocol TCP -LocalPort 7300 `
  -Profile Private,Domain `
  -Program "C:\Program Files\Master Control Orchestration Server\MasterControlServiceHost.exe"
```

Serves the browser dashboard (`/`) and the full admin REST API (`/api/*`). Binds unconditionally on service start.

### UDP 5353 — DNS-SD / mDNS

```powershell
New-NetFirewallRule `
  -DisplayName "MCOS - DNS-SD / mDNS (LAN)" `
  -Direction Inbound -Action Allow `
  -Protocol UDP -LocalPort 5353 `
  -Profile Private,Domain `
  -Program "C:\Program Files\Master Control Orchestration Server\MasterControlServiceHost.exe"
```

Win32 `DnsServiceRegister` / `DnsServiceBrowse` bind UDP 5353. Without this rule MCOS advertises but no LAN client receives the service record. If Bonjour / mDNSResponder is already installed on the host it may own a conflicting rule — that is acceptable; both rules allow traffic on the same port.

### UDP 7301 — Discovery beacon

```powershell
New-NetFirewallRule `
  -DisplayName "MCOS - Discovery Beacon (LAN)" `
  -Direction Inbound -Action Allow `
  -Protocol UDP -LocalPort 7301 `
  -Profile Private,Domain `
  -Program "C:\Program Files\Master Control Orchestration Server\MasterControlServiceHost.exe"
```

The UDP JSON broadcast beacon (`mcos.json::beaconPort`, default 7301) is a fallback for clients that cannot use DNS-SD. Modern clients prefer DNS-SD; the beacon keeps older tooling working.

---

## Verification

```powershell
# On the MCOS host — confirm rules exist
Get-NetFirewallRule -DisplayName 'MCOS *' |
  Select-Object DisplayName, Enabled, Profile, Action |
  Format-Table -AutoSize

# From another LAN host — test reachability
Test-NetConnection -ComputerName <mcos-host-ip> -Port 7300   # admin surface
Test-NetConnection -ComputerName <mcos-host-ip> -Port 8080   # MCP gateway

# DNS-SD browse (from Windows)
Resolve-DnsName -Name _mcos-mcp._tcp.local -Type PTR -LlmnrFallback
```

**Expected:** both `Test-NetConnection` calls return `TcpTestSucceeded: True` from a Private/Domain-profile LAN peer. A Public-profile machine should fail — if it succeeds, the NIC is misconfigured or the rules allow Public.

---

## Manual repair

If `Get-NetFirewallRule -DisplayName 'MCOS *'` returns nothing after install:

1. The MSI does not register firewall rules — this is by design (firewall policy is host-administration state, not product state).
2. Run the one-shot apply block above.
3. If `MasterControlServiceHost.exe` has been moved from `Program Files`, update the `-Program` path in each rule.

---

## LAN profile assignment

The `Private` and `Domain` profile restriction is the key enforcement point. If a LAN NIC is classified as `Public` in Windows:

- MCOS rules will not fire for traffic on that NIC.
- LAN clients will be unable to connect.
- Fix: open **Settings > Network > Properties** for the NIC and change to **Private**, or use:

```powershell
# Identify the interface index of the LAN NIC, then:
Set-NetConnectionProfile -InterfaceIndex <idx> -NetworkCategory Private
```

Alternatively, bind MCOS to a specific LAN NIC IP using `bindAddress` in `mcos.json`:

```json
{
  "bindAddress": "192.168.1.10",
  "mcpGateway": { "listenHost": "192.168.1.10" }
}
```

This scopes both listeners to a single interface, making the Public/Private profile irrelevant for the other NICs.

---

## Cleanup on uninstall

The MSI uninstaller does **not** remove firewall rules. To clean up after uninstalling MCOS:

```powershell
Get-NetFirewallRule -DisplayName 'MCOS *' | Remove-NetFirewallRule
```

---

## Related pages

[Architecture](Architecture) · [ADR-002](ADR-002-gateway-first-mcp-realignment) · [ADR-001](ADR-001-lan-client-control-plane) · [Packaging and MSI](Packaging-and-Gateway-Binary) · [LAN Discovery](LAN-Discovery) · [Infrastructure](Infrastructure) · [Troubleshooting](Troubleshooting)
