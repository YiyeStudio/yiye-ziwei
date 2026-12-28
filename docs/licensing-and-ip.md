# Licensing, Upstream Attribution & IP Boundaries

This document summarizes the verified upstream dependency licenses and the intellectual property rules governing the public `YiyeStudio/yiye-ziwei` repository.

---

## 1. Current Repository License Status

- **`YiyeStudio/yiye-ziwei` currently has NO `LICENSE` file.**
- Until YIYE Studio maintainers explicitly choose and commit a license, **all rights are reserved**, and no open-source code release is implied or announced.
- Selecting a license (e.g., MIT, Apache-2.0, or switching the repository to private before adding code) is an explicit maintainer decision required before Phase 2 code extraction.

---

## 2. Upstream `iztro` License & Attribution Audit

Verified directly from installed package metadata and `LICENSE` files for `iztro@2.5.8`:

| Package | Version | Author / Copyright | License | Source |
| --- | --- | --- | --- | --- |
| `iztro` | `2.5.8` | SylarLong · `Copyright (c) 2023 All Contributors` | **MIT** | https://github.com/SylarLong/iztro |
| `dayjs` *(transitive)* | `1.11.23` | iamkun | **MIT** | npm |
| `i18next` *(transitive)* | `23.16.8` | Jan Mühlemann | **MIT** | npm |
| `lunar-lite` *(transitive)* | `0.2.8` | SylarLong | **MIT** | npm |
| `lunar-typescript` *(transitive)* | `1.8.6` | 6tail | **MIT** | npm |

### MIT Compliance Obligations

1. **Package dependency (unbundled):** When `@yiye/chart-engine` declares `iztro` as a regular npm dependency without vendoring its code, `node_modules/iztro/LICENSE` satisfies notice retention during development.
2. **Compiled / bundled distributions (Web, Next.js static export, Vite/H5 offline bundles):** Whenever `iztro` (or its transitive MIT dependencies) is bundled into a distributable artifact, the copyright notice (`Copyright (c) 2023 All Contributors`) and MIT permission notice must be preserved—either in retained license comments or in an accompanying `THIRD_PARTY_NOTICES.md` / license bundle file.
3. **Documentation attribution:** Public documentation and package READMEs should credit `iztro` (SylarLong) as the upstream calculation library.

---

## 3. Public vs. Private Content Policy

Because `YiyeStudio/yiye-ziwei` is a **public** repository, every pull request must pass the following IP and security boundary check:

### Allowed in `YiyeStudio/yiye-ziwei`

- Architecture diagrams, interface specifications, and technical audit summaries at the module/convention level.
- Bilingual Zi Wei Dou Shu terminology references and astronomical formulas from public standards (e.g., NOAA Solar Calculator equations).
- Purely synthetic calendar boundary test cases (e.g., `1990-01-01`, `2000-02-29`, `2000-12-31`).
- Once approved and licensed: the standalone deterministic chart calculation engine (`@yiye/chart-engine`) and its unit/parity tests.

### Strictly Prohibited in `YiyeStudio/yiye-ziwei`

- Copying source code directly from private repositories (`yiye-web`, `yiye-mini-tools`, `yiye-consult`) without explicit extraction review and licensing approval.
- Private business inference or interpretation logic (career scoring rules, partner/relationship compatibility models, weighting tables, easter eggs, or proprietary heuristics).
- Private consultation workflows, AI prompt templates, report schemas, database schemas, or editorial copywriting.
- Real user records, client consultation cases, tester birth data, or un-anonymized fixtures.
- Credentials, API keys, environment files, internal deployment URLs, or private repository operational secrets.
