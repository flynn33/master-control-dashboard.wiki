# TLS and HTTPS

> **Type:** Runbook · **Audience:** Operator enabling HTTPS on the MCP gateway · **Version:** v0.11.0-alpha.2

`v0.11.0-alpha.2` adds **optional TLS dual-bind on the MCP gateway**. When `cfg.mcpGateway.tlsEnabled=true` the runtime registers a second URL prefix `https://+:tlsListenPort/` on the same HTTP.sys URL group + request queue as the existing `http://+:listenPort/`. The same handler serves both prefixes — no per-route plumbing changes.

This page is the operator runbook for enabling HTTPS. The architectural rationale (LAN-trust posture, gateway-only TLS scope, deferred admin-listener TLS) lives in [ADR-001](ADR-001-lan-client-control-plane) and the [Gateway](Gateway) page.

---

## Why HTTPS on a "trusted LAN" host

LAN trust is the project's authentication posture — the network itself decides who can reach MCOS. **TLS is a separate concern: it's a transport requirement of modern MCP clients.** ChatGPT connector-edge, Claude.ai's web MCP surface, security-conscious browser extensions, and corporate proxy rules at increasingly many shops simply refuse to connect to plain `http://` URLs. Without HTTPS, those clients see MCOS as unreachable even when the LAN is fine and the gateway is healthy on `http://host:8080/mcp`.

`v0.11.0-alpha.2` adds the HTTPS dual-bind to fix that without touching the auth posture: the gateway gets `auth=none, trust=lan` over both HTTP and HTTPS.

---

## What the runtime does

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart LR
    classDef host fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef ext  fill:#031827,stroke:#5AE8FF,color:#A8DCFF;
    classDef store fill:#0a0a1a,stroke:#5a00e8,color:#d4c4ff;
    classDef good  fill:#031a14,stroke:#1cf2c1,color:#a8efe0;

    Client[LAN AI client]:::ext
    HTTP["http://host:8080/mcp - existing"]:::host
    HTTPS["https://host:8443/mcp - new in alpha.2"]:::good

    URLGroup[HTTP.sys URL group]:::host
    Queue[HTTP.sys request queue]:::host
    Handler["NativeHttpSysGatewayAdapter::serveLoop"]:::host
    Cert[(LocalMachine\My cert<br/>bound via netsh)]:::store

    Client -->|plain HTTP| HTTP
    Client -->|TLS| HTTPS

    HTTP --> URLGroup
    HTTPS --> URLGroup
    HTTPS -.->|SSL terminate| Cert
    URLGroup --> Queue
    Queue --> Handler
```

Two URL prefixes go into one URL group, route to one request queue, served by one handler. SSL termination is the OS's job — HTTP.sys reads the cert that the operator bound to `ip:tlsListenPort` via `netsh http add sslcert` and handles the TLS handshake before requests reach the handler.

---

## Three-step enable (most common)

From an **elevated PowerShell** on the MCOS host:

```powershell
# 1. Provision the cert + bind + open firewall + restart service.
cd 'C:\Program Files\Master Control Orchestration Server'
scripts\Configure-LocalServerCert.ps1 -RestartService

# 2. Edit %PUBLIC%\Documents\Master Control Orchestration Server\config\mcos.config.json,
#    merge the snippet the script printed into the mcpGateway block:
#      "tlsEnabled": true,
#      "tlsListenPort": 8443,
#      "tlsCertThumbprint": "<SHA1 the script printed>"
#    Then restart the service (the script's -RestartService already did it once;
#    a second restart picks up the new config).
Restart-Service MasterControlProgram

