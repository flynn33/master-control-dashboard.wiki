# Versions

> **Type:** Reference · **Audience:** Operators, release engineers · **Version:** `v0.11.0-alpha.1` · **Updated:** 2026-05-15

Version history, channel semantics, MSI ProductVersion mapping, and the single source of truth for the current release. The canonical version is always `VERSION.json` at the repo root. `CMakeLists.txt` reads it at configure time and writes `MasterControlVersion.h`. `Sync-RepositoryVersionBadges.ps1` keeps `README.md`, `vcpkg.json`, and three `.rc` VERSIONINFO files in sync.

**Current version:** `v0.11.0-alpha.1` — Internal Alpha channel. Built from tip `94cad65`. MSI ProductVersion `0.11.0.0` (retail tag; see MSI mapping caveat below). MSI filename: `MasterControlOrchestrationServer-v0.11.0-alpha.1-win-x64.msi` (23 MB).

---

## 1. Channel semantics

| Channel | Tag pattern | MSI ProductVersion | Meaning |
|---------|-------------|-------------------|---------|
| Internal Alpha | `v0.X.Y-alpha.N` | See caveat below | Internal testing; not for general deployment |
| Pre-release Beta | `v0.X.Y-beta.N` | See caveat below | Feature-complete, wider testing |
| Release Candidate | `v0.X.Y-rc.N` | `0.X.Y.N` | Final validation before retail |
| Retail | `v0.X.Y` | `0.X.Y.0` | Stable, operator-facing release |

### MSI ProductVersion mapping

MSI `ProductVersion` uses four parts: `MAJOR.MINOR.PATCH.BUILD`. Windows Installer sorts numerically across all four parts.

| Semver tag | MSI ProductVersion | Script handles? |
|------------|-------------------|-----------------|
| `v0.11.0` retail | `0.11.0.0` | Yes — retail → BUILD=0 |
| `v0.11.0-alpha.1` | `0.11.0.1` | Yes — `alpha.N` → BUILD=N |
| `v0.11.0-beta.2` | `0.11.0.2` | Yes — `beta.N` → BUILD=N |
| `v0.11.0-rc.7` | `0.11.0.7` | Yes — `rc.N` → BUILD=N |

The regex anchor in `installer\Build-Msi.ps1` is `^(?<major>\d+)\.(?<minor>\d+)\.(?<patch>\d+)(?:-(?:alpha\|beta\|rc)\.(?<build>\d+))?$`. Unknown pre-release prefixes (e.g. `-zeta.1`) and malformed inputs (e.g. `-alpha` with no ordinal) throw `"Unsupported package version format for MSI conversion"`.

> **Upgrade ordering trap:** Windows Installer sorts ProductVersion numerically. `v0.11.0-rc.1` maps to `0.11.0.1`, which is **higher** than retail `v0.11.0` (`0.11.0.0`). Installing retail `v0.11.0` over an installed `v0.11.0-rc.1` will be refused. To move from any pre-release to retail cleanly, either uninstall the pre-release first or advance to `v0.11.1+` (ProductVersion `0.11.1.0` — unambiguously newer than all `0.11.0.x`).

---

## 2. Single source of truth: VERSION.json

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart LR
    classDef core fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef store fill:#0a0a1a,stroke:#5a00e8,color:#d4c4ff;

    VJ["VERSION.json\ncurrent_version\ncurrent_tag\nreleased_at\nhistory[]"]:::core

    VJ -->|cmake configure| VH["MasterControlVersion.h\ngenerated header"]:::pool
    VJ -->|Sync-RepositoryVersionBadges.ps1| README["README.md badge text"]:::store
    VJ -->|Sync-RepositoryVersionBadges.ps1| VCPKG["vcpkg.json version-string"]:::store
    VJ -->|Sync-RepositoryVersionBadges.ps1| RC["3 x .rc VERSIONINFO files"]:::store
    VJ -->|Package script| MSI["MSI ProductVersion\nvia ConvertTo-MsiProductVersion"]:::pool
