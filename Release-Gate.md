# Release Gate

> **Type:** Runbook · **Audience:** Release operators, build engineers · **Version:** `v0.11.0-alpha.1` · **Time:** ~15 min total (12 min build + smoke probes)

The release gate is the mandatory local-execution sequence an operator runs before tagging any MCOS release. No MSI ships without a passing cmake build, ctest run, Forsetti compliance check, version sync, and live smoke test on the same commit. The CI gate (`windows-build-test-package.yml`) enforces the same contract in automation — the two gates are complementary, not redundant.

---

## Gate flowchart

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart TD
    classDef core fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef gov fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;
    classDef bad fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;

    S0["STEP 0\nEdit VERSION.json\nUpdate current_version current_tag released_at"]:::core
    S1["STEP 1\nSync version badges\nSync-RepositoryVersionBadges.ps1\nHand-fix README multi-line badges"]:::core
    S2["STEP 2\ncmake configure\ncmake --preset release"]:::core
    S3["STEP 3\ncmake build\ncmake --build build\\release --config Release"]:::core
    S4["STEP 4\nctest\nctest --test-dir build\\release -C Release\n--output-on-failure"]:::core
    S5["STEP 5\nForsetti compliance\ncheck-mastercontrol-forsetti.ps1"]:::gov
    S6["STEP 6\ncmake install staging\ncmake --install build\\release\n--config Release --prefix dist\\release"]:::core
    S7["STEP 7\nMSI package\nPackage-MasterControlOrchestrationServer.ps1\n-Preset release -Version ver"]:::core
    S8["STEP 8\nDeploy-LocalLive smoke test\nDeploy-LocalLive.ps1 -RelaunchShell\nProbe /api/version + /api/diagnostics/self-test"]:::pool
    S9["STEP 9\nTag and push\ngit tag vX.Y.Z + git push --follow-tags"]:::core
    DONE["Gate passed\nCI release.yml verifies same-SHA product gate\nthen publishes GitHub Release"]:::pool

    FAIL4["Fix regression\nnever retry to manufacture pass"]:::bad
    FAIL5["Fix manifests or activation list"]:::bad
    FAIL8["Query /api/diagnostics/events?severity=error\nbefore tagging"]:::bad

    S0 --> S1 --> S2 --> S3 --> S4
    S4 -->|fail| FAIL4
    S4 -->|pass| S5
    S5 -->|fail| FAIL5
    S5 -->|pass| S6 --> S7 --> S8
    S8 -->|self-test failures| FAIL8
    S8 -->|passed=40 failed=0| S9 --> DONE
```

---

## Step-by-step commands

### Step 0 — Edit VERSION.json

```powershell
notepad VERSION.json
```

Update `current_version`, `current_tag`, and `released_at`. Add a new entry to `history[]` — leave the `commit` field as `"pending"` until after the commit in step 9. The `current_version` value drives `ConvertTo-MsiProductVersion` in the package script.

> **Script constraint:** `installer\Build-Msi.ps1`'s `ConvertTo-MsiProductVersion` only handles `MAJOR.MINOR.PATCH` and `MAJOR.MINOR.PATCH-rc.N`. For an alpha or beta milestone, use the plain `MAJOR.MINOR.PATCH` version string when calling the package script and label the filename separately. Example: `v0.11.0-alpha.1` milestone is packaged with `-Version 0.11.0`.

### Step 1 — Sync version badges

```powershell
powershell -NoProfile -ExecutionPolicy Bypass `
    -File scripts\Sync-RepositoryVersionBadges.ps1
```

Then **hand-fix** `README.md` — the sync script regex does not handle multi-line badge blocks. Update the version strings in the badge URLs manually after the script runs.

Files the sync script touches: `README.md`, `vcpkg.json`, three `.rc` VERSIONINFO files. If any of these drift from `VERSION.json`, the release gate check in CI will fail.

### Step 2 — Configure

```powershell
cmake --preset release
```

`CMakeLists.txt` reads `VERSION.json` and writes `MasterControlVersion.h` at configure time. Toolchain resolution uses `Resolve-MasterControlToolchain.ps1` (vswhere-based VS18/v145 discovery — no hardcoded paths).

### Step 3 — Build

```powershell
cmake --build build\release --config Release
```

### Step 4 — Test

```powershell
ctest --test-dir build\release -C Release --output-on-failure
```

If any test fails, fix the regression before proceeding. **Do not retry to manufacture a pass** — the CI gate requires natural success on the build commit. The current suite is 4 test cases covering JSON strictness and query-param parsing. Zero failures required.

### Step 5 — Forsetti compliance

