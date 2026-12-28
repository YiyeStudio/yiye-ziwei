# Technical Audit of Existing Zi Wei Chart Implementations

This document records the read-only technical inventory of YIYE Studio's Zi Wei Dou Shu (紫微斗数) chart calculation implementations across `yiye-web`, `yiye-mini-tools`, and `yiye-consult`. No production code or dependencies in those repositories were modified during this audit.

---

## 1. Repository & Module Inventory

| Repository (Private) | Module Path | Packaging | `iztro` Spec / Resolved | Verified Branch / State |
| --- | --- | --- | --- | --- |
| `YiyeStudio/yiye-web` | `packages/chart-engine` | Workspace package (`@yiye/chart-engine`, `pkg v0.1.0`, `ENGINE_VERSION 0.1.1`, `private: true`) | `"2.5.8"` / `2.5.8` | `main` & `preview` (identical in `packages/chart-engine`) |
| `YiyeStudio/yiye-mini-tools` | `packages/yiye-core/src/ziwei` | Embedded module in monorepo core | `"2.5.8"` / `2.5.8` | `main` baseline (also checked in-progress TZ/DST feature branch) |
| `YiyeStudio/yiye-consult` | `src/lib/ziwei` | Embedded module in Next.js app | `"^2.5.8"` / `2.5.8` (lockfile) | `main` |
| `YiyeStudio/yiye-ziwei` (Public) | *(placeholder)* | `README.md` + `.gitignore` only | None yet | `main` (commit `1f2e216`) |

---

## 2. Actual Call Relationships

```mermaid
flowchart LR
  subgraph Web["yiye-web (Private)"]
    WUI["components/ziwei/App.tsx<br/>+ data/cities.ts (50 cities)"] --> WENG["@yiye/chart-engine<br/>generateSolarChart / shiftChartInput"]
    WUI --> WCHART["ZiweiChart.tsx (types)"]
    WENG --> IZ1["iztro@2.5.8"]
  end

  subgraph Mini["yiye-mini-tools (Private)"]
    MAPPS["apps/* UI entrypoints"] --> MZIWEI["packages/yiye-core/src/ziwei<br/>createChart / solarTimeOf"]
    MDOMAIN["Private domain & scoring layers<br/>(StandardChart consumers)"] --> MZIWEI
    MZIWEI --> IZ2["iztro@2.5.8"]
  end

  subgraph Consult["yiye-consult / YYC (Private)"]
    CACT["Case server actions & workspace UI"] --> CZIWEI["src/lib/ziwei<br/>calculateZiweiChart / createChartWithTimeIndex"]
    CCHART["components/ziwei-chart.tsx"] --> CZIWEI
    CZIWEI --> IZ3["iztro@^2.5.8 (2.5.8)"]
  end
```

### Consumer Integration Notes

- **`yiye-web`**: The web app imports `generateSolarChart`, `shiftChartInput`, and TypeScript types from the local workspace package `@yiye/chart-engine`. City-to-longitude lookup (`data/cities.ts`, 50 Chinese cities) and a UI daylight-saving reminder (`dstHint`) reside in the web layer, outside the engine package.
- **`yiye-mini-tools`**: Mini-tool web/H5 apps call `createChart(input)` and `solarTimeOf(input)` from `packages/yiye-core/src/ziwei`. Multiple private downstream domain modules consume the normalized `StandardChart` type and canonical long palace names (e.g., `交友宫`, `财帛宫`, `福德宫`).
- **`yiye-consult`**: Server actions, the case creation workspace, and the chart component call `calculateZiweiChart(input)` and `createChartWithTimeIndex(input, solarDate, timeIndex)` from `src/lib/ziwei`, consuming the same `StandardChart` shape as `yiye-mini-tools`.

---

## 3. Core Interfaces & Output Schema Comparison