# 3. Verify the dual-bind is live.
(Invoke-RestMethod http://127.0.0.1:7300/api/gateway/status).message
# Expected: "...listening on http://...:8080/mcp (+ TLS dual-bind on https://...:8443/mcp)..."

Invoke-RestMethod -SkipCertificateCheck https://127.0.0.1:8443/health
# Expected: 200 OK with the gateway health doc.
```

That's it. Existing HTTP tooling keeps working on 8080; strict clients use 8443.

---

## What `Configure-LocalServerCert.ps1` actually does

| Step | Side effect |
|---|---|
| 1 | Generates a self-signed cert in `Cert:\LocalMachine\My` with: `CN=MCOS-LocalServer`, SANs covering `localhost`, machine hostname, `127.0.0.1`, every non-loopback IPv4 on the host. Validity: 5 years. EKU: Server Authentication. RSA 2048. |
| 2 | Exports the public-key portion to `%PUBLIC%\Documents\Master Control Orchestration Server\certs\mcos-server-public.cer` (DER, no private key). |
| 3 | Runs `netsh http delete sslcert ipport=0.0.0.0:8443` (idempotent — silent if nothing was there). |
| 4 | Runs `netsh http add sslcert ipport=0.0.0.0:8443 certhash=<thumb> appid={F1C3B7E8-...}` so HTTP.sys terminates SSL on that ip:port using the new cert. |
| 5 | Creates a Windows Firewall inbound rule named `MCOS MCP Gateway TLS (8443)` for TCP/8443 across all profiles. |
| 6 | (Optional, with `-RestartService`) Stops + starts `MasterControlProgram` so the runtime picks up the new URL prefix bind. |
| 7 | Prints the `mcos.config.json` snippet you need to enable `tlsEnabled` and record the thumbprint. |

The script is **idempotent** — re-running with the same `-CertSubject` re-uses an existing cert in the store instead of minting a new one. Re-binds the same thumbprint to the same ip:port.

### Parameters

| Parameter | Default | What it does |
|---|---|---|
| `-CertSubject` | `MCOS-LocalServer` | CN field on the cert. Re-running with the same value re-uses the existing cert. |
| `-TlsListenPort` | `8443` | Port the cert is bound to. Must match `cfg.mcpGateway.tlsListenPort`. |
| `-ListenIp` | `0.0.0.0` | IP literal in the netsh binding. `0.0.0.0` means all interfaces (matches the runtime's `https://+:PORT/` URL prefix). Use a specific IP to bind one interface only. |
| `-ValidityYears` | `5` | Cert validity period from today. |
| `-PublicCertExportDir` | `%PUBLIC%\Documents\Master Control Orchestration Server\certs` | Where the public-key `.cer` is exported for LAN clients to fetch. |
| `-RestartService` | _off_ | Restart `MasterControlProgram` after the binding is in place so the runtime picks up the new prefix. |

---

## Distributing trust to LAN clients

`Configure-LocalServerCert.ps1` exports the public-key `.cer` to a known operator-visible path. Distribute that file to every LAN client that needs to connect:

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8'}}}%%
flowchart LR
    classDef accent fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef ext fill:#031827,stroke:#5AE8FF,color:#A8DCFF;

    Cert["mcos-server-public.cer<br/>on the MCOS host"]:::accent
    Win[Windows client<br/>certmgr.msc]:::ext
    Mac[macOS client<br/>security add-trusted-cert]:::ext
    Lin[Linux client<br/>update-ca-trust]:::ext

    Cert -->|SMB / SCP / USB| Win
    Cert -->|SMB / SCP / USB| Mac
    Cert -->|SMB / SCP / USB| Lin
```

| Client OS | One-liner |
|---|---|
| **Windows** | Double-click `mcos-server-public.cer` → Install Certificate → Local Machine → Trusted Root Certification Authorities. Or scripted: `Import-Certificate -FilePath mcos-server-public.cer -CertStoreLocation Cert:\LocalMachine\Root`. |
| **macOS** | `sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain mcos-server-public.cer` |
| **Linux (Debian / Ubuntu)** | `sudo cp mcos-server-public.cer /usr/local/share/ca-certificates/mcos-server-public.crt && sudo update-ca-certificates` |
| **Linux (RHEL / Fedora)** | `sudo cp mcos-server-public.cer /etc/pki/ca-trust/source/anchors/ && sudo update-ca-trust extract` |

Per-machine, one-time, until the cert expires (5 years by default).

> **Heads-up — browser-only trust:** Chrome and Edge on Windows honor the system trust store. Firefox has its own store — import the `.cer` via `about:preferences#privacy` → Certificates → View Certificates → Authorities.

---

## What the onboarding profile now emits

Once `tlsEnabled=true` is in `mcos.config.json` and the service has been restarted, `GET /api/onboarding/<client-type>` automatically emits the HTTPS URL in the `.mcp.json` snippet:

```json
{
  "mcpServers": {
    "mcos": {
      "url": "https://192.168.1.7:8443/mcp",
      "transport": "streamable_http"
    }
  }
}
```

No code change in the client. Operators copy-paste the snippet exactly as the runtime serves it.

The same shift happens in `/api/discovery` and `/.well-known/mcos.json`:

```jsonc
{
  "gateway": {
    "type": "native",
    "mcpUrl":      "http://192.168.1.7:8080/mcp",
    "healthUrl":   "http://192.168.1.7:8080/health",
    "mcpUrlTls":   "https://192.168.1.7:8443/mcp",   // new in alpha.2
    "healthUrlTls":"https://192.168.1.7:8443/health",// new in alpha.2
    "tlsEnabled":  true,                              // new in alpha.2
    "state":       "running"
  },
  ...
}
```

Strict clients that fetch the well-known doc can branch on `gateway.tlsEnabled` and follow `mcpUrlTls`.

---

## Verification checklist

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8'}}}%%
flowchart TD
    classDef ok fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef bad fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;

    A[Configure-LocalServerCert ran with exit 0]:::ok
    B[netsh http show sslcert ipport=0.0.0.0:8443<br/>lists the cert]:::ok
    C[Get-NetFirewallRule -DisplayName 'MCOS MCP Gateway TLS *'<br/>returns a rule]:::ok
    D[/api/gateway/status message includes<br/>TLS dual-bind on https://...:8443/mcp]:::ok
    E[Invoke-RestMethod -SkipCertificateCheck<br/>https://127.0.0.1:8443/health returns 200]:::ok
    F[curl --cacert mcos-server-public.cer<br/>https://host:8443/mcp tools/list works from a LAN peer]:::ok

    A --> B --> C --> D --> E --> F
```

If any step fails, see [Troubleshooting § HTTPS doesn't work](Troubleshooting).

---

## Rollback

```powershell
scripts\Remove-LocalServerCert.ps1 -RestartService
# Optionally also delete the cert + exported .cer:
scripts\Remove-LocalServerCert.ps1 -DeleteCert -DeletePublicExport -RestartService
```

Then edit `mcos-server-public.cer.json` and set `cfg.mcpGateway.tlsEnabled=false`. The HTTPS prefix is unregistered on next service restart; HTTP fallback continues to serve on 8080 throughout.

---

## What is NOT in alpha.2

Honest scope:

- **Admin HTTP listener (port 7300) is still plain HTTP.** Internally it uses Winsock `SimpleHttpServer`, not HTTP.sys. Adding TLS there requires an SChannel handshake rewrite. Deferred to a follow-up.
- **No local-CA flow.** Each LAN client trusts the per-host self-signed cert once. A local CA so adding a new MCOS host doesn't re-trigger per-client trust is on the roadmap.
- **No cert auto-rotation.** Validity is 5 years. Re-running `Configure-LocalServerCert.ps1` will renew the cert but the operator must remember to.
- **No TLS on the UDP-7301 beacon.** The discovery beacon broadcasts an unencrypted JSON document. LAN trust posture treats this as acceptable for alpha.

App-layer auth remains intentionally deferred to retail per [ADR-001](ADR-001-lan-client-control-plane) — this iteration shipped *transport* TLS only.

---

## Related pages

[Gateway](Gateway) · [Configuration](Configuration) · [Quick-Start](Quick-Start) · [ADR-001](ADR-001-lan-client-control-plane) · [LAN Discovery](LAN-Discovery) · [Troubleshooting](Troubleshooting) · [Versions](Versions)
