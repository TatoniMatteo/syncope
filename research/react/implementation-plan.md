# R21 — Implementation plan and bounded agent specifications

Status: research handoff, not authorization to implement. Baseline apache/syncope 7748a378ef0478c81cb2007ff63e8259c1a9a7eb. Read PROJECT.md, REQUIREMENTS.md, target-architecture.md, ADRs.md and relevant rounds before any implementation. All writes only TatoniMatteo/syncope. Use the single approved syncope-5-react branch: one consolidated research/F00 documentation commit followed by separate implementation commits. Preserve the pinned baseline and review any change to it. Never write upstream. Core and default Wicket unchanged, React opt-in. Enduser first. No new automated tests until final phase; build, compilation, lint and type checking are approved per F00; targeted runtime experiments and manual execution require separate agreement. Existing tests preserved. Do not claim checks not executed.

## Agent contract (applies to each bounded round)
Input: approved branch/base SHA, named round, linked research and feature IDs, allowed modules and explicit authorization for commands/checks. Before code: inspect exact source and call graph at baseline; list APIs/DTOs/entitlements/scope/config/optional dependencies and expected states, list intended files and risks, stop for incompatible or missing Core capability. No speculative framework or broad unrelated refactor. Use existing conventions, ASF headers, locked reviewed dependencies. No changes to Core or Wicket behavior; no feature removal without approval. Use stable IDs and public contracts. Keep secrets out of logs, bundles and storage. No generated build outputs committed. No upstream PR/issue/comment. If an assumption fails, report and stop affected slice; do not weaken security or invent APIs.
Output: small reviewable diff/commit, changed-file list, rationale, traceability to existing operations and requirements, known limitations, checks actually run with outcomes (NOT RUN when deferred), next dependencies, questions. No automatic advancement past approval gates. Each round is one coherent slice; split by feature or endpoint if diff becomes too broad. Exact source paths verified before creation.

## Phase F — Foundations (design review before execution)
| ID | Bounded task | Dependencies | Exit evidence / hold |
|---|---|---|---|
| F00 | Freeze review decisions and branch/base; resolve open gates, dependency/license candidate inventory | R20 | approved ADR list and allowed commands; no application changes |
| F01 | Add isolated minimal Enduser React Maven artifact and opt-in selector; preserve existing archetype defaults | F00,R08 | POM/selector diff, dependency isolation design; effective POM/build proof only if approved |
| F02 | Minimal npm/Vite/TS strict workspace + MUI shell served by BFF, context path and assets | F01,R09 | pinned lockfile, reproducible build recipe, no Node production; packaging proof gate |
| F03 | BFF OpenAPI + generated client vertical contract, typed error/CSRF transport | F02,R07 | one safe endpoint contract and generation ordering, no generic proxy |
| F04 | Anonymous/authenticated/restricted session design and login/logout, cookie/CSRF chains | F03,R04 | explicit state transition table, request-local client and refresh/logout coordination; security proof gate |
| F05 | Host authorization registry, route/query guards, domain/delegation cache isolation | F04,R05 | operation mapping and conservative unknown behavior; no extra Core privilege |
| F06 | Shared theme/config, locale, accessibility primitives, loading/error and Storybook shell | F02,F05,R11/R12/R16/R17 | one/two seed and custom palette contract, both modes, review visual states |
| F07 | Public extension SDK, typed slots/registry, build-time composition | F06,R06 | demonstrable replacement/additive contract, security outside replaceable subtree; runtime packaging separate gate |
| F08 | Dynamic form primitives and profile vertical slice | F03–F07,R13 | one real profile read/edit flow, metadata, ETag/diff/omitted values, no fake backend; approve vertical slice before expansion |