| Feature | `yiye-web` (`@yiye/chart-engine`) | `yiye-mini-tools` (`main`) | `yiye-mini-tools` (TZ/DST branch) | `yiye-consult` (`src/lib/ziwei`) |
| --- | --- | --- | --- | --- |
| **Primary entrypoints** | `generateChart`, `generateSolarChart`, `trueSolarInput`, `shiftChartInput`, `validateChartInput`, `timeIndexFromHour` | `createChart`, `createRawChart`, `adaptChart`, `solarTimeOf`, `timeIndexOf`, `computeTrueSolarTime`, `resolveLongitude`, `indexStars` | Same, plus `resolveCivilTime` & `equationAtUtc` in `civil-time.ts` | `calculateZiweiChart`, `createChartWithTimeIndex`, `timeIndexFromHour`, `computeTrueSolarTime`, `resolveLongitude` |
| **Input validation** | Strict: Gregorian `1900–2100`, valid calendar date, `HH:mm`, `男 \| 女`, longitude `-180..180` | None in engine | Strict civil date/time, longitude `-180..180`, IANA timezone validation, rejects DST spring-forward gaps | None in engine |
| **Palace naming** | Keeps `iztro` zh-CN short names (`兄弟`, `夫妻`, `仆役`, `迁移`) | Normalizes to canonical long names (`兄弟宫`, `夫妻宫`, `交友宫`, `迁移宫`) | Normalizes to canonical long names | Normalizes to canonical long names |
| **Star structure** | Filters `majorStars` to 14 major stars; splits `minor + adjective` into `supportStars` (14 selected) and `minorStars` (remaining) | Lossless 3-layer preservation (`majorStars`, `minorStars`, `adjectiveStars`), each star tagged with `layer` | Lossless 3-layer preservation | Lossless 3-layer preservation |
| **Top-level `transformations` (生年四化)** | Not extracted (present per-star as `mutagen`) | Extracted array `{ star, palaceName, mutagen }[]` | Extracted array | Extracted array |
| **Soul/Body star & zodiac fields** | Omitted (`earthlyBranchOfBodyPalace`, `soulStar`, `bodyStar`, `sign`, `zodiac`, `isOriginalPalace`) | Included | Included | Included |
| **Cycle fields** | Includes `changsheng12`, `decadalRange`, `ages` | Omitted | Omitted | Omitted |
| **Result provenance** | Includes `schemaVersion: 1` and `engine` metadata block | Omitted | Omitted | Omitted (demo/app metadata added externally) |
| **City table** | External (`data/cities.ts`, 50 cities) | Built-in `CHINA_CITIES` (52 cities) | Built-in `CHINA_CITIES` (52 cities) + external place search | Built-in `CHINA_CITIES` (50 cities) |
| **City lookup matching** | Substring UI filter | Bidirectional `.includes()` (false-positive risk, e.g., `'南'` → `'南京'`) | Exact match or `+ '市'` | Bidirectional `.includes()` |

---

## 4. `iztro` Configuration, Zi-Hour (子时), and True Solar Time (真太阳时)

### 4.1 Upstream `iztro@2.5.8` Defaults

None of the three codebases call `astro.config(...)`. Verified runtime defaults in `iztro@2.5.8`:

```json
{
  "mutagens": {},
  "brightness": {},
  "yearDivide": "normal",
  "ageDivide": "normal",
  "dayDivide": "forward",
  "horoscopeDivide": "normal",
  "algorithm": "default"
}
```

All three codebases call `astro.bySolar(solarDate, timeIndex, gender, true, "zh-CN")` (`fixLeap = true`).

### 4.2 Zi-Hour (子时) Handling

All implementations use the exact same hour-to-`timeIndex` mapping:

- `00:00–00:59` (`hour === 0`) → `timeIndex = 0` (**早子时**, Early Zi)
- `23:00–23:59` (`hour === 23`) → `timeIndex = 12` (**晚子时**, Late Zi)
- `01:00–22:59` → `Math.floor((hour + 1) / 2)` (`1` through `11`)

