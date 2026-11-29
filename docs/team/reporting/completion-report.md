## 1. Executive Summary, Scope, and Release Decision

This report is a self-contained technical and management record of the automated testing, static analysis, white-box verification, mutation analysis, OpenAPI specification testing, accessibility remediation, defensive security review, performance benchmarking, failure-recovery testing, and CI/CD quality-gate enforcement for **MuseumOS** (`SE3002` Software Quality Engineering, Fall 2026).

**System Under Test:** **MuseumOS** (`https://github.com/akolit/MuseumOS`, `AGPL-3.0`, baseline commit `0ef7004ebef1c59130101fa0a56c95a50ca31900`; team repository `https://github.com/ali-akbar1214/MuseumOS-SQE-Team`), an open-source TypeScript/React/NestJS/PostgreSQL Management Information System for cataloguing museum exhibits, donors, conservation records, and inventories.

**Selected Workflows & Shared Persistent Record (`Exhibit` row):**
1. **W1 — Catalogue an Exhibit (`FR-01`..`FR-05`):** An authenticated curator creates an exhibit with a required `categoryId` UUID and non-blank `exhibitName`, plus optional acquisition `year` (`1800–2100` or `null`) and `collectiblePrice` (`>= 0` or `null`). The NestJS API generates a sequential `displayId`, auto-fills `acquiredAt`, persists the draft record (`validated=false, published=false`) in PostgreSQL 16, and supports `/api/exhibits/:id` read-back.
2. **W2 — Validate and Publish an Exhibit (`FR-06`..`FR-08`):** An authenticated administrator reviews the shared exhibit created in W1, transitions it to validated (`validated=true`), and publishes it (`published=true`), enforcing prerequisite validation invariants and preventing terminal published records from reverting to draft/validated.

### Release Decision: RELEASE

The release decision is **RELEASE**. All five exit criteria (`EC-1`..`EC-5`), offline verification gates, live Docker PostgreSQL 16 integration suites (`museumos_sqe_test`), and GitHub Actions CI runs (`45911609511`, `45921857503`, `45922533142`) pass cleanly:
- **White-Box, Istanbul/Method Coverage & Mutation (`EC-1`, `EC-4`):** **46/46** unit tests pass across 5 files; **100.00% statements (`160/160`), branches (`152/152`), functions (`24/24`), and lines (`133/133`)** on all 24 W1/W2 in-scope methods under `@vitest/coverage-istanbul@3.2.4` (**51.35%** whole-file Istanbul branches `152/296` with all 47 uncalled out-of-scope functions justified line-by-line); widened Stryker score **98.97% (`192/194` killed, 2 equivalent survivors, 0 NoCoverage)**; **4/4 (100%)** custom domain mutators killed against real Vitest.
- **Mandatory CI SonarQube Overall-Code Gate (`EC-4`):** Enforced unconditionally in `.github/workflows/quality.yml` via `scripts/team/ci-sonar-gate.sh` (`sonarqube:lts-community` `9.9.8.100196`, `-Dsonar.qualitygate.wait=true`, `ignoredConditions: false`, `branch_coverage >= 80%`, `coverage >= 9%`), fixing 6 upstream `typescript:S6439` JSX bugs (`commit 465760f`) for **0 bugs, 0 vulnerabilities, A/A/A ratings, 2.2% duplication, and 100.0% hotspots reviewed Safe**.
- **API Matrix, 30-Flow E2E, Accessibility, Security & Outage Recovery (`EC-2`, `EC-3`, `EC-5`):** **93/93** live HTTP API outcomes (`9`-row matrix with read-back after every rejection) + **4-constraint** OpenAPI regeneration proof; **30/30** discrete 1-flow-per-test Playwright specs + **11/11** RBAC checks with read-back; 3-screen Lighthouse **1.00 A11y / 1.00 BP / 0.82 SEO** (0 `axe-core` violations); compiled `vite preview` (`:4173`) + direct API (`:3000`) OWASP ZAP passive scan (`0 High`); **`pnpm.overrides` applied**, cutting `pnpm audit --prod` advisories from **26 (`1 Critical`) to 7 (`0 Critical`, `-73.1%`)**; k6 read latency **`16.40–28.16 ms` p95 (`0.00%` failures)**; and real **`docker stop/start museumos-db` outage recovery** (`0` duplicates).

### Complete Test Architecture & Suite Inventory

| Test Layer / Activity | Suite / Script File(s) | Tooling | Executed Scope & Count | Command |
|---|---|---|---|---|
| **White-Box Unit & Contracts** | `apps/api/test/team/{exhibit-workflow,exhibit-contracts,permission-guard,exhibits-controller-workflow,exhibit-recovery}.test.ts` | Vitest `3.2.4` + Istanbul/v8 | **46/46** unit tests across 5 files | `pnpm test:coverage:all` |
| **Mutation Analysis** | `stryker.config.json`, `scripts/team/custom-mutators.mjs` | StrykerJS `10.1.1` + real Vitest | **192/194 (`98.97%`)** + **4/4 (`100%`)** custom | `pnpm test:mutation` / `test:mutation:custom` |
| **Static Analysis & Lint** | `.github/workflows/quality.yml`, `scripts/team/ci-sonar-gate.sh`, `sonar/tsconfig.sonar.json` | SonarQube `9.9.8`, ESLint, `tsc -b` | **182** files; **0** bugs, **0** lint errors | `pnpm lint && pnpm build` |
| **OpenAPI & Live API Matrix** | `docs/team/planning/openapi.yaml`, `scripts/team/{generate-api-cases,check-generator-constraints,api-e2e}.mjs` | Node ESM + Docker Postgres 16 | **9** operations, **93/93** HTTP outcomes + **4** constraints | `pnpm test:data:constraints` / `pnpm test:api` |
| **Use-Case Browser E2E** | `tests/team/{uc01-uc02-workflows,uc03-uc04-access-search,uc05-uc06-edit-recovery}.spec.ts` | Playwright `1.55.1` (Chromium) | **30/30** discrete 1-flow-per-test specs | `pnpm test:e2e --workers=1` |
| **Accessibility** | `tests/team/uc01-uc02-workflows.spec.ts`, `scripts/team/run-lighthouse-audit.mjs` | `@axe-core/playwright`, Lighthouse | **0** axe violations; **3** screens Lighthouse `1.00` A11y | `node scripts/team/run-lighthouse-audit.mjs` |
| **Security & Dependencies** | `tests/team/uc03-uc04-access-search.spec.ts`, `scripts/team/run-zap-passive.ps1`, `package.json` | OWASP ZAP, `pnpm audit --prod` | **11/11** RBAC, `:4173`+`:3000` ZAP, **26→7** advisories | `scripts/team/run-zap-passive.ps1` |
| **Performance & Recovery** | `scripts/team/k6-exhibit-read.js`, `exhibit-recovery.integration.ts`, `run-db-outage-recovery.ps1` | Grafana `k6`, Docker Postgres 16 | **4×60s** k6 + `P2003` FK + `docker stop/start` | `pnpm test:recovery:db` / `test:recovery:outage` |

