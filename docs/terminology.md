# Zi Wei Dou Shu (紫微斗数) Terminology Reference

This glossary standardizes Chinese terms, `iztro` identifiers, and English reference names used across `yiye-ziwei` documentation and schemas.

---

## 1. Core Concepts

| Chinese | Pinyin | English Reference | Engine Representation |
| --- | --- | --- | --- |
| 紫微斗数 | Zǐwēi Dòushù | Zi Wei Dou Shu (Purple Star Astrology) | Domain |
| 命盘 | Mìngpán | Natal Astrolabe / Birth Chart | `ChartResult` / `StandardChart` |
| 十二宫 | Shí'èr Gōng | Twelve Palaces | `palaces[0..11]` |
| 命宫 | Mìnggōng | Life Palace (Soul Palace) | `name === "命宫"`, `earthlyBranchOfSoulPalace` |
| 身宫 | Shēngōng | Body Palace | `isBodyPalace: true`, `earthlyBranchOfBodyPalace` |
| 原命宫 | Yuán Mìnggōng | Original Palace (fixed palace sharing birth-year stem, excluding 子/丑) | `isOriginalPalace` *(not the Life Palace)* |
| 五行局 | Wǔxíng Jú | Five Elements Bureau (e.g., 土五局) | `fiveElementsClass` |
| 命主 / 身主 | Mìngzhǔ / Shēnzhǔ | Soul Star / Body Star | `soulStar` (`raw.soul`) / `bodyStar` (`raw.body`) |
| 生年四化 | Shēngnián Sìhuà | Natal Four Transformations (`禄` / `权` / `科` / `忌`) | `star.mutagen` & `transformations[]` |
| 庙旺利陷 | Miào Wàng Lì Xiàn | Star Brightness / Dignity | `star.brightness` |
| 大限 | Dàxiàn | Decadal Cycle (10-year major period) | `decadalRange` |
| 十二长生 | Shí'èr Chángshēng | Twelve Life Stages | `changsheng12` |

---

## 2. Twelve Palaces (十二宫) Naming Mapping

`iztro` (`zh-CN`) returns short palace names for 11 of the 12 palaces and uses `仆役` for the Friends/Servants Palace. `yiye-mini-tools` and `yiye-consult` normalize these to canonical long names; `yiye-web` currently preserves `iztro`'s raw short names.

| Canonical Long Name | `iztro` (`zh-CN`) Raw Name | English Reference |
| --- | --- | --- |
| 命宫 | 命宫 | Life Palace |
| 兄弟宫 | 兄弟 | Siblings Palace |
| 夫妻宫 | 夫妻 | Spouse Palace |
| 子女宫 | 子女 | Children Palace |
| 财帛宫 | 财帛 | Wealth Palace |
| 疾厄宫 | 疾厄 | Health Palace |
| 迁移宫 | 迁移 | Travel / Migration Palace |
| 交友宫 | 仆役 | Friends / Social Palace |
| 官禄宫 | 官禄 | Career Palace |
| 田宅宫 | 田宅 | Property / Home Palace |
| 福德宫 | 福德 | Fortune / Mental Well-being Palace |
| 父母宫 | 父母 | Parents Palace |

---

## 3. Star Layers (星曜层级)

| Layer | Chinese | Scope |
| --- | --- | --- |
| **Major Stars** | 十四主星 | `紫微`, `天机`, `太阳`, `武曲`, `天同`, `廉贞`, `天府`, `太阴`, `贪狼`, `巨门`, `天相`, `天梁`, `七杀`, `破军` |
| **Selected Support / Malefic Stars** *(UI display group in `yiye-web`)* | 十四辅煞星（六吉、六煞、禄马） | `左辅`, `右弼`, `文昌`, `文曲`, `天魁`, `天钺`, `禄存`, `天马`, `擎羊`, `陀罗`, `火星`, `铃星`, `地空`, `地劫` |
| **Minor & Adjective Stars** | 辅星与杂曜 | `iztro`'s `minorStars` and `adjectiveStars` layers (preserved losslessly in `StandardChart`) |

---

## 4. Time & Calendar Conventions

| Chinese | English Reference | Meaning in `yiye-ziwei` |
| --- | --- | --- |
| 时辰 | Shichen (Double-Hour) | Traditional 2-hour Chinese time block mapped to `iztro` `timeIndex` (`0..12`) |
| 早子时 | Early Zi Hour (`00:00–00:59`) | `timeIndex = 0` |
| 晚子时 | Late Zi Hour (`23:00–23:59`) | `timeIndex = 12`; with `iztro`'s default `dayDivide: "forward"`, advances the day stem/branch and lunar day index to the next day |
| 真太阳时 | True Solar Time | Apparent local solar time derived from civil clock time, birthplace longitude, timezone/DST offset, and Equation of Time |
| 均时差 | Equation of Time (EoT) | Difference between apparent solar time and mean solar time due to Earth's orbital eccentricity and axial tilt |
| 闰月修正 | Leap Month Adjustment (`fixLeap`) | `iztro` parameter set to `true` across all YIYE Studio consumers |
| 夏令时 | Daylight Saving Time (DST) | Historical civil clock shift (notably China `1986–1991` summers, UTC+9, and overseas zones) |