```powershell
powershell -NoProfile -ExecutionPolicy Bypass `
    -File scripts\check-mastercontrol-forsetti.ps1
```

Validates:

- Required module IDs present in manifests (15 module IDs including gateway-windows, governance-windows, beacon-gateway, dashboard-ui)
- Protected-set entries intact
- Default activation list correct
- Contract registrations present
- CLU profile schema valid

Zero violations required. Wired into CI as `forsetti-compliance.yml` on every push and PR.

### Step 6 — Stage installable payload

```powershell
cmake --install build\release --config Release --prefix dist\release
```

> **PATH corruption caveat:** If `Launch-VsDevShell.ps1` has already been invoked twice in this session, PATH may be corrupted — `System32` dropped, `cmd.exe` unreachable. If this occurs, open a fresh elevated PowerShell and re-run from Step 6 onward. Alternatively, use `-SkipBuild -SkipTests` on the package script to bypass the VsDevShell invocations. See [Troubleshooting §8](Troubleshooting).

### Step 7 — Package MSI

```powershell
powershell -NoProfile -ExecutionPolicy Bypass `
    -File scripts\Package-MasterControlOrchestrationServer.ps1 `
    -Preset release `
    -Version 0.11.0
```

Output lands in `dist\packages\release\`. Verify the MSI exists and size is in range:

```powershell
Get-Item dist\packages\release\*.msi |
    Select-Object Name, @{N='SizeMB'; E={[math]::Round($_.Length/1MB,1)}}
# v0.11.0-alpha.1 reference: ~23 MB
```

### Step 8 — Deploy-LocalLive smoke test

```powershell
scripts\Deploy-LocalLive.ps1 -RelaunchShell
```

This stops `MasterControlProgram`, copies new binaries to the live install path, restarts the service, and relaunches the WinUI shell. After the script completes:

```powershell
$base = "http://127.0.0.1:7300"

# Version probe
Invoke-RestMethod "$base/api/version"
# expect: version "0.11.0-alpha.1", commit "94cad65"

# Self-test — all 40 rows must pass
Invoke-RestMethod "$base/api/diagnostics/self-test" | Select-Object passed, failed
# expect: passed=40, failed=0

# Pool count
(Invoke-RestMethod "$base/api/pools").Count
# expect: 32

# MCP Gateway tools/list probe
Invoke-RestMethod -Method POST http://127.0.0.1:8080/mcp `
    -ContentType 'application/json' `
    -Body '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
# expect: result.tools array with 126 entries
```

If self-test shows `failed > 0`, query `GET /api/diagnostics/events?severity=error` before tagging.

### Step 9 — Tag and push

```powershell
# Stage the version files
git add VERSION.json README.md vcpkg.json
# Add .rc files if Sync-RepositoryVersionBadges.ps1 changed them

git commit -m "release: cut v0.11.0-alpha.1"

# Fill in the commit hash in VERSION.json history[0].commit, then amend
git log --oneline -1
# Edit VERSION.json history[0].commit = "<hash>"
git add VERSION.json
git commit --amend --no-edit

git tag -a v0.11.0-alpha.1 -m "v0.11.0-alpha.1"
git push origin main --follow-tags
```

The `release.yml` CI workflow triggers on the tag push, verifies the same-SHA product gate completed with `conclusion=success`, downloads the gating artifact, and publishes the GitHub Release. It does **not** rebuild — the artifact from Step 7 is what ships.

---

## Live-service probe set (reference checklist)

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart LR
    classDef core fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef bad fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;

    P1["GET /api/version\nversion matches VERSION.json"]:::core
    P2["GET /api/health/summary\nstatus=ok darkOrQuarantined=0\ngateway.health=healthy"]:::core
    P3["GET /api/diagnostics/self-test\npassed=40 failed=0"]:::core
    P4["POST :8080/mcp tools/list\n126 tools returned"]:::pool
    P5["GET /api/pools\nCount = 32"]:::pool

    P1 -->|pass| P2
    P2 -->|pass| P3
    P3 -->|pass| P4
    P4 -->|pass| P5
    P5 -->|all pass| TAG["Safe to tag"]:::pool

    P1 -->|fail| STOP["Do not tag\nInvestigate and fix"]:::bad
    P2 -->|fail| STOP
    P3 -->|fail| STOP
    P4 -->|fail| STOP
    P5 -->|fail| STOP