### Tested vs. Not Tested & Process Deviations

| Dimension | Covered & Verified Live | Explicitly Excluded / Not Tested or Deviated |
|---|---|---|
| **Application Features** | W1 Create (`POST /exhibits`), W2 Validate/Publish (`PATCH /exhibits/:id`), RBAC guards, Auth (`/auth/login`, `/auth/me`), Categories, Exhibit search/filter (`UC-04`), health check | Excluded by `scope.md`: `export`/CSV, `bulkUpdate`, `stats`, `setTags`, `findSimilar` (`pg_trgm`), multipart image upload/rotate/thumbnails (`multer`/`sharp`), eBay, Wikidata, and social OAuth |
| **Security & Dependencies** | RBAC allow/deny (`11/11`), `httpOnly`/`SameSite=Lax` cookie inspection, compiled `vite preview` (`:4173`) + direct API (`:3000`) OWASP ZAP passive scan, `pnpm.overrides` remediation (`26 → 7` advisories, `1 → 0` Critical) | Active fuzzing (`zap-full-scan`), live TLS/HSTS certificates, nginx/Caddy production proxy headers (`SEC-001` deployment checklist), and non-reachable `sharp`/Prisma CLI upgrades |
| **Performance & Resilience** | Single-host Docker 1-VU & 5-VU (`1.04–4.99 req/s`) 60s `k6` reads, PostgreSQL `P2003` FK injection, real `docker stop/start museumos-db` outage recovery | Production horizontal scaling, connection-pool storm testing (`>50–100+` VUs), and multi-AZ Postgres failover |
| **Process & Log Deviations** | All `2026-11-26/27` reruns are genuine live captures (`never edited JSON`); `ai-prompts-archive.md` preserves verbatim session prompts | **Weeks 1–2** lacked contemporaneous weekly logs; **Nov 24 `01:50` commits** pushed bulk changes from one workstation using `@sqe.local` placeholder emails (except Ali); **PR `#5`** bundled CI/throttler adjustments with its boundary fix (PRs `#6`, `#7`, `#8` use GitHub-linked author commits). |

<!-- PAGEBREAK -->

## 2. Requirements, Business Rules, Registration Proof & Live Application UI

| ID | Workflow | Requirement |
|---|---|---|
| `FR-01` | W1 | An exhibit name is required (`minLength: 1`) and may contain at most 500 characters |
| `FR-02` | W1 | A valid category UUID is required (`categoryId`) |
| `FR-03` | W1 | Acquisition `year` is `null` or an integer from `1800` through `2100` inclusive |
| `FR-04` | W1 | `collectiblePrice` is `null` or a finite non-negative number (`>= 0`) |
| `FR-05` | W1 | Creation auto-fills `acquiredAt`, generates `displayId`, and supports `GET /api/exhibits/:id` read-back |
| `FR-06` | W2 | Only validated exhibits (`validated = true`) may be published |
| `FR-07` | W2 | Publishing requires `validated = true` AND non-blank `exhibitName` AND non-null `categoryId` |
| `FR-08` | W2 | A published exhibit is terminal and cannot move back to `draft` or `validated` |

- **Business Rules & Roles:** Year `null || (int && 1800..2100)`; Price `null || (finite && >= 0)`; Publish `validated && trim(name).length > 0 && categoryId !== null`; Transition `draft -> validated -> published` (`validated -> draft` is intentionally allowed by spec as editorial un-validation when not publishing; `published -> draft/validated` rejected `400`). **Roles:** `viewer` (`exhibit:read` only), `curator` (`exhibit:read`, `exhibit:write`), `admin` (`exhibit:validate` + all permissions).
- **Reproducible Setup & Safe Isolation:** Windows 11 (`12th Gen Intel Core i5-12450HX`, `23.7 GB` RAM), Node.js `v26.5.0`, pnpm `10.33.2`, Docker Engine `29.8.1`, PostgreSQL `16-alpine` (`museumos_sqe_test`), NestJS `11.1.19`, Prisma `6.19.3`. Setup: `docker compose up -d postgres`, `pnpm db:generate`, `pnpm --filter @museumos/db migrate:deploy`, `pnpm db:seed`, `pnpm dev:api`, `pnpm dev:web`. Reset: `scripts/team/reset-sqe-test-db.ps1` (`pnpm test:reset:db`) strictly validates target DB name `museumos_sqe_test`.
- **Course Google Sheet Registration (Section C, Row 9):** Registered under **`24i-3030`**, **`24i-3079`**, **`24i-3114`** pointing to upstream `https://github.com/akolit/MuseumOS`:

![SQE Final Project Registration — Section C, Row 9 (24i-3030, 24i-3079, 24i-3114, akolit/MuseumOS)](assets/google-sheet-registration.jpg)

![Live MuseumOS Exhibits Catalogue Screen (Authenticated Curator/Admin View)](evidence/screenshots/ui-01-exhibits-catalogue.png)

![Live MuseumOS Create Exhibit Modal (/exhibits?new=1, W1 Catalogue Workflow)](evidence/screenshots/ui-02-create-exhibit-modal.png)

![Live MuseumOS Exhibit Detail Screen After Validation & Publication (W2 Workflow)](evidence/screenshots/ui-03-exhibit-detail-published.png)

![Live MuseumOS Viewer Role View Demonstrating Read-Only RBAC Enforcement (UC-03)](evidence/screenshots/ui-04-viewer-rbac-restricted.png)

<!-- PAGEBREAK -->

## 3. Static Analysis (Local & CI Run #15 SonarQube Gate) and Complexity

Both our local ephemeral Docker **SonarQube `9.9.8.100196`** scan (`sonar-final*.json`) and our mandatory Ubuntu 24.04 GitHub Actions CI Run #15 (`45911609511`, `sonar-ci-run15.json`) analyzed `apps/api/src,apps/web/src,apps/pwa/src,packages/contracts/src` (`182` indexed files) with normalized `apps/api/coverage/lcov.info` against the overall-code quality gate **`MuseumOS-SQE-Overall`** (`ignoredConditions: false`, **OK**).

