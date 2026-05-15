# Tron UI Theme

> **Type:** Reference · **Audience:** Anyone building on or extending MCOS operator surfaces · **Version:** v0.11.0-alpha.1

![accent](https://img.shields.io/badge/accent-%2300F6FF-00f6ff?style=flat-square)
![bg](https://img.shields.io/badge/bg-%23031018-031018?style=flat-square&labelColor=031018&color=00f6ff)
![type](https://img.shields.io/badge/type-Bahnschrift%20%2F%20Segoe%20UI%20Variable-1cf2c1?style=flat-square)
![motion](https://img.shields.io/badge/motion-feedback%20only-5a00e8?style=flat-square)
![corners](https://img.shields.io/badge/corner%20radius-0px-ff00d9?style=flat-square)

The MCOS operator surfaces — WinUI Shell and browser dashboard — share a single visual identity: **Tron-styled, cyan-on-blue-black, hard edges, Bahnschrift type, and motion as feedback rather than decoration.** A screenshot of either surface looks identical in palette and rhythm to the other.

---

## Palette

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart LR
    classDef accent fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef ext fill:#031827,stroke:#5AE8FF,color:#A8DCFF;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef gov fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;
    classDef store fill:#0a0a1a,stroke:#5a00e8,color:#d4c4ff;

    DEEP["#031018 - Deep navy background"]:::accent
    PANEL["#031827 - Panel / card surface"]:::ext
    GREEN["#1cf2c1 - Neon green - pool Ready / success"]:::pool
    MAGENTA["#ff00d9 - Magenta - warn / governance / error"]:::gov
    PURPLE["#5A00E8 - Purple - line color / store / accent-2"]:::store
    WHITE["#E6FCFF - White-cyan - primary text"]:::accent
```

| Token | Hex | Role |
|---|---|---|
| Deep background | `#031018` | Page / window background, `classDef core` fill |
| Panel surface | `#031827` | Card backgrounds, `classDef ext` fill |
| Panel dark | `#0a1018` | Deeper inset, `classDef store` base |
| Cyan accent | `#00F6FF` | Primary stroke, interactive focus, eyebrow text, border highlights |
| Neon green | `#1cf2c1` | Success / Ready / healthy states, `classDef pool` stroke |
| Magenta | `#ff00d9` | Warning / governance / error / critical, `classDef gov` stroke |
| Purple | `#5A00E8` | Secondary line color, store borders, diagram `lineColor` |
| White-cyan | `#E6FCFF` | Primary text on dark backgrounds |
| Muted cyan | `#A8DCFF` | Secondary text, `classDef ext` color |
| Pool text | `#a8efe0` | Text on pool-state surfaces |
| Gov text | `#ffd1f3` | Text on governance / warn surfaces |
| Purple text | `#d4c4ff` | Text on store / purple-accent surfaces |

---

## Semantic color assignments

### State colors

| State | Color | Hex | Used on |
|---|---|---|---|
| Ready / healthy / ok | Neon green | `#1cf2c1` | Pool state chip, health badge, self-test pass |
| Starting / provisioning | Cyan | `#00F6FF` | Lifecycle transition chips |
| Draining | Magenta dim | `#ff00d9` at 60% opacity | Pool drain state |
| Quarantined / warn | Magenta | `#ff00d9` | Pool quarantine, warn severity events |
| Error / critical | Magenta bright | `#ff00d9` + alert chip | Error events, critical alerts |
| Stopped / disabled | Muted cyan | `#A8DCFF` at 40% opacity | Stopped pool, disabled client |
| Unavailable | Muted cyan | `#75c5cf` | `-1.0` sentinel metric display |

### Diagram class definitions

Every Mermaid diagram in this wiki uses this exact init block and class set:

```
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
```

| Class name | Fill | Stroke | Text | Use |
|---|---|---|---|---|
| `accent` / `core` | `#031018` | `#00F6FF` | `#E6FCFF` | Core MCOS components |
| `ext` / `client` | `#031827` | `#5AE8FF` | `#A8DCFF` | External clients, LAN peers |
| `pool` / `terminal` | `#031a14` | `#1cf2c1` | `#a8efe0` | Worker pools, success terminals |
| `gov` / `bad` | `#1a0a18` | `#ff00d9` | `#ffd1f3` | Governance gates, warn/error nodes |
| `store` | `#0a0a1a` | `#5a00e8` | `#d4c4ff` | Persistent stores, secondary accent |

---

## Typography

| Surface | Typeface | Notes |
|---|---|---|
| WinUI Shell headings | Bahnschrift SemiCondensed | Win32 system font, no install required |
| WinUI Shell body | Segoe UI Variable Display | Windows 11 variable font |
| Browser dashboard | Segoe UI Variable Display, Bahnschrift, Segoe UI (fallback chain) | CSS `font-family` in `styles.css` |
| Eyebrow labels | Any of the above, `letter-spacing: 0.22em`, `text-transform: uppercase` | Eyebrow pattern for section identification |

All type is set in color `#E6FCFF` (white-cyan) on dark backgrounds. Muted secondary text uses `#75c5cf` or `#A8DCFF`. Corner radius is **0 px** throughout — the Tron aesthetic requires hard rectangular edges.

---

## Grid backdrop

The browser dashboard renders a procedural CSS grid over the full viewport:

```css
.grid-backdrop {
  background-image:
    linear-gradient(rgba(0, 242, 255, 0.08) 1px, transparent 1px),
    linear-gradient(90deg, rgba(0, 242, 255, 0.08) 1px, transparent 1px);
  background-size: 42px 42px;
  mask-image: linear-gradient(180deg, rgba(0,0,0,0.8), transparent);
}
```

Cyan grid lines at 8% opacity on the `#071018` deep background, fading to transparent at the bottom. This is the browser dashboard's equivalent of the PHASE-13 planned Tron grid HLSL shader in the WinUI Shell.

---

## Motion semantics

Motion in MCOS UIs is **feedback, not decoration**. Animation communicates state changes; it does not run continuously for visual effect.

| Animation | Trigger | Duration | Surface |
|---|---|---|---|
| State chip color transition | Pool state machine transition | 150 ms ease-out | Both |
| Saturation gauge fill | Snapshot tick (every 5 s) | 300 ms linear | Browser dashboard |
| Activity stream append | New event via SSE push | Instant insert, 200 ms fade-in | Both |
| Health badge pulse | `degraded` or `unknown` state | 1.5 s infinite pulse at 50% opacity | Both |
| Focus ring | Keyboard navigation | Instant | Both |

`prefers-reduced-motion` is respected. All animations are suppressed when the OS preference is set.

---

## Activity stream and sparklines

### Browser dashboard (current)

The browser dashboard renders the activity event ring as a `<div>` list updated on each SSE push. Events are color-coded by severity:

| Severity | Color |
|---|---|
| `info` | `#00F6FF` (cyan) |
| `warn` | `#ff00d9` (magenta) |
| `error` | `#ff00d9` bright |
| `critical` | `#ff00d9` + bold chip |

Per-pool saturation is shown as a `<progress>` bar with a CSS gradient fill from `#1cf2c1` to `#00f6ff` for healthy pools, transitioning to `#ff00d9` above 80% saturation.

### WinUI Shell (current)

The shell renders activity and saturation via XAML primitives — `ItemsControl` and `ProgressBar`. These re-layout on each snapshot tick. This is the baseline rendering. PHASE-13 targets replacing these with Direct2D / Win2D surfaces.

---

## PHASE-13 deferred surfaces

PHASE-13 (Win2D / Direct2D rendering in the WinUI Shell) is **indefinitely deferred** pending operator priority authorization. It is reserved as a phase-ID slot.

When it ships, it will replace four XAML surfaces with Direct2D equivalents:

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor': '#031018', 'primaryTextColor': '#E6FCFF', 'primaryBorderColor': '#00f6ff', 'lineColor': '#5A00E8', 'secondaryColor': '#031827', 'tertiaryColor': '#0a1018'}}}%%
flowchart LR
    classDef accent fill:#031018,stroke:#00F6FF,color:#E6FCFF,stroke-width:2px;
    classDef pool fill:#031a14,stroke:#1cf2c1,color:#a8efe0;
    classDef gov fill:#1a0a18,stroke:#ff00d9,color:#ffd1f3;
    classDef store fill:#0a0a1a,stroke:#5a00e8,color:#d4c4ff;

    subgraph Today[Today - XAML primitives]
        X1[TextBlock - pool telemetry numbers]:::gov
        X2[Border - static background]:::gov
        X3[ItemsControl - activity list rebuild]:::gov
        X4[ProgressBar - pool saturation]:::gov
    end

    subgraph Phase13[PHASE-13 deferred - Win2D + Direct2D]
        W1[CanvasControl per-pool card<br/>CPU + RAM sparklines at 60Hz]:::pool
        W2[CanvasAnimatedControl<br/>Tron grid HLSL procedural shader]:::pool
        W3[SwapChainPanel<br/>Activity stream scrolling log]:::pool
        W4[Win2D animated rings<br/>Pool saturation gauges]:::pool
    end

    X1 -.->|replaces| W1
    X2 -.->|replaces| W2
    X3 -.->|replaces| W3
    X4 -.->|replaces| W4
```

| Surface | Current | PHASE-13 target |
|---|---|---|
| Per-pool telemetry | TextBlock numbers | `CanvasControl` CPU + RAM sparklines at 60 Hz |
| Tron grid backdrop | Static `Border` background | Procedural HLSL fragment shader via `CanvasAnimatedControl` |
| Activity stream | `ItemsControl` rebuild per tick | `SwapChainPanel` scrolling log, Direct2D WriteUtf8 text |
| Pool saturation | `ProgressBar` | Win2D animated arc rings |

PHASE-13 does not change the browser dashboard — that surface already uses `<canvas>` for sparklines and CSS for the grid backdrop.

---

## Badge colors in this wiki

The shields.io badges at the top of each wiki page follow the same palette:

| Badge color | Hex | Meaning |
|---|---|---|
| Cyan | `#00f6ff` | Primary / current / active |
| Purple | `#5a00e8` | Framework / architectural |
| Neon green | `#1cf2c1` | Shipped / healthy / count |
| Magenta | `#ff00d9` | Warn / deferred / governance |
| Orange | `#ff8c00` | Channel / alpha / beta label |
| Deep navy | `#031018` | Neutral / platform label |

---

## Related pages

[Dashboard](Dashboard) · [Architecture](Architecture) · [Remote Client](Remote-Client) · [Worker Pools](Worker-Pools) · [Sub-Agents](Sub-Agents) · [Versions](Versions)