Because `iztro` defaults to `dayDivide: "forward"`, passing `timeIndex = 12` internally advances the day pillar and lunar day index by +1 day (verified: `2000-02-29` at `timeIndex = 12` produces the same `戊午 壬子` day/hour pillars and `紫微` in `亥` as `2000-03-01` at `timeIndex = 0`, whereas `2000-02-29` at `timeIndex = 0` produces `丁巳 庚子` and `紫微` in `午`). None of the wrappers pre-shift the calendar date for Late Zi, avoiding double-shifting.

### 4.3 Verified True Solar Time Divergences

Despite all three repositories intending to compute `True Solar Time = Civil Time + Longitude Correction + Equation of Time`, four concrete divergences exist:

1. **Cross-day date rollover bug in `yiye-mini-tools` `main`:**
   - `yiye-web`, `yiye-consult`, and `yiye-mini-tools` (TZ/DST branch) shift the calendar date (`-1` or `+1` day, including leap days and year boundaries) before calling `astro.bySolar`.
   - `yiye-mini-tools` `main` wraps `solarTotal` modulo `1440` minutes for `timeIndex`, **but passes the unshifted civil `year/month/day` to `iztro`**. When true solar time crosses midnight, this produces the wrong lunar day and shifts the entire 14-major-star placement.
2. **Equation of Time (均时差) formula spread (~0.5–1.5 min):**
   - `yiye-web`: NOAA fractional-year formula evaluated at UTC (`civil - 8h`).
   - `yiye-mini-tools` (`main`) & `yiye-consult`: 3-term day-of-year approximation (`9.87 sin(2B) - 7.53 cos(B) - 1.5 sin(B)`). Additionally, `mini-tools` `main` computes `dayOfYear` using local `new Date(year, month - 1, day)` rather than `Date.UTC`, making it sensitive to host timezone DST.
   - `yiye-mini-tools` (TZ/DST branch): Full NOAA Solar Calculator Julian-century formula (`equationAtUtc`).
3. **Timezone & historical DST handling:**
   - `yiye-web`, `yiye-mini-tools` (`main`), and `yiye-consult` assume fixed **UTC+8 (`120°E`)** civil time.
   - `yiye-mini-tools` (TZ/DST branch) resolves civil time through `Intl.DateTimeFormat` for an IANA timezone (e.g., `Asia/Shanghai`, `Asia/Taipei`, `America/Los_Angeles`), automatically adjusting for **China's 1986–1991 historical summer DST (UTC+9)** and overseas birthplaces, rejecting nonexistent spring-forward times, and choosing the first occurrence for repeated fall-back times.
4. **Minute-level rounding & truncation:**
   - `yiye-web` adds `correctionMinutes * 60000` to milliseconds and formats `solar.toISOString().slice(11, 16)` (truncating seconds to minutes). `mini-tools` and `consult` use `Math.floor(solarTotal / 60)` and `Math.floor(solarTotal % 60)`.

---

## 5. Empirical Comparison on Synthetic Inputs

All four implementations were executed in a read-only comparison harness against `iztro@2.5.8` using purely synthetic calendar boundary inputs:

| Synthetic Input | Implementation | Date Passed to `iztro` | True Solar Time & EoT | Shichen (`time`) | Soul Palace (命宫) | Notable Difference |
| --- | --- | --- | --- | --- | --- | --- |
| `1990-01-01 12:00` F, `116.41°E` (Beijing) | `yiye-web` | `1990-01-01` | `11:42:53` (EoT `-2.75m`) | `午时` | `未` | EoT differs by `0.86m` vs Spencer; short palace names |
| | `mini-tools (main)` | `1990-01-01` | `11:42` (EoT `-3.61m`) | `午时` | `未` | Long palace names |
| | `mini-tools (TZ/DST)` | `1990-01-01` | `11:42` (EoT `-3.37m`, `UTC+8`) | `午时` | `未` | NOAA Julian EoT |
| | `yiye-consult` | `1990-01-01` | `11:42` (EoT `-3.61m`, `off=0`) | `午时` | `未` | Matches `mini-tools (main)` |
| `1990-01-01 01:00` F, `87.62°E` (Urumqi, cross-day) | `yiye-web` | `1989-12-31` | `22:47:55` (EoT `-2.55m`) | `亥时` | `寅` | `腊月初四`, `紫微` in `辰` |
| | `mini-tools (main)` | **`1990-01-01`** | `22:46` *(no date shift)* | `亥时` | `寅` | **Diverges:** `腊月初五`, `紫微` in `丑` |
| | `mini-tools (TZ/DST)` | `1989-12-31` | `22:47` (`dayShift=-1`) | `亥时` | `寅` | `腊月初四`, `紫微` in `辰` |
| | `yiye-consult` | `1989-12-31` | `22:46` (`dayOffset=-1`) | `亥时` | `寅` | `腊月初四`, `紫微` in `辰` |
| `1988-06-11 19:30` F, `109.78°E` (China DST era) | `yiye-web` | `1988-06-11` | `18:49:48` (fixed `UTC+8`) | `酉时` | `申` | Assumes user pre-adjusted DST |
| | `mini-tools (main)` | `1988-06-11` | `18:49` (fixed `UTC+8`) | `酉时` | `申` | Fixed `UTC+8` |
| | `mini-tools (TZ/DST)` | `1988-06-11` | **`17:49`** (auto `UTC+9` DST) | `酉时` | `申` | **-60 min DST shift** (crosses shichen for `19:55`) |
| | `yiye-consult` | `1988-06-11` | `18:49` (fixed `UTC+8`) | `酉时` | `申` | Fixed `UTC+8` |
| `2000-12-31 23:59` F, `134°E` (cross-year forward) | `yiye-web` / `TZ/DST` / `consult` | `2001-01-01` | `00:50–00:52` | `早子时` | `丑` | Calendar year advances to `2001` |
| | `mini-tools (main)` | **`2000-12-31`** | `00:50` *(no date shift)* | `早子时` | `丑` | **Diverges:** stays on `2000-12-31` |
| `2000-02-29 23:30` F (civil, Late Zi) | All 4 implementations | `2000-02-29` | Civil (`timeIndex=12`) | `晚子时` | `寅` | Identical core placement (`紫微` in `亥`) |

---

## 6. Verified Test Status

Each repository's existing test suite was executed read-only during this audit:

| Repository | Command / Runner | Result | Coverage & Known Findings |
| --- | --- | --- | --- |
| `yiye-web` (`@yiye/chart-engine`) | `npm run test` (`node --test test/*.test.js`) | **2 passed, 1 failed** | Input/civil boundary and solar-correction tests pass. The 10-case `legacy-fixtures.json` snapshot test fails due to known pre-existing drift: commits `970936b` and `8df1dc1` added `minorStars`, `changsheng12`, `decadalRange`, and `ages` and moved `天喜`/`红鸾`/`天姚` from `supportStars` to `minorStars` without updating the legacy fixture file. |
| `yiye-mini-tools` (`main` `src/ziwei` baseline) | `npm test` (`vitest run`) | **16 files / 213 tests passed** | Includes `iztro-adapter.test.ts` (15), `solar-time.test.ts` (8), and `golden.test.ts` (18 across 4 snapshots). All 4 golden cases remain explicitly flagged `needsHumanVerification: true` (snapshot stability against `iztro@2.5.8`, not external doctrinal certification). |
| `yiye-mini-tools` (TZ/DST branch) | `npm test` (`vitest run`) | **25 files / 261 tests passed** | Adds `civil-time.test.ts` (11 tests) validating cross-day/cross-year/leap-day rollover, China 1986–1991 DST, overseas IANA timezones, DST gaps/repeats, and strict city matching. |
| `yiye-consult` | `scripts/verify-ziwei.ts` (bundled & run via Node 22 + `iztro@2.5.8`) | **4/4 regression cases passed** | Verifies Beijing/Shanghai reference charts, Urumqi cross-shichen (`11:00` → `08:46`), and Urumqi cross-day backward (`1990-01-01 01:00` → `1989-12-31 22:46`, `dayOffset: -1`). |