- **Why CI Runs #12–#14 Caught 6 `typescript:S6439` Bugs That Local Windows Missed:** On Windows Docker mounts, NTFS junctions inside `node_modules/.pnpm` are not traversed as POSIX symlinks by the Linux scanner container, so type-dependent React JSX rules were skipped (`0` bugs, `178` smells). On Ubuntu 24.04 CI (after `pnpm build`), POSIX symlinks resolved full React/TS types and flagged **6 genuine `typescript:S6439` leaked-number JSX conditionals** (`apps/pwa/src/pages/exhibit-detail.tsx:313`, `inventory.tsx:271`, `apps/web/src/pages/donor-detail.tsx:218`, `exhibit-detail.tsx:939 & 1804`, `exhibits.tsx:1207`). Wrapping all 6 in `Boolean(...)` (`commit 465760f`) eliminated all 6 bugs (`bugs: 6 -> 0`, `reliability_rating: C -> A`) in CI Run #15 (`45911609511`).
- **Enforced Quality-Gate Conditions (`MuseumOS-SQE-Overall`, `ignoredConditions: false`):** `bugs > 0` (`actual: 0`), `vulnerabilities > 0` (`actual: 0`), `reliability_rating > 1` (`actual: 1 / A`), `security_rating > 1` (`actual: 1 / A`), `sqale_rating > 1` (`actual: 1 / A`), `duplicated_lines_density > 3%` (`actual: 2.2%`), `security_hotspots_reviewed < 100%` (`actual: 100.0%`), **`branch_coverage < 80%` (`actual: 100.0%`)**, and **`coverage < 9%` (`actual: 9.6%`)**.
- **Documented Rationales for the 3 Reviewed Upstream Security Hotspots (`sonar-final-hotspots.json`):**
  1. `apps/web/src/lib/branding.ts:20` (`typescript:S5852`): Parses short 3/6-char CSS hex color strings (`#RGB`/`#RRGGBB`) from admin branding config; bounded input length prevents ReDoS.
  2. `apps/web/src/pages/dashboard.tsx:39` (`typescript:S2245`): `Math.random()` selects a decorative greeting sub-caption from a static UI array; zero security/ID/auth role.
  3. `apps/web/src/pages/not-found.tsx:13` (`typescript:S2245`): `Math.random()` selects a decorative 404 flavor message on the Not Found page; purely UI text.

| Measure | Baseline (`0ef7004`) | Local Final (`sonar-final.json`) | CI Run #15 (`sonar-ci-run15.json`) | Meaning / Interpretation |
|---|---:|---:|---:|---|
| Source lines / `ncloc` | 28,377 / 25,332 | **27,968 / 24,975** | **27,968 / 24,975** | `182` indexed app/contract files (tests excluded from `ncloc`) |
| Cyclomatic / cognitive complexity | 5,630 / 3,550 | **5,653 / 3,584** | **5,653 / 3,584** | Modest growth from explicit workflow & RBAC guards |
| Duplicated lines density | 2.2% | **2.2%** | **2.2%** | Below `3.0%` gate threshold |
| Bugs / Vulnerabilities | 3 / 0 | **0 / 0** | **0 / 0** (post-`S6439` fix) | All baseline & CI type-resolved `S6439` bugs fixed (`OK`) |
| Code smells / Tech debt | 177 | **178 / 1,203 min** | **196** (full Linux TS types) | `+18` type-aware TS hints visible under Linux POSIX symlinks |
| Overall Rel / Sec / Maint ratings | C / A / A | **A (1.0) / A / A** | **A (1.0) / A (1.0) / A (1.0)** | Evaluated on overall code (`ignoredConditions: false`) |
| Security hotspots reviewed | 0% (3 open) | **100.0% (0 open)** | **100.0% (0 open)** | 3 upstream UI hotspots reviewed Safe with per-file rationales |
| Overall Sonar coverage / branch | 0.0% | **9.6% (`100.0%` branch)** | **9.6% (`100.0%` branch)** | Gated (`coverage >= 9%`, `branch_coverage >= 80%`); UI tested via Playwright |
| `exhibit-workflow.ts` module | Uncovered | **`100.0%` line & branch** | **`100.0%` line & branch** | Sonar complexity = **`22`** (`cognitive = 16`), matching hand count **`22`** |

### Hand-Calculated Cyclomatic Complexity vs. SonarQube (`exhibit-workflow.ts`)

Per-function $V(G)$ ($1$ base + $1$ per `if`, `? :`, `&&`, `||`): `isAcquisitionYearAllowed` = **4** (`1` + `||` + `2× &&`); `isCollectiblePriceAllowed` = **3** (`1` + `||` + `&&`); `getExhibitState` = **3** (`1` + `2× if`); `isPublishAllowed` = **3** (`1` + `2× &&`); `validateExhibitTransition` = **9** (`1` + `4× if` + `2× ?:` + `2× &&`). Total = **`4 + 3 + 3 + 3 + 9 = 22`**, matching SonarQube (`sonar-lifecycle-module.json`) and CFG formula $E - N + 2P = 20 - 13 + 2(1) = 9$ for `validateExhibitTransition`.

![Control-Flow Graph of validateExhibitTransition showing V(G)=9 and Module Total=22](evidence/charts/cfg-validate-transition.png)

<!-- PAGEBREAK -->

## 4. Test Plan, Reconstructed Effort, Risk Register & Requirements Traceability

### Reconstructed Effort vs. PERT Estimate (`hours = (O + 4M + P) / 6`)

*Reconstruction Method:* Because Weeks 1–3 had no live stopwatch logs, initial rounded estimates (`29.0 h`) were replaced by combining Nov 24 member-reported baseline logs with objective git commit windows (`2026-11-21 20:13–20:15`, `2026-11-22` capture timestamps, `2026-11-24 01:50–02:30` `0.67 h` CI fix burst) and timed `2026-11-26/27` remediation reruns: **Burhan `7.25 h`**, **Ali `14.75 h`**, **Huzaifa `9.25 h`**, **Team Total `31.25 h`** vs. **`31.2 h`** PERT (`+0.05 h / +0.2%`).

| Work Package | Owner | O | M | P | PERT Est. | Reconstructed Actual | Variance |
|---|---|---:|---:|---:|---:|---:|---|
| Scope, requirements, risk, traceability | Burhan Ahmed | 2 | 3 | 5 | 3.2 | **2.25 h** | `-0.95 h` |
| Complexity, white-box, MC/DC, mutation, CI | Burhan Ahmed | 4 | 6 | 10 | 6.3 | **5.00 h** | `-1.30 h` |
| API partitions, OpenAPI spec/generator, API matrix | Syed Ali Akbar Naqvi | 4 | 6 | 9 | 6.2 | **8.75 h** | `+2.55 h` |
| Browser E2E (30 flows), a11y, ZAP/RBAC security | Huzaifa Ali | 5 | 7 | 11 | 7.3 | **7.25 h** | `-0.05 h` |
| Performance, DB outage recovery, remediation, PDF | Shared (Ali 6.00 h, Huzaifa 2.00 h) | 5 | 8 | 12 | 8.2 | **8.00 h** | `-0.20 h` |
| **Total** | **Team** | **20** | **30** | **47** | **31.2** | **31.25 h** | **`+0.05 h (+0.2%)`** |