## Phase E — Enduser parity
Use R03 EU-01–18 inventory, not invented endpoints. Each row expands into separate small agents by actual operation, including loading/empty/error/denied/partial states, translations, layout configuration and scoped mutation. Reuse shared pieces only when concrete need. 
| ID | Task | Dependencies / exit |
|---|---|---|
| E01 | Login variants, registration/CAPTCHA, password reset and mandatory change | F04; exact public/restricted flows, no technical credential leak |
| E02 | MFA challenge/enrollment/recovery and reauthentication | E01; proof gate for purpose-bound credentials and restricted states |
| E03 | Profile fields, memberships/relationships, dynamic layouts, binary and self-service mutation | F08; preserve layout resolution and existing Core contract |
| E04 | Enduser dashboard and navigation, preferences, responsive layout | E03,F06; authorized self-service and no admin widgets |
| E05 | Conditional IdM/AM and extension self-service feature slices | E01–04,F07; individually map EU feature inventory and actual installed module APIs |
| E06 | OIDC/SAML provider adapters and callbacks where installed | F04,E01; correlation/logout and token leakage proof |
| E07 | Enduser packaging and customer extension review | E01–06; feature ledger complete, unresolved behaviors explicit; do not claim parity until verified |

## Phase C — Console parity
Start only after Enduser architecture review. Reuse host/design-system without importing Enduser app. R03 CO/IdM/AM/extension inventory is mandatory checklist; expand each group into one directory/read/edit/operation family per agent.
| ID | Task | Dependencies / exit |
|---|---|---|
| C01 | Add Console optional artifact and shell/navigation/domain/delegation | E07,F05–07; Wicket default untouched, exact Console auth semantics |
| C02 | Shared table, server pagination/sort, column preferences and FIQL builder/expert mode | C01,R15/R16; actual query APIs and accessible controls |
| C03 | User/group/any object/realm directory and detail slices | C02,R13/R14; separate each entity CRUD, membership, attributes, actions, batch outcomes |
| C04 | Types/schema/configuration/policies/security administration slices | C02/03; exact entitlements and dependent forms; no global config privilege |
| C05 | Tasks, reports, audit, logs, notifications, FIQL saved queries and remaining IdRepo operations | C02/03; preserve execution and result semantics, specialized editors |
| C06 | IdM connector/resource/mapping, topology, provisioning/remediation, CSV and merge | C03/04; separate modules and workflows; preserve partial outcomes |
| C07 | AM, WA administration and official optional extensions | C01–05,F07; feature-specific operation and module availability map; BPMN/legal gate where applicable |
| C08 | Dashboard widgets, jobs, access tokens/system and extension contributions | C02/05/07 as applicable; aggregate authorization approval, correct metrics and no login-path fetch |
| C09 | Administrative defaults and customization integration | C02/08; existing API feasibility and user-approved preference policy |
| C10 | Console packaging, archetype and customer extension compatibility review | C01–09; full feature ledger, no silent regression, unchanged Wicket path |

## Phase V — final validation and release-readiness (explicitly deferred)
V01: review current Java FIT/Selenium setup and compare Java Selenium vs Java Playwright (licensing, browser binaries, CI, existing Java/Maven conventions); select with user. Add new tests only now after approval. V02: security/auth/session, concurrency, CSRF, SSO/MFA, permissions and cross-domain/delegation negative scenarios. V03: functional parity matrix R03, CRUD/ETag, FIQL, batch/partial outcomes, extension and packaging paths, Wicket regression. V04: WCAG/manual keyboard/screen-reader/contrast/reflow/locales and visual review; automated accessibility checks supplement manual. V05: R19 reproducible performance benchmark and memory/network/bundle checks, calibrate budgets. V06: resolved dependency and distribution legal audit, migration/admin/developer docs, supported configurations and known limitations; no upstream action or release commitment.
Each V round split into bounded suites by feature; record PASS/FAIL/SKIPPED/NOT RUN and evidence, no false certification. Failures create explicit remediation slices, not scope reductions.

## Traceability and review gates
Maintain feature ledger with R03 ID, source path/operation, API and entitlement, frontend location, status (inventoried/spec/implemented/verified/blocked), config/module predicates, differences and approval reference. Requirement mapping: F01/F02/E07/C10 REQ-14/16; F03–05 REQ-08/13/18; F06/F07 REQ-01–07; E/C slices REQ-09/10/17; C08 REQ-11; V REQ-05/12/14/15. Review before foundations, after security proof, after Enduser vertical slice, before Console, before final validation. Exact package versions, physical paths, runtime extension mechanism, administrative defaults, dashboard permissions and performance budgets are not finalized. Do not start implementation without explicit user review. Research complete at design level only; no build, test or application change made.