```

**Known limitation — README regex gap:** `Sync-RepositoryVersionBadges.ps1` does not handle multi-line badge blocks. Its regex only matches single-line badge patterns. After each version bump, hand-fix the multi-line badge block in `README.md` to match the new version strings.

### VERSION.json structure

```json
{
  "scheme": "semantic-versioning",
  "strategy": "minor-on-architecture-change",
  "current_version": "0.11.0-alpha.1",
  "current_tag": "v0.11.0-alpha.1",
  "released_at": "2026-05-15",
  "last_release_commit": "94cad65c8713523038d5c12b61cee3913dc15de7",
  "history": [
    {
      "version": "0.11.0-alpha.1",
      "tag": "v0.11.0-alpha.1",
      "released_at": "2026-05-15",
      "commit": "pending",
      "summary": "First internal alpha cut of the v0.11.0 line ...",
      "entries": []
    },
    {
      "version": "0.11.0",
      "tag": "v0.11.0",
      "released_at": "2026-05-15",
      "commit": "94cad65c8713523038d5c12b61cee3913dc15de7",
      "summary": "PHASE-14 Slice A diagnostics surface",
      "entries": []
    }
  ]
}
```

---

## 3. Phase timeline

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
gantt
    title MCOS Phase Timeline
    dateFormat YYYY-MM-DD
    axisFormat %b %Y

    section Foundation
    PHASE-00 Repo baseline + ADR-002     :done, p0, 2026-04-01, 1d
    PHASE-01 Provider-era cleanup        :done, p1, after p0, 1d

    section Gateway and Discovery
    PHASE-02 NativeHttpSys gateway       :done, p2, after p1, 2d
    PHASE-03 Bonjour LAN discovery       :done, p3, after p2, 1d

    section Onboarding and Governance
    PHASE-04 Onboarding profiles         :done, p4, after p3, 1d
    PHASE-05 CLU and Forsetti bundles    :done, p5, after p4, 1d

    section Worker Fabric
    PHASE-06 Managed worker pools        :done, p6, after p5, 2d
    PHASE-07 Lease routing + autoscaling :done, p7, after p6, 2d
    PHASE-08 Real-time telemetry         :done, p8, after p7, 1d

    section UI and Release
    PHASE-09 Tron dashboard realignment  :done, p9, after p8, 2d
    PHASE-10 Windows hardening + CI + MSI :done, p10, after p9, 2d
    PHASE-11 Native gateway evaluation   :done, p11, after p10, 1d

    section Operator Audit
    PHASE-12 Operator audit items 1-3    :done, p12, 2026-05-01, 5d
    PHASE-13 Operator audit items 4-7    :done, p13, after p12, 5d

    section Diagnostics
    PHASE-14 Slice A - 5 diag routes     :done, p14a, 2026-05-15, 1d
    PHASE-14 Slice B - bridge plugin     :active, p14b, after p14a, 7d
    PHASE-14 Slice C - WinUI panel       :p14c, after p14b, 5d
    PHASE-14 Slice D - browser tab       :p14d, after p14c, 5d
    PHASE-14 Slice E - SqliteStore       :p14e, after p14d, 7d
```

---

## 4. PHASE-00 to PHASE-14 crosswalk