### Risk Register (12 Risks) & Residual Risk Assessment

| ID | Risk Description | L×I | Mapped Technique, Depth & Linked Exit Criterion | Residual Risk & Final Status |
|---|---|---:|---|---|
| **P1** | Unvalidated exhibit published | **25** | 8-row MCC + 100% W1/W2 method coverage (`EC-1`), Stryker (`EC-4`), API + `UC-02-E1` | **Low:** Enforced at workflow & controller boundaries (`DEF-001` fixed) |
| **P2** | Unauthorized role changes state | **20** | 100% `PermissionGuard`/`Controller` (`EC-1`), `11/11` RBAC + read-back (`UC-03`) | **Low:** Change-sensitive `exhibit:validate` guard enforced (`DEF-003` fixed) |
| **Q1** | Evidence not reproducible in CI | **20** | Deterministic scripts, mandatory CI Sonar + `release-check` (`EC-4`), PRs `#4–#8` | **Low:** Self-contained Docker SonarQube + Postgres CI green (`45922533142`) |
| **P3** | Invalid year or price persisted | **16** | Production Zod tests + OpenAPI EP/3-pt BVA + 4-constraint generator (`EC-2`) | **Low:** Validated on `POST`/`PATCH` with read-back after every rejection |
| **P4** | Repeated write creates duplicate | **15** | Idempotent repeat-publish/PATCH API + `UC-02-A2`/`UC-06-A2` single-row checks | **Low:** UUID PK update semantics prevent duplicate rows |
| **P5** | Published returns to draft | **15** | `UT-TERMINAL-01`, widened Stryker 98.97%, API `400` read-back, `UC-02-E2` | **Low:** Terminal guard blocks reverse transitions server-side |
| **P6** | DB data lost/inconsistent on failure | **15** | Mock retry + `P2003` FK + real `docker stop/start` outage recovery (`EC-5`) | **Low:** Single row preserved across FK & container stop/start (`DEF-002` fixed) |
| **Q2** | Member viva & commit attribution | **15** | Verbatim prompt archive, Nov 24 disclosure, GitHub-linked PR commits, rehearsal | **Low-Medium:** Verbatim archive & per-member area walkthroughs documented |
| **P7** | Slow exhibit reads under load | **12** | 4×60s `k6` runs (`1` & `5` VUs, `sleep(1)`, `p95<=500ms`, `EC-3`) | **Low `<=5` VUs:** `16.40–28.16 ms` p95, `0%` errors (`PERF-01` single-host note) |
| **P8** | Screen inaccessible to AT/keyboard | **12** | Playwright Tab/Enter, 3-screen `axe-core` & Lighthouse (`EC-3`) | **Low:** `0` axe violations, Lighthouse `1.00` A11y across all 3 screens |
| **SEC-001** | Cookie `Secure=false` / preview headers | **12** | Cookie check + prod preview (`:4173`) & API (`:3000`) OWASP ZAP scan | **Low (Local) / Documented for TLS Prod:** API `:3000` clean under `helmet` |
| **SEC-DEP-01** | Prod dependency advisories (`26 → 7`) | **15** | `pnpm.overrides` applied + before/after `pnpm audit --prod` (`dependency-audit-after.json`) | **Low:** `19/26` fixed (`1 → 0` Critical); remaining `7` non-reachable in W1/W2 |

![5x5 Product and Project Risk Matrix plotting all 12 risks](evidence/charts/risk-heatmap.png)

### Requirements Traceability Matrix (`FR-01`..`FR-08`)

| Req | Workflow | Unit / Contract IDs | API / Generator IDs | Browser / Security / Perf Evidence | Status |
|---|---|---|---|---|---|
| `FR-01` | W1 | `UT-TRANSITION-REJECT-REQUIRED-01` | `API-POST/PATCH-EXHIBITNAME-1..8` (read-back) | `UC-01` (Main/A2 keyboard/E1), `axe-after-create` | **PASS** |
| `FR-02` | W1 | `UT-TRANSITION-REJECT-REQUIRED-01` | `API-POST/PATCH-CATEGORYID-8..12` (read-back) | `UC-01` (Main/E2 invalid category `400`) | **PASS** |
| `FR-03` | W1 | `UT-YEAR-01..09` (Zod + workflow) | `API-POST/PATCH-YEAR-11..22` (read-back + 4-constraint) | `UC-05-E1` (out-of-range year `1799`) | **PASS** |
| `FR-04` | W1 | `UT-PRICE-01..06` (Zod + workflow) | `API-POST/PATCH-PRICE-21..28` (read-back + type change) | `UC-01-A1` (`null`), `UC-05-A1` (clear) | **PASS** |
| `FR-05` | W1 | `ExhibitsService.create/generateDisplayId` | `API-POST-READBACK-01`, `API-EXHIBIT-404` | `UC-01/04/06`, `k6`, `db-recovery`, `db-outage-recovery` | **PASS** |
| `FR-06` | W2 | `UT-PUBLISH-01..08`, `PermissionGuard` | `API-LIFECYCLE-VALIDATE-01`, `401/403` read-back | `UC-02`, `UC-03`, `access-checks.json` (`11/11`), ZAP | **PASS** |
| `FR-07` | W2 | `UT-TRANSITION-T1..T8`, `ExhibitsController.update` | `API-LIFECYCLE-REJECT-01`, `PUBLISH-01` | `UC-02-E1`, `UC-03`, `cookie-security-check.json` | **PASS** |
| `FR-08` | W2 | `UT-TERMINAL-01`, Stryker `98.97%` | `API-LIFECYCLE-PUBLISHED-TO-DRAFT` (read-back) | `UC-02-A2` (idempotent), `UC-02-E2` (revert `400`) | **PASS** |

<!-- PAGEBREAK -->

## 5. White-Box Testing, W1/W2 Method vs. Istanbul Coverage, MCC/MC-DC & Mutation

### Resolving the V8 Branch Artifact: W1/W2 In-Scope Methods vs. Whole-File Istanbul AST Coverage

Under `@vitest/coverage-v8` (`coverage-all-business-logic.json`), `exhibits.controller.ts` (`53.99%` statements) and `exhibits.service.ts` (`46.01%` statements) reported `100.00%` branch coverage because **V8 bytecode coverage only allocates branch counters inside functions that execute at runtime**, ignoring branches inside uncalled out-of-scope methods. Running **`@vitest/coverage-istanbul@3.2.4`** (`coverage-istanbul-all-business-logic.json`) reports true compile-time AST coverage alongside the W1/W2 method breakdown (**46/46 unit tests pass** across `exhibit-workflow.test.ts` [17], `exhibit-contracts.test.ts` [15], `exhibits-controller-workflow.test.ts` [8], `permission-guard.test.ts` [5], `exhibit-recovery.test.ts` [1]):

