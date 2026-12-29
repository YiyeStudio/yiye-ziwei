# Unified `@yiye/chart-engine` Architecture & Migration Proposal

> **Proposal Status:** Draft architecture and migration plan. No consumer code is modified in this round; extraction and rollout begin only after convention sign-off, parity verification, and licensing confirmation.

---

## 1. Design Goals

1. **Single deterministic core:** Consolidate chart calculation, True Solar Time (真太阳时), and `iztro` normalization into one versioned, zero-UI TypeScript/ESM package (`@yiye/chart-engine`).
2. **Strict layer separation:** Keep all private business interpretation layers (career profiling, partner/relationship modeling, scoring engines, consultation prompts, copywriting, and user/tester records) completely outside `yiye-ziwei`.
3. **Explicit calculation provenance:** Every chart result carries `schemaVersion` and an explicit `engine` metadata block recording package version, `iztro` version, time basis, Equation of Time model, timezone/DST policy, `dayDivide`, and `fixLeap`.
4. **Lossless core data, flexible presentation:** Preserve canonical palace identifiers and all three `iztro` star layers (`major`, `minor`, `adjective`) plus cycle data (`changsheng12`, `decadalRange`, `ages`), and provide optional pure selector helpers for UI display grouping instead of dropping fields inside the engine.
5. **Safe, incremental migration:** Validate outputs against all existing consumers with a parity test matrix before migrating any production product.

---

## 2. Proposed Package Architecture

```mermaid
flowchart TB
  subgraph PublicCore["@yiye/chart-engine (Zero-UI Pure ESM/TS)"]
    INPUT["1. Input & Validation<br/>Gregorian date (1900–2100) · HH:mm · gender<br/>explicit longitude / IANA timeZone / timeBasis"]
    SOLAR["2. Time & Solar Engine<br/>resolveCivilTime (IANA TZ & DST or fixed UTC+8)<br/>equationOfTime (NOAA Julian-century)<br/>computeTrueSolarTime (with exact dayShift & solarDate)"]
    KERNEL["3. Deterministic Kernel Wrapper<br/>timeIndexFromHour (Early Zi=0, Late Zi=12)<br/>iztro@2.5.8 (exact pin, fixLeap=true, zh-CN)"]
    NORMALIZE["4. Canonical Chart Normalizer<br/>12 Palaces (canonical key + long/short labels)<br/>Lossless 3 star layers + 生年四化 + cycle fields"]
    SELECTORS["5. Optional Pure View Helpers<br/>indexStars() · groupStarsForDisplay() · shiftCivilInput()"]
    INPUT --> SOLAR --> KERNEL --> NORMALIZE --> SELECTORS
  end

  subgraph OptionalData["Optional Decoupled Location Helper"]
    LOC["Static city/longitude lookup<br/>(strict match, decoupled from math core)"]
  end

  subgraph PrivateLayers["Private Product Repositories (Strictly Separated)"]
    WEB_UI["yiye-web: Chart UI & display theme"]
    MINI_BIZ["yiye-mini-tools: Private scoring, career & partner models"]
    CONSULT_BIZ["yiye-consult: Practitioner workspace, prompts & case reports"]
  end

  LOC -. "optional pre-step" .-> INPUT
  SELECTORS --> WEB_UI
  NORMALIZE --> MINI_BIZ
  NORMALIZE --> CONSULT_BIZ
```

### 2.1 Module Breakdown