| Phase | Description | First version |
|-------|-------------|---------------|
| PHASE-00 | Repo baseline; ADR-002 gateway-first realignment declared | v0.1.0 |
| PHASE-01 | Provider-era embedded-execution cleanup removed | v0.1.x |
| PHASE-02 | `NativeHttpSysGatewayAdapter` — HTTP.sys native gateway; MCPJungle retired | v0.6.0 |
| PHASE-03 | Bonjour / DNS-SD LAN discovery; UDP beacon | v0.6.0 |
| PHASE-04 | Onboarding profiles per client type | v0.6.0 |
| PHASE-05 | CLU + Forsetti governance bundle distributor | v0.6.0 |
| PHASE-06 | Managed endpoint pools; worker supervisor; Job Objects | v0.6.0 |
| PHASE-07 | Lease routing; sticky sessions; autoscaling | v0.6.0 |
| PHASE-08 | Real-time telemetry aggregator; activity ring | v0.6.0 |
| PHASE-09 | Tron dashboard realignment; WinUI Shell tile grids | v0.9.x–v0.10.x |
| PHASE-10 | Windows hardening; CI workflows; MSI packaging | v0.10.x |
| PHASE-11 | Native gateway evaluation; ADR-003 locked | v0.10.x |
| PHASE-12 | Operator audit items 1–3: reachability resync, SSE resume, droppedKeys | v0.10.15–v0.10.17 |
| PHASE-13 | Operator audit items 4–7: env-block, telemetry persistence, log rotation | v0.10.19–v0.10.21 |
| PHASE-14 Slice A | `/api/diagnostics/*` HTTP surface; 40-row boot self-test | v0.11.0 |
| PHASE-14 Slices B–E | MCP plugin tools; WinUI panel; browser tab; `SqliteDiagnosticsStore` | v0.11.x |

---

## 5. Version history — milestones

| Version | Date | Theme | Breaking changes |
|---------|------|-------|-----------------|
| `v0.11.0-alpha.1` | 2026-05-15 | PHASE-14 Slice A: 5 `/api/diagnostics/*` routes; 40-row boot self-test; NativeHttpSys final | 0 |
| `v0.10.21` | 2026-05-15 | Supervisor env-block fix; `events.jsonl` persistence for warn+; 50 MB log rotation | 0 |
| `v0.10.20` | 2026-05-15 | `droppedKeys` parity for 4 remaining POST routes; `/api/runtime/subagent-groups` | 0 |
| `v0.10.19` | 2026-05-15 | sqlite pool direct-binary path fix; `ListTools` cache refresh unconditional; `status` field override | 0 |
| `v0.10.18` | 2026-05-15 | npx pool seeds for memory / filesystem / sequential-thinking / chrome-devtools | 0 |
| `v0.10.17` | 2026-05-15 | `JsonStrictness.h`; `droppedKeys` on 3 POST routes | 0 |
| `v0.10.16` | 2026-05-15 | SSE `Last-Event-ID` + `?since=` resume on `/api/events` | 0 |
| `v0.10.15` | 2026-05-15 | `QueryParamParse.h` alias-aware param parsing; `?max=`/`?limit=`/`?count=`/`?n=`/`?top=` | 0 |
| `v0.10.14` | 2026-05-11 | Grok audit remediation: hardcoded paths removed, test build fix, doc cleanup | `.mcp.json` shape |
| `v0.10.13` | 2026-05-11 | `GET /api/supervisor/reachability-check`; Verify Endpoints button on Supervisor card | 0 |
| `v0.10.12` | 2026-05-11 | ChatGPT + Grok control cards; mutual-exclusion AI plugin slots; activity stream local timestamps | 0 |
| `v0.10.11` | 2026-05-11 | Legacy Runtime Endpoints ListView removed | 0 |
| `v0.10.10` | 2026-05-11 | MCP + Sub-Agent surfaces scoped to Runtime + Telemetry decks only | 0 |
| `v0.10.9` | 2026-05-11 | Runtime deck tile-grid visual parity with Telemetry deck | 0 |
| `v0.10.8` | 2026-05-11 | Supervisor config `mcpEndpoint` fix: LAN IP + correct gateway port | 0 |
| `v0.10.7` | 2026-05-11 | Telemetry deck tile-grid rewrite to SUB-AGENT GRID footer style | 0 |
| `v0.10.6` | 2026-05-11 | Telemetry compact density fix; sub-agent duplicate footer hide | 0 |
| `v0.10.x` | 2026-04–05 | `NativeHttpSysGatewayAdapter`; MCPJungle retired (ADR-003) | MCPJungle removed |
| `v0.9.91` | 2026-04 | Supervisor Wizard UI shipped | 0 |
| `v0.9.76` | 2026-04 | Supervisor Agent surface v1 | 0 |
| `v0.6.0` | 2026-05-01 | Gateway-First MCP Realignment PHASE-00 through PHASE-11 complete | Provider stack removed |
| `v0.5.0` | 2026-04-25 | LAN Client Control Plane (ADR-001) | Provider routes removed |
| `v0.2.0` | 2026-04-11 | Tron-density UX rework | 0 |
| `v0.1.x` | 2026-04 | Pre-rebuild dev releases | — |