| File | W1/W2 In-Scope Methods Only (Istanbul & v8) | Whole-File Istanbul Stmts | Whole-File Istanbul Branches | Whole-File Istanbul Funcs | Whole-File Istanbul Lines | Whole-File v8 Stmts / Branches |
|---|---|---|---|---:|---:|---|
| `exhibit-workflow.ts` | **100.00%** (`19/19` stmts, `30/30` br, `5/5` fn) | **100.00%** (`19/19`) | **100.00%** (`30/30`) | **100.00%** (`5/5`) | **100.00%** (`17/17`) | `100.00%` / `100.00%` |
| `permission.guard.ts` | **100.00%** (`15/15` stmts, `8/8` br, `2/2` fn) | **100.00%** (`15/15`) | **100.00%** (`8/8`) | **100.00%** (`2/2`) | **100.00%** (`12/12`) | `100.00%` / `100.00%` |
| `exhibits.controller.ts` | **100.00%** (`60/60` stmts, `44/44` br, `7/7` fn; L183–310) | **37.03%** (`60/162`) | **41.50%** (`44/106`) | **23.33%** (`7/30`) | **40.00%** (`56/140`) | `53.99%` / `100.00%` (v8 executed-fn) |
| `exhibits.service.ts` | **100.00%** (`66/66` stmts, `70/70` br, `10/10` fn; W1/W2) | **36.66%** (`66/180`) | **46.05%** (`70/152`) | **29.41%** (`10/34`) | **34.28%** (`48/140`) | `46.01%` / `100.00%` (v8 executed-fn) |
| **Combined 4-File Total** | **100.00%** (`160/160` stmts, `152/152` br, `24/24` fn) | **42.55%** (`160/376`) | **51.35%** (`152/296`) | **33.80%** (`24/71`) | **43.04%** (`133/309`) | `53.86%` / `100.00%` |

- **Line-by-Line Out-of-Scope Justification (`144/296` uncovered whole-file Istanbul branches in `47` uncalled functions):** `exhibits.controller.ts` lines `50–181` (`search`, `export`/`toCsv`, `stats`, `manufacturers`, `attributeValues`, `lookup`, `resolveMentions`) and `312–423`, `439–455` (`setTags`, `bulkUpdate`, `uploadImages`..`deleteImage`); `exhibits.service.ts` lines `148–250` (`stats`, `listManufacturers`, `listAttributeValues`, `lookupMany`), `269–364` (`findSimilar`), and `421–542` (`setTags`, `bulkUpdate`, category JSON filters) belong to excluded endpoints in `scope.md`.

### Complete MCC Truth Tables, MC/DC Pairs & State-Transition Matrix

| `isPublishAllowed` ($2^3=8$ MCC) | `C1` (`validated`) | `C2` (`name>0`) | `C3` (`cat!==null`) | $D$ | MC/DC Pairs & Other Rule Tables |
|---|---:|---:|---:|---:|---|
| `UT-PUBLISH-01` | T | T | T | **T** | **Publish MC/DC:** $C_1:(01,05)$, $C_2:(01,03)$, $C_3:(01,02)$ |
| `UT-PUBLISH-02` | T | T | F | **F** | **Year MCC ($n=4$):** `Y1` (`null`→T), `Y9` (`1800`→T), `Y10` (`2101`→F), `Y11` (`1799`→F), |
| `UT-PUBLISH-03` | T | F | T | **F** | `Y13` (`2000.5`→F), `Y14` (`2100.5`→F), `Y15` (`1799.5`→F), `Y16` (`NaN`→F); `Y2..8, Y12` infeasible |
| `UT-PUBLISH-04` | T | F | F | **F** | **Year MC/DC:** $C_1:(Y1,Y15)$, $C_2:(Y9,Y13)$, $C_3:(Y9,Y11)$, $C_4:(Y9,Y10)$ |
| `UT-PUBLISH-05` | F | T | T | **F** | **Price MCC ($n=3$):** `C1` (`null`→T), `C5` (`0`→T), `C6` (`-0.01`→F), `C7` (`Inf`→F), `C8` (`NaN`→F) |
| `UT-PUBLISH-06..08` | F | T/F | F/T/F | **F** | **Price MC/DC:** $C_1:(C1,C7)$, $C_2:(C5,C7)$, $C_3:(C5,C6)$ |

| Transition Test (`validateExhibitTransition`) | From State | Target State | Outcome & Reason |
|---|---|---|---|
| `UT-TRANSITION-ALLOW-NOOP-01` / `ALLOW-01` | `draft` | `draft` / `validated` | **Allowed** (`{ allowed: true }`) |
| `UT-TRANSITION-REJECT-REQUIRED-01` | `draft` | `validated` (blank name / `null` cat) | **Rejected `400`** (`Exhibit name is required` / `A category is required`) |
| `UT-TRANSITION-REJECT-UNVALIDATED-01` | `draft` | `published` | **Rejected `400`** (`An exhibit must be validated before it can be published`) |
| `UT-TRANSITION-VALIDATED-DISALLOWED-01` | `validated` | `draft` / invalid `published` | `validated -> draft` allowed (editorial un-validate); invalid `published` **rejected `400`** |
| `UT-TERMINAL-01` / `ALLOW-NOOP-01` | `published` | `draft` / `validated` / `published` | `draft`/`validated` **rejected `400`** (terminal); `published` allowed (no-op) |

### Widened Stryker Mutation (`98.97%`) & Real-Vitest Custom Mutators (`4/4`)

| Run / Scope | Total | Killed | Timeout | Survived | No Cov | Score & Survivor Analysis (`mutation-analysis.md`) |
|---|---:|---:|---:|---:|---:|---|
| Initial 7-test baseline (`exhibit-workflow.ts`) | 93 | 75 | 0 | **9** | **9** | `80.65%` (9 genuine survivors incl. L61–62 `#84/#86/#90` + 9 NoCov) |
| **Widened Pre-Kill** (3 core modules) | 194 | 175 | 0 | **17** | **2** | `90.21%` (expanded to `permission.guard.ts` & `exhibits.controller.ts:183-310`) |
| **Widened Final (`mutation-final.json`)** | **194** | **190** | **2** | **2** | **0** | **`98.97%`** (`permission.guard` `100%` [23/23], `controller` `100%` [78/78], `workflow` `97.85%` [91/93]; only 2 equivalent string literals `'validated'`/`'draft'` at L50–51 survive) |
| **Custom Mutators vs. Real Vitest** | **4** | **4** | — | **0** | — | **`100.00%`** (`PRICE-INCLUSIVE-ZERO`, `YEAR-INCLUSIVE-LOWER`, `YEAR-INCLUSIVE-UPPER`, `PUBLISH-AND-OR` run directly against real `vitest`) |