```

---

## v0.11.0-alpha.1 actual gate flow

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
sequenceDiagram
    participant Op as Operator
    participant Repo as Git
    participant Build as Build Machine
    participant CI as CI
    participant GH as GitHub Release

    Op->>Repo: merge PHASE-14 Slice A PR
    Repo->>CI: windows-build-test-package on commit 94cad65
    CI-->>Repo: conclusion=success
    Op->>Repo: bump VERSION.json to 0.11.0
    Op->>Build: Sync-RepositoryVersionBadges.ps1 + hand-fix README
    Op->>Build: cmake --preset release + cmake --build + ctest all pass
    Op->>Build: check-mastercontrol-forsetti.ps1 pass
    Op->>Build: cmake --install + Package-...ps1 -Version 0.11.0
    Build-->>Build: MSI 23 MB built
    Op->>Build: Deploy-LocalLive.ps1 smoke test
    Build-->>Op: passed=40 failed=0 32 pools 126 tools
    Op->>Repo: git commit + tag v0.11.0-alpha.1 + push
    Repo->>CI: release.yml triggers on tag
    CI->>CI: verify same-SHA gate passed for 94cad65
    CI->>GH: publish GitHub Release with MSI + ZIP
    GH-->>Op: Release published
```

---

## Gate failure modes

| Failure | Cause | Action |
|---------|-------|--------|
| ctest failures | Test regression | Fix and rebuild; never retry to pass |
| Forsetti check fails | Manifest or activation list drift | Fix manifests; re-run check |
| Badge sync drift | README or vcpkg.json drifted from VERSION.json | Run sync script; hand-fix README multi-line badges |
| WiX extensions not found | WiX 5.0.2 global tool missing or wrong version | `dotnet tool install --global wix --version 5.0.2` |
| Package script throws on version format | `alpha.N` or `beta.N` suffix passed to `ConvertTo-MsiProductVersion` | Pass plain `MAJOR.MINOR.PATCH` to `-Version`; label filename separately |
| Self-test: failed > 0 | Runtime component not initialising | Check `GET /api/diagnostics/events?severity=error` |
| CI: no product gate run found for SHA | Tag pushed before merge commit CI completed | Wait for CI on main, then re-tag |
| CI: product gate failed for SHA | Merge commit never passed CI | Fix build, push fix, let CI pass, then re-tag |
| PATH corruption mid-build | `Launch-VsDevShell.ps1` invoked 3+ times in one session | Fresh elevated PowerShell; or `-SkipBuild -SkipTests` |

---

## Required gate artifacts

After a successful gate run, `dist\packages\release\` must contain:

| Artifact | Description |
|----------|-------------|
| `MasterControlOrchestrationServer-v0.11.0-alpha.1-win-x64.msi` | Standard installer (~23 MB) |
| `MasterControlOrchestrationServer-v0.11.0-alpha.1-win-x64.zip` | Portable payload |
| `bundle\` | Unpacked staging tree |
| `MasterControlBootstrapper.exe` | Lifecycle engine |

---

## CI workflow reference

| Workflow | Trigger | Role |
|----------|---------|------|
| `windows-build-test-package.yml` | Push to main, PR to main | Configure → build → test → package → upload artifact. No `workflow_dispatch` |
| `release.yml` | Push of `v*` tag | Verify same-SHA gate, download artifact, publish release. No `workflow_dispatch` |
| `forsetti-compliance.yml` | Every push and PR | Forsetti compliance gate |
| `ai-contributor-guard.yml` | Every push and PR | AI authorship guard |

Neither the product gate nor the release workflow has `workflow_dispatch`. Adding it would allow manufacturing a pass by retrying — this breaks the honest gate contract. `FORBIDDEN-CONTRACT §6.2` greps for the bypass pattern in both workflow files.

---

## Running the gate checks locally (quick reference)

```powershell
# Debug preset for development — same checks, faster iteration
cmake --preset debug
cmake --build --preset debug
ctest --preset debug --output-on-failure

# Forsetti compliance
powershell -NoProfile -ExecutionPolicy Bypass `
    -File scripts\check-mastercontrol-forsetti.ps1

# Version badge drift check
powershell -NoProfile -ExecutionPolicy Bypass `
    -File scripts\Sync-RepositoryVersionBadges.ps1
# Review git diff — any changes mean README or vcpkg.json had drifted

# Live-service probes after Deploy-LocalLive
$b = "http://127.0.0.1:7300"
Invoke-RestMethod "$b/api/version"
Invoke-RestMethod "$b/api/health/summary" | ConvertTo-Json
Invoke-RestMethod "$b/api/diagnostics/self-test" | Select-Object passed, failed
(Invoke-RestMethod "$b/api/pools").Count
```

---

## Related pages

[Operations](Operations) · [Versions](Versions) · [Maintenance](Maintenance) · [Troubleshooting](Troubleshooting) · [Architecture-Decisions](Architecture-Decisions) · [Packaging-and-Gateway-Binary](Packaging-and-Gateway-Binary)