| Module | Responsibility | Key Design Decisions |
| --- | --- | --- |
| `src/time/civil-time.ts` | Calendar validation (`1900–2100`), `shiftCivilInput(input, minutes)`, IANA timezone & historical DST resolution (`Intl.DateTimeFormat`), plus explicit fixed-offset mode (`utcOffsetMinutes: 480`). | Eliminates host-timezone dependence (`Date.UTC` only). Rejects invalid dates and DST spring-forward nonexistent times; records `repeatedCivilTime` on fall-back overlap. |
| `src/time/solar-time.ts` | True Solar Time (真太阳时) calculation using the NOAA Solar Calculator Julian-century Equation of Time formula (`equationAtUtc`), always returning `solarDate`, `dayShift` (`-1 \| 0 \| 1`), `longitudeCorrectionMin`, `equationOfTimeMin`, and `timeIndex`. | Fixes the `yiye-mini-tools` `main` cross-day rollover bug permanently. Standardizes on one astronomical EoT model across all products. |
| `src/kernel/iztro-kernel.ts` | Thin adapter over an **exact-pinned** `iztro` version (`2.5.8`). Enforces `timeIndexFromHour` (`0` = 早子时, `12` = 晚子时) and `fixLeap: true`. Never pre-shifts the date for Late Zi (delegates once to `iztro`'s `dayDivide: "forward"`). | Isolates all `iztro` API calls to a single file so future upstream upgrades are auditable in one place. |
| `src/schema/chart.ts` | Canonical `ChartResult` (proposed `schemaVersion: 2`) uniting the superset required by all three consumers: `engine` provenance metadata, canonical palace names (`命宫` … `交友宫`) + `shortName` (`命宫` … `仆役`), lossless `majorStars` / `minorStars` / `adjectiveStars`, `transformations`, `soulStar`, `bodyStar`, `earthlyBranchOfBodyPalace`, `sign`, `zodiac`, `isOriginalPalace`, `changsheng12`, `decadalRange`, and `ages`. | Eliminates schema fragmentation between `yiye-web` and `yiye-mini-tools`/`yiye-consult`. |
| `src/selectors/` | Pure helper functions: `indexStars(chart)` and `groupStarsForDisplay(palace)` (partitioning `minor + adjective` into the 14 support/malefic stars vs remaining minor stars for UI layouts like `yiye-web`). | Keeps UI star-bucketing out of the canonical data model. |
| `src/location/` *(optional subpath export)* | Decoupled static city-to-longitude/timezone helper with strict matching (no accidental partial-substring matches). | Core calculation never forces a bundled city list when consumers already have coordinates or richer location search. |

---

## 3. Clear Boundary: Core Calculation vs. Private Interpretation

| Belongs in `yiye-ziwei` (Core Layer) | Remains Private in Product Repositories |
| --- | --- |
| Gregorian date/time validation & minute shifting | Career / occupation affinity rules and weights |
| IANA timezone, historical DST, & True Solar Time math | Partner / relationship compatibility & taiji (太极点) models |
| Zi-hour (`早子时` / `晚子时`) & `iztro` wrapper | Feature extractors, scoring vectors, buffs, and rarity engines |
| Canonical 12-palace & 3-layer star schema | Consultation intake forms, case briefs, AI prompts, and report schemas |
| Pure structural selectors (e.g., star lookup, display grouping) | Editorial copy, quiz banks, share cards, and brand UI components |
| Synthetic boundary & parity test fixtures | Real user records, client cases, tester birth data, secrets, and API keys |

---

## 4. Pre-Migration Parity & Compatibility Test Plan

**Rule:** Do not migrate any product until cross-implementation output differences are measured, classified, and signed off.

### 4.1 Synthetic Parity Matrix (No Private/User Data)

Build a deterministic parity suite running the candidate `@yiye/chart-engine` alongside snapshots of current implementations across these required categories:

1. **Baseline civil & solar noon cases:** Standard Chinese cities (`116.41°E`, `121.47°E`) well away from shichen boundaries — verify 100% identical palace stems, branches, 14 major stars, minor/adjective stars, brightness, and 生年四化.
2. **Early Zi (早子时 `00:00–00:59`) & Late Zi (晚子时 `23:00–23:59`) transitions:** Verify `timeIndex = 0` vs `12` and confirm single day-rollover semantics with `iztro@2.5.8`.
3. **Cross-day backward & forward True Solar Time rollovers:**
   - Western longitude near midnight (e.g., `1990-01-01 01:00` at `87.62°E` → `1989-12-31`, `dayShift = -1`).
   - Eastern longitude near midnight (e.g., `2000-12-31 23:59` at `134°E` → `2001-01-01`, `dayShift = +1`).
   - Leap-day rollover (e.g., `2000-03-01 00:05` at `87.62°E` → `2000-02-29`).
4. **Historical DST & overseas timezones:**
   - Include fully fabricated summer dates within the 1986–1991 China DST window; compare explicitly selected civil-time policies and boundary behavior without using real birth inputs.
   - Non-UTC+8 overseas IANA zones (`America/Los_Angeles`, `America/New_York`) including spring-forward gap rejection and fall-back repeated hour handling.
5. **Near-shichen-boundary EoT sensitivity:** Identify cases within ±2 minutes of odd-hour boundaries where NOAA Julian-century EoT differs from NOAA fractional-year or 3-term Spencer formulas, and document expected deltas.
6. **External human verification:** Cross-check a curated set of synthetic reference charts against independent reference software (e.g., Wenmo Tianji / 文墨天机 and official `iztro` reference output) and replace `needsHumanVerification: true` flags only after manual review.

### 4.2 Classifying Expected Differences

| Diff Category | Handling Strategy |
| --- | --- |
| **Bug fix** (e.g., `yiye-mini-tools` `main` missing cross-day date rollover) | Document as an intentional breaking fix in changelog; update affected golden fixtures after human verification. |
| **Policy change** (e.g., automatic historical China DST vs fixed UTC+8) | Expose explicit `timeZoneMode: "iana" \| "fixed-utc8"` option during migration so each product opts into automatic DST deliberately (and updates its UI DST hints simultaneously). |
| **Schema shape** (short vs long palace names; `supportStars` bucketing) | Provide thin per-consumer adapter shims so downstream UI and private domain modules migrate with zero behavioral regressions. |

---

## 5. Staged Migration Plan

```mermaid
flowchart LR
  P0["Stage 0<br/>Audit & Decisions<br/>(Current PR)"] --> P1["Stage 1<br/>Parity Harness &<br/>v0.2.0 Core Package"]
  P1 --> P2["Stage 2<br/>Migrate yiye-web<br/>(lowest domain coupling)"]
  P2 --> P3["Stage 3<br/>Migrate yiye-consult<br/>(StandardChart parity)"]
  P3 --> P4["Stage 4<br/>Migrate yiye-mini-tools<br/>(after TZ/DST branch merges)"]
```

1. **Stage 1 — Core Package & Parity Gate (`@yiye/chart-engine@0.2.0`):**
   - Implement the core modules in `yiye-ziwei` (or a private package workspace until licensing is finalized).
   - Gate releases with automated unit + parity tests and SemVer tags.
2. **Stage 2 — Migrate `yiye-web`:**
   - Replace local `packages/chart-engine` with versioned `@yiye/chart-engine` + a thin display adapter (`groupStarsForDisplay`) and regenerate the drifted legacy fixture suite cleanly.
   - Coordinate UI `dstHint` removal/update if automatic IANA DST is enabled.
3. **Stage 3 — Migrate `yiye-consult`:**
   - Replace `src/lib/ziwei` with `@yiye/chart-engine` (exact `iztro@2.5.8` pin, eliminating the `^2.5.8` range risk).
   - Verify `scripts/verify-ziwei.ts` 4/4 regression checks pass unchanged.
4. **Stage 4 — Migrate `yiye-mini-tools`:**
   - Align with the in-progress timezone/DST branch, replace `packages/yiye-core/src/ziwei` with `@yiye/chart-engine`, and verify all unit + golden suites pass without modifying private scoring or partner logic.

---

## 6. Decisions Required Before Implementation

1. **Equation of Time standard:** Adopt NOAA Julian-century (`equationAtUtc`, highest accuracy) as the single formula across all products?
2. **Historical DST default:** Enable IANA historical DST (including China 1986–1991) by default, with an opt-in `fixed-utc8` compatibility mode during migration?
3. **Distribution channel:** Publish `@yiye/chart-engine` via GitHub Packages (private to `@YiyeStudio`), npm (public/scoped), or git-tagged workspace dependency?
4. **License & visibility:** Confirm whether `yiye-ziwei` code will be open-sourced (e.g., MIT / Apache-2.0) or kept All Rights Reserved / private once source code is extracted.
5. **Human-verified golden baseline:** Confirm who signs off on manual chart verification against reference tooling before locking `v1.0.0`.