![StrykerJS Widened Mutation Analysis HTML Report (98.97% Total Score Across 3 Files)](evidence/screenshots/report-02-stryker-mutation.png)

<!-- PAGEBREAK -->

## 6. OpenAPI Specification, 4-Constraint Regeneration & 9-Row API Matrix

`docs/team/planning/openapi.yaml` specifies every endpoint tested. Running `pnpm test:data:constraints` verified live regeneration across **4 schema constraint types** (`change-summary.json`), and `pnpm test:api` (`SQE-1795721698365`, `api-run.json`) executed **93/93 live HTTP outcomes** against `museumos_sqe_test` with read-back after **every `POST`/`PATCH` rejection**:

| Endpoint & Method | Statuses Tested | Parameters Tested (EP & 3-Point BVA) | Executed Cases |
|---|---|---|---:|
| `POST /auth/login` | `200`, `401` | `identifier/password` (valid & invalid credentials) | 2 |
| `GET /auth/me` | `200`, `401` | authenticated session cookie vs. unauthenticated | 2 |
| `GET /categories` | `200`, `401` | category list lookup vs. unauthenticated | 2 |
| `GET /exhibits` | `200`, `400`, `401` | `limit` (`1, 100, 0, 101`), `sortOrder` (`asc, desc, __invalid__`), `yearFrom` (`1800, 2100, 1799, 2101, notanumber`) | 15 |
| `POST /exhibits` | `201`, `400`, `401`, `403` | `exhibitName` (len `1, 500, 0, 501, 2, 499`), `categoryId` (UUID/null/malformed), `year` (`1799..2101, null, 1995.5`), `collectiblePrice` (`-0.01, 0, 0.01, null, NaN`), `role` | 31 |
| `GET /health` | `200` | unauthenticated service health check | 1 |
| `GET /exhibits/{id}` | `200`, `401`, `404` | `id` (valid persisted UUID, unauthenticated, unknown UUID) | 3 |
| `PATCH /exhibits/{id}` | `200`, `400`, `401`, `403`, `404` | `exhibitName`, `categoryId`, `year`, `collectiblePrice`, `validated`, `published`, `validated/published` transitions, `role`, `id` + idempotent repeat publish | 33 |
| `DELETE /exhibits/{id}` | `204`, `401`, `403`, `404` | `id`, `role` (admin soft-delete, viewer/curator `403`, unauth `401`, missing `404`) | 4 |
| **Total (9 operations)** | **200/201/204/400/401/403/404** | **All W1/W2 + search + auth + delete parameters** | **93 / 93 PASS** |

| Constraint Change Proof (`pnpm test:data:constraints`) | Baseline Spec | Changed Spec | Verified Generator Output Shift |
|---|---|---|---|
| 1. Numeric Range (`CreateExhibit.year`) | `1800..2100` | `1810..2090` | `[1799,1800,2100,2101,1801,2099]` → `[1809,1810,2090,2091,1811,2089]` |
| 2. String Length (`CreateExhibit.exhibitName`) | `maxLength: 500` | `maxLength: 120` | Lengths `[1,500,0,501,2,499]` → `[1,120,0,121,2,119]` |
| 3. Data Type (`CreateExhibit.collectiblePrice`) | `type: number` | `type: integer` | `0.01` replaced with `1` valid / `0.5` invalid non-integer boundary |
| 4. Enum Extension (`SearchExhibitsQuery.sortOrder`) | `['asc', 'desc']` | `['asc', 'desc', 'relevance']` | Added `'relevance'` valid case alongside `'__invalid_enum__'` and `42` |

<!-- PAGEBREAK -->

## 7. Use Cases (`UC-01`..`UC-06`), 30 Playwright Tests, Accessibility, Security & Performance

### Use Case Specifications & Complete 30-Flow Playwright Suite (`30/30 PASS`)

| Use Case (Owner) | Precondition & Postcondition | Automated Flows (`tests/team/`, 1 Flow per Test — All 30 Passing) |
|---|---|---|
| **UC-01** Create Exhibit *(Burhan, 24I-3030)* | Authenticated `exhibit:write` + category; ends with 1 draft (`validated=false, published=false`) | `UC-01 Main` (creates + axe), `UC-01-A1` (null year/price), `UC-01-A2` (whitespace fix + keyboard `Tab`/`Enter`), `UC-01-E1` (blank name disabled/`400`), `UC-01-E2` (missing/bad category `400`) |
| **UC-02** Validate & Publish *(Ali, 24I-3079)* | Authenticated `admin` + valid draft; ends with single published row (`validated=true, published=true`) | `UC-02 Main` (validate + publish + axe), `UC-02-A1` (defer publish), `UC-02-A2` (idempotent repeat publish, 1 row), `UC-02-E1` (direct publish error guidance), `UC-02-E2` (published→draft revert `400`) |
| **UC-03** Access Control *(Huzaifa, 24I-3114)* | Catalogue live; enforces `401`/`403` boundaries with read-back | `UC-03 Main` (viewer UI badge + `200`), `UC-03-A1` (curator→admin handoff), `UC-03-A2` (`httpOnly`/`SameSite=Lax` cookie + `/exhibits`→`/login` + `401`s), `UC-03-E1` (viewer/curator `403` + read-back), `UC-03-E2` (`404` UI) |
| **UC-04** Search & Inspect *(Burhan, 24I-3030)* | Catalogue live; read-only (`updatedAt` unchanged) | `UC-04 Main` (search & detail `displayId`), `UC-04-A1` (category filter), `UC-04-A2` (`"No exhibits found"`), `UC-04-E1` (special chars / `yearFrom=notanumber` `400`), `UC-04-E2` (`"Exhibit not found"`) |
| **UC-05** Edit Before Validate *(Ali, 24I-3079)* | Curator owns unvalidated draft; edits metadata only | `UC-05 Main` (`year=1994, price=125` draft), `UC-05-A1` (clear year/price to `null`), `UC-05-A2` (rename within limits), `UC-05-E1` (`year=1799` `400` error), `UC-05-E2` (curator lifecycle `PATCH` `403`) |
| **UC-06** Write Failure Recovery *(Huzaifa, 24I-3114)* | Existing record + transient fault; ends with single updated row | `UC-06 Main` (abort keeps `1988`, retry saves `1999`), `UC-06-A1` (`503` retry saves `2001`), `UC-06-A2` (repeat `PATCH` = 1 row), `UC-06-E1` (`503` leaves `1988`), `UC-06-E2` (cleanup `404` + DB recovery) |