---

## 6. Operator audit items status

Eight operator-identified audit items. Items 1–7 closed across v0.10.15–v0.11.0. Item 8 deferred indefinitely.

| # | Item | Status | Closed in |
|---|------|--------|-----------|
| 1 | MCP server reachable count drift (26 vs 21) | Closed | v0.11.0 |
| 2 | SSE resume protocol (`Last-Event-ID`) | Closed | v0.10.16 |
| 3 | POST body unknown-key diagnostic (`droppedKeys`) | Closed | v0.10.17 |
| 4 | Query-param alias parsing (`?limit=`, `?count=`, etc.) | Closed | v0.10.15 |
| 5 | Supervisor env-block honored in `CreateProcessW` | Closed | v0.10.21 |
| 6 | Telemetry persistence for warn+ events | Closed | v0.10.21 |
| 7 | Log rotation at 50 MB per component | Closed | v0.10.21 |
| 8 | LAN-trust app-layer auth | Deferred to retail | — |

> Item 8 is intentionally deferred. The current `auth=none, trust=lan` posture is by design for the alpha channel.

---

## 7. Version bump operator runbook

```powershell
# 1. Edit VERSION.json — update current_version, current_tag, released_at
#    Add entry to history[] (commit hash filled after commit)
notepad VERSION.json

# 2. Sync badges — touches README.md, vcpkg.json, 3 .rc files
powershell -NoProfile -ExecutionPolicy Bypass `
    -File scripts\Sync-RepositoryVersionBadges.ps1

# 3. Hand-fix README.md multi-line badge block manually
#    (sync script regex does not handle multi-line badge layout)

# 4. Commit
git add VERSION.json README.md vcpkg.json
git commit -m "release: cut v0.11.0-alpha.2"

# 5. Build artifacts
powershell -NoProfile -ExecutionPolicy Bypass `
    -File scripts\Package-MasterControlOrchestrationServer.ps1 `
    -Preset release `
    -Version 0.11.0

# 6. Tag and push
git tag -a v0.11.0-alpha.2 -m "v0.11.0-alpha.2"
git push origin main --follow-tags
```

---

## 8. Versioning scheme

| Bump | When | Example |
|------|------|---------|
| Patch `0.X.Y` | Bug fixes, metadata, doc updates | `0.11.0 to 0.11.1` |
| Minor `0.Y.0` | New features, new phases, new route surfaces | `0.10.0 to 0.11.0` |
| Major `X.0.0` | Breaking changes, route removals, schema breaks | `0.x to 1.0.0` |

`v1.0.0` is reserved for the retail hardening track (bearer tokens / mTLS) or a breaking header rename. Until that lands, `v0.x` signals additive change against a stable architecture.

---

## Related pages

[Release-Gate](Release-Gate) · [Operations](Operations) · [Maintenance](Maintenance) · [Architecture-Decisions](Architecture-Decisions) · [Configuration](Configuration) · [CHANGELOG](https://github.com/flynn33/Master-Control-Orchestration-Server/blob/main/CHANGELOG.md)
