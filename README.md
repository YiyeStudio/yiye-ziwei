# yiye-ziwei

![Status](https://img.shields.io/badge/status-architecture%20%26%20audit-4c566a)
![Upstream](https://img.shields.io/badge/upstream-iztro%202.5.8-2e7d32)
![Runtime](https://img.shields.io/badge/runtime-Node.js%20%E2%89%A5%2022-339933)
![License](https://img.shields.io/badge/license-TBD%20(All%20Rights%20Reserved)-b45309)

Deterministic **Zi Wei Dou Shu (紫微斗数)** chart calculation architecture, cross-repository technical audit, and unified core specification for **YIYE Studio**.

> **Current Status:** This repository is currently in the **architecture & technical-audit phase**. No standalone package has been published from this repository yet, and no open-source license has been granted. Production chart computation still runs inside YIYE Studio's private product repositories pending parity verification and licensing sign-off.

---

## Positioning & Scope

`yiye-ziwei` is being prepared as the single source of truth for YIYE Studio's **base chart calculation layer (基础排盘计算层)**. Its scope is strictly limited to deterministic astronomical, calendar, and astrolabe computation:

- **In scope:** Gregorian civil-time validation, historical timezone & daylight-saving resolution, True Solar Time (真太阳时) & Equation of Time (均时差) conversion, Zi-hour (子时) boundary conventions, deterministic `iztro` invocation, and a versioned, lossless chart data schema.
- **Out of scope (kept strictly private):** Downstream domain interpretation layers—such as career profiles, relationship/partner modeling, scoring weights, consultation workflows, AI prompts, editorial copy, and user/tester datasets—remain isolated inside private product repositories.

---

## Target Architecture & Layer Separation

```mermaid
flowchart TB
  subgraph Upstream["Upstream Calculation Kernel (MIT)"]
    IZ["iztro@2.5.8<br/>(Lunar calendar & 12-palace astrolabe)"]
  end

  subgraph Core["Shared Calculation Layer — Target @yiye/chart-engine"]
    TIME["Time & Solar Layer<br/>Civil validation · IANA TZ/DST · True Solar Time (真太阳时)"]
    KERNEL["Deterministic Kernel Wrapper<br/>Early/Late Zi-hour (早/晚子时) · fixLeap=true · zh-CN"]
    SCHEMA["Canonical Chart Schema<br/>12 Palaces (十二宫) · 3 Star Layers · 生年四化 · Cycle Data"]
    TIME --> KERNEL --> SCHEMA
    IZ --> KERNEL
  end

  subgraph Consumers["Private Product Consumers & Isolated Interpretation Layers"]
    WEB["YIYE Web (yiye-web)<br/>Chart UI & Display Selectors"]
    MINI["YIYE Mini-Tools (yiye-mini-tools)<br/>Private Scoring & Domain Models"]
    CONSULT["YIYE Consult / YYC (yiye-consult)<br/>Private Consultation & Case Workflows"]
  end

  SCHEMA --> WEB
  SCHEMA --> MINI
  SCHEMA --> CONSULT
```

For the full module breakdown, canonical schema design, and staged migration plan, see [docs/architecture-and-migration.md](docs/architecture-and-migration.md).

---

## Confirmed Conventions

Across YIYE Studio's three existing private implementations (`yiye-web`, `yiye-mini-tools`, and `yiye-consult`), the following baseline conventions are verified and consistent:

| Dimension | Confirmed Convention |
| --- | --- |
| **Upstream kernel** | `iztro` resolved at `2.5.8` (`yiye-web` and `yiye-mini-tools` exact-pin `2.5.8`; `yiye-consult` uses `^2.5.8` locked to `2.5.8`) |
| **Upstream config** | Default `iztro` config (`algorithm: "default"`, `yearDivide: "normal"`, `dayDivide: "forward"`) |
| **Calendar & locale** | Gregorian solar input (`astro.bySolar`), `fixLeap: true`, locale `zh-CN` |
| **Zi-hour (子时) mapping** | `00:00–00:59` → `timeIndex = 0` (早子时, Early Zi); `23:00–23:59` → `timeIndex = 12` (晚子时, Late Zi); `01:00–22:59` → `Math.floor((hour + 1) / 2)` |
| **Late Zi day rollover** | Handled once by `iztro`'s `dayDivide: "forward"` when `timeIndex === 12`; wrappers do not pre-advance the calendar date for Late Zi |
| **True Solar Time order** | Birthplace longitude → True Solar Time (真太阳时) → Shichen (时辰 / `timeIndex`) → `iztro` |

---

## Current Implementation Audit (Summary)

The three production repositories do **not** currently share identical implementations. Key verified differences are summarized below (full comparison and empirical synthetic checks in [docs/technical-audit.md](docs/technical-audit.md)):

| Dimension | `yiye-web` (`@yiye/chart-engine`) | `yiye-mini-tools` (`src/ziwei`, `main`) | `yiye-mini-tools` (in-progress TZ/DST branch) | `yiye-consult` (`src/lib/ziwei`) |
| --- | --- | --- | --- | --- |
| **Packaging** | Local workspace package (`private: true`) | Embedded module | Embedded module | Embedded module |
| **`iztro` dependency** | `"2.5.8"` (exact) | `"2.5.8"` (exact) | `"2.5.8"` (exact) | `"^2.5.8"` (locked `2.5.8`) |
| **Input shape** | `{ birthDate, birthTime, gender }` + `longitude` | `{ year, month, day, hour, minute, gender, birthPlace?, longitude? }` | Same + optional `timeZone`, `longitudeManual` | Same as `mini-tools` `main` |
| **Equation of Time (均时差)** | NOAA fractional-year formula | 3-term day-of-year approximation | NOAA Julian-century formula (`equationAtUtc`) | 3-term day-of-year approximation |
| **Cross-day solar rollover** | Handled (passes corrected date) | **Not shifted** (wraps clock mod 1440 only) | Handled (passes `solar.solarDate`) | Handled (`dayOffset: -1 \| 0 \| 1`) |
| **Timezone & historical DST** | Fixed UTC+8 (UI displays manual DST hint) | Fixed UTC+8 | IANA `Intl.DateTimeFormat` (China 1986–1991 DST & overseas) | Fixed UTC+8 |
| **Palace naming (宫名)** | Raw `iztro` short names (`兄弟`, `仆役`) | Canonical long names (`兄弟宫`, `交友宫`) | Canonical long names (`兄弟宫`, `交友宫`) | Canonical long names (`兄弟宫`, `交友宫`) |
| **Star layers** | 3 re-bucketed groups (`major` 14, `support` 14, `minor` rest) | Lossless `iztro` layers (`major`, `minor`, `adjective`) | Lossless `iztro` layers (`major`, `minor`, `adjective`) | Lossless `iztro` layers (`major`, `minor`, `adjective`) |
| **Cycle & provenance fields** | `changsheng12`, `decadalRange`, `ages`, `schemaVersion`, `engine` | `soulStar`, `bodyStar`, `sign`, `zodiac`, `transformations`, `isOriginalPalace` | Same as `main` | Same as `main` |

---

## Usage & Testing Status

- **Package installation:** There is **no published npm package** in `yiye-ziwei` yet. Do not assume an external install command exists. Today, `@yiye/chart-engine` exists only as a private workspace package inside `yiye-web`, while `yiye-mini-tools` and `yiye-consult` maintain embedded modules.
- **Verified test status across existing private repos (read-only audit):**
  - `yiye-web` (`@yiye/chart-engine`, Node test runner): **2 passed, 1 failed** — civil boundary validation and true-solar correction pass; the legacy 10-case snapshot test currently fails due to pre-existing fixture drift after cycle fields (`changsheng12`, `decadalRange`, `ages`) and expanded minor stars were added without regenerating `legacy-fixtures.json`.
  - `yiye-mini-tools` (`main` baseline, Vitest): **16 test files / 213 tests passed** (including `iztro-adapter`, `solar-time`, and 4 golden snapshot cases currently flagged `needsHumanVerification: true`).
  - `yiye-mini-tools` (in-progress TZ/DST branch, Vitest): **25 test files / 261 tests passed** (adds 11 `civil-time` tests covering cross-day rollover, leap day, China 1986–1991 DST, and overseas IANA timezones).
  - `yiye-consult` (`scripts/verify-ziwei.ts` against `fixtures/ziwei-regression.json`): **4/4 regression cases passed** when verified against pinned `iztro@2.5.8`.

---

## Roadmap

1. **Phase 0 — Technical Audit & Architecture Documentation (Current)**
   - Complete cross-repository inventory, document verified differences, define IP/licensing boundaries, and review the unified core design via PR.
2. **Phase 1 — Convention Sign-off & Cross-Engine Parity Suite**
   - Decide canonical policies for Equation of Time formula, historical DST defaults, palace display conventions, and licensing.
   - Build a synthetic parity & compatibility test matrix (including human-verified reference charts) before touching any consumer code.
3. **Phase 2 — Standalone `@yiye/chart-engine` Extraction**
   - Extract the pure calculation core into a versioned, zero-UI TypeScript/ESM package in `yiye-ziwei` with SemVer releases and automated CI verification.
4. **Phase 3 — Gradual Consumer Migration**
   - Migrate `yiye-web`, `yiye-consult`, and `yiye-mini-tools` incrementally via thin compatibility adapters while keeping all domain interpretation layers private.

---

## Documentation Index

| Document | Contents |
| --- | --- |
| [docs/technical-audit.md](docs/technical-audit.md) | Full call-graph audit, interface comparison, empirical synthetic diffs, and verified test results |
| [docs/architecture-and-migration.md](docs/architecture-and-migration.md) | Proposed `@yiye/chart-engine` architecture, private-layer boundaries, parity test plan, and migration roadmap |
| [docs/terminology.md](docs/terminology.md) | Bilingual Zi Wei Dou Shu (紫微斗数) & astronomical terminology reference |
| [docs/licensing-and-ip.md](docs/licensing-and-ip.md) | Upstream `iztro` MIT license audit, attribution requirements, and public/private IP boundaries |

---

## Upstream Attribution & Licensing

- **Upstream dependency:** Chart astronomy and twelve-palace placement rely on [`iztro`](https://github.com/SylarLong/iztro) (`v2.5.8`), licensed under the **MIT License** (`Copyright (c) 2023 All Contributors`, authored by SylarLong). Its transitive runtime dependencies (`dayjs`, `i18next`, `lunar-lite`, `lunar-typescript`) are likewise MIT-licensed.
- **Repository license:** **No license has been selected for `YiyeStudio/yiye-ziwei` yet.** All rights are reserved until maintainers formally choose a license and approve any public code release. See [docs/licensing-and-ip.md](docs/licensing-and-ip.md) for details.