![Playwright HTML Test Report Showing All 30 Discrete Use-Case Flows Passing](evidence/screenshots/report-01-playwright-html.png)

### Accessibility (3-Screen Lighthouse + `axe-core`), Security (11 RBAC, ZAP, `pnpm.overrides`), Performance & DB Outage

- **3-Screen Lighthouse & Deduplicated `axe-core`:** `/exhibits`, Create modal `/exhibits?new=1`, and `/exhibits/:id` all scored **`1.00` Accessibility / `1.00` Best Practices / `0.82` SEO** (`0` `axe-core` violations across `45`/`32`/`34` passes; `5` deduplicated issues `A11Y-01`..`05`). **Why SEO is `0.82` (`9/11` weighted audits pass):** `meta-description` and `robots-txt` fail by design on an authenticated internal museum back-office SPA where search-engine indexing is undesired.
- **11-Check Live RBAC Matrix (`access-checks.json`, `statePreserved: true` after every `401`/`403`):** Unauthenticated `/exhibits`→`/login` + `GET`/`POST`/`PATCH` (`401`), Viewer `GET` (`200`), `POST` (`403` + UI `.text-destructive`), `PATCH` validate (`403`), Curator `GET` (`200`), `POST` (`201`), `PATCH` validate/publish (`403` × 2), Admin `PATCH` validate (`200`). Cookie `museumos.sid` verified `httpOnly: true`, `sameSite: "Lax"`, `path: "/"`.
- **OWASP ZAP (`:4173` + `:3000`) & `pnpm.overrides` (`26 → 7` Advisories):** Compiled `vite preview` (`:4173`) + direct API (`:3000`) recorded `104` instances (`0 High`; API returned **0 Medium/Low header alerts** under `helmet`; `:4173` preview noted `3` Medium CSP/XFO/SRI + `1` Low `nosniff`, tracked as `SEC-001`). Applying `pnpm.overrides` (`proxy-addr@2.0.8`, `body-parser@2.4.0`, `qs@6.17.1`, `multer@2.5.0`, `react-router@7.18.7`, `source-map-js@1.2.4`) cut `pnpm audit --prod` from **26 (`1 Critical`) to 7 (`0 Critical`, `dependency-audit-after.json`)**.

![OWASP ZAP Passive Security Scan Report (Vite Production Preview :4173 + Direct API :3000, 0 High)](evidence/screenshots/report-03-zap-passive.png)

- **Grafana `k6` Load & Real DB Outage Recovery:** `1 VU` (`27.77 ms` & `28.16 ms` p95, `1.04–1.05 req/s`) and `5 VUs` (`24.41 ms` & `16.40 ms` p95, `4.97–4.99 req/s`), **`0.00%` failures** (`sleep(1)` curator think time prevents `429` throttle; `5` VUs ran lower p95 because `1`-VU runs warmed V8/Postgres/Prisma caches). Real **`docker stop/start museumos-db`** outage test (`db-outage-recovery-run.json`) returned `500` on stopped DB, reconnected cleanly in `2` attempts (`afterFailure: { year: 1980, recordsWithId: 1 }`), and retried `[2024, 2024]` (`afterRetry: { year: 2024, recordsWithId: 1 }`, zero duplicates).

![Confirmed Major Defects Pareto and k6 Authenticated Read p95 Latency](evidence/charts/pareto-and-k6.png)

<!-- PAGEBREAK -->

## 8. Consolidated Findings Table, 5-Whys / Fishbone RCA, Weekly Progress & GQM

| Finding ID | Area | Affected Component & Root Cause | Severity | Fix / Current Disposition | Risk ID |
|---|---|---|---|---|---|
| **`DEF-001`** | API / Lifecycle | Unvalidated exhibit published `200`: boolean PATCH bypassed prerequisite & terminal guards | **Major** | Fixed via `exhibit-workflow.ts` + 8-row MCC + API/E2E checks (`Issue #1`) | **P1, P5** |
| **`DEF-002`** | API / Database | Search `500` & stale `search_tsv`: Prisma rejected multi-SQL + swallowed seed error | **Major** | Fixed via split SQL + fail-fast seed + forward migration (`Issue #2`) | **P6** |
| **`DEF-003`** | API / RBAC | Curator set `validated=true`: `PATCH` only checked `exhibit:write`, omitting `exhibit:validate` | **Major** | Fixed via change-sensitive `exhibit:validate` check (`Issue #3`) | **P2** |
| **`SONAR-S6439`** | Static Analysis | 6 JSX numeric conditionals risked leaking `0` in React DOM | **Major (Bug)** | Fixed across 5 TSX files via `Boolean(...)` (`commit 465760f`; CI Run #15 `0` bugs) | **Q1** |
| **`A11Y-01..05`** | Accessibility | Missing modal/field labels (`A11Y-01`), primary/toast contrast (`02, 05`), orphaned `<dt>/<dd>` (`03`), heading skip (`04`) | **Crit/Ser/Mod** | Fixed in `exhibits.tsx`, `exhibit-detail.tsx`, `globals.css`; `0` axe violations, Lighthouse `1.00` | **P8** |
| **`SEC-001` / `ZAP-01..04`** | Security / Headers | HTTP dev `cookie.secure=false`; `:4173` preview omitted CSP/XFO/SRI/nosniff (API `:3000` OK) | **Med/Low** | Documented deployment checklist: enforce `Secure=true` + nginx CSP/XFO/nosniff behind TLS | **P2, SEC-001** |
| **`SEC-DEP-01`** | Dependencies | 26 `pnpm audit --prod` advisories (`1` Crit `proxy-addr@2.0.7`, `14` High, `8` Mod, `3` Low) | **Crit/High** | **Fixed 19/26 via `pnpm.overrides` (`1 → 0` Crit, `26 → 7` total in `dependency-audit-after.json`)** | **SEC-DEP-01** |
| **`PERF-01`** | Perf / Outage | Single-host load capped at `5` VUs (`<=5 req/s`); 1 dead-socket eviction query after DB restart | **Minor** | Verified recovery & zero duplicates (`db-outage-recovery-run.json`) | **P6, P7** |

- **Pareto (`DEF-001`..`003` Major Functional):** 2/3 (**66.7%**) Invariant omissions (`DEF-001`, `DEF-003`); 1/3 (**33.3%**) Schema/seed drift (`DEF-002`). **5-Whys Summary:** `DEF-001/003` stemmed from boolean flags mutating directly in `PATCH` without a state/permission guard; `DEF-002` stemmed from Prisma rejecting multi-command SQL while `seed.ts` swallowed the error.

![Fishbone RCA for DEF-001 and DEF-003](evidence/charts/fishbone-def001.png)

![Fishbone RCA for DEF-002](evidence/charts/fishbone-def002.png)

### Weekly Progress (`weekly-report.md`) & GQM Metrics (`gqm-metrics.md`)

- **Weeks 1–2 (pre-Nov 21):** Offline setup and scope narrowing without contemporaneous logs (disclosed honestly). **Week 3 (Nov 21–22):** Initial commits (`fab31db`..`7682ad4`), isolated `museumos_sqe_test`, baseline Sonar/k6/a11y/audit captures, and `DEF-001`–`003` fixes. **Week 4 (Nov 24–27):** Nov 24 bulk push + Issues `#1–#3` + PRs `#4/#5`, followed by audit remediation PRs `#6`–`#8` (30 E2E, Istanbul + W1/W2 coverage, `pnpm.overrides`, mandatory Sonar CI, `S6439` fixes, Google Sheet proof).
- **GQM Indicators:** Defect Density = **1.33 / KLOC** (`3` defects / `2.26` scoped KLOC; `<= 2.0` target); Requirements Coverage = **8/8 (100%)** across unit/API/E2E; Defect Reopen Rate = **0/3 (0.0%)** (`<= 5%` target).

<!-- PAGEBREAK -->

## 9. Release Criteria (Actual vs. Target), CI Proofs & AI/Commit Transparency

| Release Criterion | Target | Actual Measured Status (2026-11-29) | Met? |
|---|---|---|---|
| **EC-1** Business Logic Coverage | 100% W1/W2 method coverage; Istanbul + v8 reported | **46/46** unit pass; **100.00% Istanbul branches (`152/152`) & stmts (`160/160`) across all 24 W1/W2 functions**; whole-file Istanbul `51.35%` branches (`152/296`) with 47 out-of-scope functions justified | **Yes** |
| **EC-2** OpenAPI & Live API Matrix | Full endpoint×method×status×param matrix; read-back; constraint proof | **93/93** HTTP outcomes (`9`-row matrix in `api-run.json`), read-back after every `POST`/`PATCH` rejection, **4-constraint** regeneration proof | **Yes** |
| **EC-3** E2E, RBAC & Accessibility | 1 flow/test; UC-03/04 UI; 3-screen Lighthouse; deduplicated axe | **30/30** discrete Playwright specs; **`11/11`** RBAC + read-back; **`0`** axe violations; all 3 screens Lighthouse **1.00 A11y / 1.00 BP / 0.82 SEO** (explained) | **Yes** |
| **EC-4** Mutation, Sonar & Mandatory CI | Widened Stryker >=80%; real Vitest mutators; mandatory overall Sonar CI | Stryker **98.97%** (`192/194`), custom **4/4**, SonarQube overall gate **OK (`ignoredConditions: false`, `0` bugs, `branch_coverage >= 80%`, `coverage >= 9%`)** locally & in CI Run #15 (`45911609511`) | **Yes** |
| **EC-5** Security, Deps, Perf & Outage | Prod+API ZAP; `pnpm.overrides` audit; k6 `<=500ms`; real `docker stop/start` DB recovery | ZAP `:4173` + `:3000` (`0 High`), `pnpm.overrides` cut advisories **`26 → 7` (`1 → 0` Critical)**, k6 `16.4–28.2 ms` (`0%` err), `docker stop/start` recovery PASS (`0` dupes) | **Yes** |
| **Final Release Decision** | All 5 exit criteria met + green mandatory CI + Google Sheet + AI archive | **RELEASE** — all 5 criteria met, mandatory CI green, Google Sheet Row 9 proof embedded, `31.25 h` actuals | **RELEASE** |

### Mandatory CI, Branch Protection & Live GitHub Proofs

`.github/workflows/quality.yml` unconditionally executes `bash scripts/team/ci-sonar-gate.sh`, enforces `test:coverage:all`, contains zero escape hatches (`0` `continue-on-error`, `0` `||`), and gates `release-check` (`needs: [quality]`). GitHub branch protection (`docs/team/evidence/ci/branch-protection.json`: `strict: true`, `contexts: ["quality"]`, `enforce_admins: true`) was verified via **Blocked PR `#4`**, **PR `#5`**, **PR `#6`**, **PR `#7`**, and **PR `#8`**.

![GitHub Actions Workflow Run Showing Mandatory Quality and Release-Check Jobs Green](evidence/screenshots/ci-01-github-actions-green.png)

![GitHub Pull Requests Page Showing Blocked PR #4 Open and Merged PRs #5-#7](evidence/screenshots/ci-02-github-prs-and-blocked.png)

### Area Ownership & Generative AI Use Summary (`ai-use.md` & Verbatim `ai-prompts-archive.md`)

- **Ownership:** Burhan (`24I-3030`: SonarQube, `V(G)=22`, MCC/MC-DC, Istanbul/v8 coverage, widened Stryker, CI, `UC-01/04`); Ali (`24I-3079`: OpenAPI spec, 4-constraint generator, 93-outcome API matrix, `UC-02/05`, GitHub PRs); Huzaifa (`24I-3114`: 30-flow E2E, `axe`/3-screen Lighthouse, RBAC/ZAP/`pnpm.overrides`, k6 & DB outage recovery, `UC-03/06`, packaging).

| Date / Tool | Output & Honest Disclosure | Member Checking & Ownership (`ai-use.md`) |
|---|---|---|
| Pre-Nov-21 / Copilot SDK | Initial `exhibit-workflow.ts` & early scope (*original prompts not saved*) | Verified against `0ef7004`; manual `V(G)=22` matched Sonar (`22`) |
| 2026-11-22–23 / Codex Desktop | Initial captures & overclaim/contract reconciliation (*early chat not exported*) | Team verified real `@museumos/contracts` tests & baseline hotspots |
| 2026-11-24 / Antigravity (Gemini) | Guard/controller tests, 6-UC E2E, controller save fix, `quality.yml`, `#1–#5` (*prompts 1–9 archived verbatim*) | Verified all commands; *Nov 24 `01:50` bulk commits pushed from one machine via `@sqe.local` emails; members defend owned areas in viva* |
| 2026-11-26–29 / Antigravity | 30 split E2E, prod+API ZAP, 3-screen Lighthouse, DB outage script, 9-row API/4-constraint, widened Stryker, Istanbul + W1/W2 coverage, `pnpm.overrides` (`26→7`, `0` Crit), `S6439` bug fixes, CI Sonar gate, Google Sheet & live UI/report/CI screenshots, docs (*prompts 10–17 archived verbatim*) | Verified every live capture independently; committed transparently via PR `#6` (`ali-akbar1214`), PR `#7` (`Huzaifa Ali <188929332+HuziafaAli@users.noreply.github.com>`), and PR `#8`–`#9` without rewriting history |
