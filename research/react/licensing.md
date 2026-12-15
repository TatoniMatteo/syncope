<!--
Licensed to the Apache Software Foundation (ASF) under one
or more contributor license agreements. See the NOTICE file
distributed with this work for additional information
regarding copyright ownership. The ASF licenses this file
to you under the Apache License, Version 2.0 (the
"License"); you may not use this file except in compliance
with the License. You may obtain a copy of the License at

  http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing,
software distributed under the License is distributed on an
"AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
KIND, either express or implied. See the License for the
specific language governing permissions and limitations
under the License.
-->

# R01 — ASF licensing and distribution compliance

Status: research complete at policy level; dependency audit pending; design decisions proposed for review.
Date: 2026-12-15.
Upstream baseline: apache/syncope commit 7748a378ef0478c81cb2007ff63e8259c1a9a7eb (5.0.0-SNAPSHOT).
Repository boundary: upstream is strictly read-only; all writes target TatoniMatteo/syncope.

## Scope and conclusions

React and Material UI Community are viable candidates on licensing grounds. This is not a legal certification of any future release. Exact package versions, transitive dependencies, bundled files, fonts, icons, and build tools have not yet been selected or audited. The ASF PMC and Legal Affairs remain authoritative for ambiguous licensing questions.

## Evidence

Official sources consulted on 2026-12-15:

- ASF third-party policy: https://www.apache.org/legal/resolved.html
- LICENSE/NOTICE guidance: https://infra.apache.org/licensing-howto.html
- Release policy: https://www.apache.org/legal/release-policy.html
- Source header policy: https://www.apache.org/legal/src-headers.html
- MUI X licensing: https://mui.com/x/introduction/licensing/
- CycloneDX npm tool: https://github.com/CycloneDX/cyclonedx-node-npm

Pinned source evidence:

- [Root POM](https://github.com/apache/syncope/blob/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/pom.xml#L29-L49): 5.0.0-SNAPSHOT, Apache parent 40.
- [Release profile](https://github.com/apache/syncope/blob/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/pom.xml#L2181-L2202): CycloneDX Maven plugin 2.9.3, makeAggregateBom in package under apache-release.
- [Cross checks](https://github.com/apache/syncope/blob/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/.github/workflows/crosschecks.yml): Maven build plus checkstyle, tools:verify-legal-files, modernizer and apache-rat checks.
- [Enduser POM](https://github.com/apache/syncope/blob/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/client/idrepo/enduser/pom.xml#L224-L233) and [Console POM](https://github.com/apache/syncope/blob/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/client/idrepo/console/pom.xml#L253-L262): module LICENSE and NOTICE copied to META-INF.
- Root LICENSE and NOTICE plus module-specific legal files already exist. Enduser legal files contain AdminLTE attribution. Review actual retained artifacts before removing legacy entries.

## R01-D01 — License admission

Prefer ASF Category A licenses, including Apache-2.0, MIT, ISC and applicable BSD variants. Verify exact SPDX expression and license text, not just a family name. Category B works may be distributed only subject to ASF conditions (including binary-only restrictions); do not assume minified JavaScript qualifies. Require explicit review before any Category B exception. Category X components cannot be included in ASF distributions. Missing, custom, ambiguous or conflicting license evidence fails the proposed admission gate until resolved. This is a conservative project proposal, not a claim that ASF prohibits every use of a non-Category-A development tool. Build-only, externally required and shipped components must be classified separately under the applicable policy.

For SPDX OR expressions record the actual selected license; for AND expressions satisfy every applicable term; WITH exceptions require review. Do not blanket-approve all BSD variants or infer permission from a package's public repository.

## R01-D02 — MUI and candidate dependencies

Only open-source MUI packages may be mandatory in the official application. Community MUI X is MIT; Pro/Premium are commercial and excluded from the proposed baseline, including trial use in official code. Evaluate packages individually, not by namespace.

| Candidate | Expected declared license | Status |
|---|---|---|
| React | MIT | Candidate |
| TypeScript | Apache-2.0 | Candidate |
| Vite | MIT | Candidate |
| @mui/material, @mui/system, @mui/icons-material | MIT | Candidate |
| MUI X Community date pickers, charts, tree view, data grid | MIT | Candidate |
| MUI X Pro/Premium | Commercial | Excluded |
| TanStack Query/Table/Virtual | MIT | Candidate |
| React Router | MIT | Candidate |
| React Hook Form, Zod | MIT | Candidate |
| React Flow | MIT | Candidate |
| Storybook | MIT | Candidate |
| Apache ECharts | Apache-2.0 | Candidate |
| CycloneDX npm | Apache-2.0 | Candidate |
| Material React Table | MIT | Candidate for R15 |
| bpmn-js | Specific license | Hold for review |

Except for the official MUI licensing distinction and CycloneDX tool metadata, these are preliminary expected licenses, not verified package-version evidence. No dependency is approved for shipping by this table.

## R01-D03 — Inventory and admission gate

Commit the chosen package manager lockfile; pin Node and package-manager versions in R08. Use frozen installations (npm ci if npm is selected). Never commit node_modules. Maintain an inventory of resolved direct, transitive, optional and platform-specific dependencies, and separately identify build/test-only and shipped code.

For each component record name/version, package URL, integrity, dependency path, scope, SPDX expression, actual license/copyright evidence, distribution location, obligations and review status. Inspect embedded/vendored files and copied snippets. Unknown licenses block approval. An SBOM is inventory evidence, not proof of license compliance. Prefer CycloneDX npm to align with the existing Maven release profile. Evaluate exact tool versions and their own dependencies during scaffolding.

CI should fail for unreviewed additions, prohibited distributed dependencies, missing evidence or stale legal inventories. A reviewed exception must identify exact package/version, reason, obligations and expiry/review condition. No silent bypass. Vulnerability scanning is a separate control.

## R01-D04 — Distribution and legal files

Keep authored sources, build configuration and lockfile in source distribution; do not commit generated bundles or dependency caches. Determine whether any generated files are legitimately required by the release build during R08. Build frontend resources from the corresponding source release and integrate them into the relevant Maven artifacts. Verify actual emitted JS/CSS chunks, dynamically imported modules, workers, fonts, icons, images and source maps (if distributed). A dependency graph alone can overcount unused dependencies or miss vendored assets.

Maintain separate source and binary inventories; include appropriate license texts and copyright notices for the contents actually shipped, retaining upstream notices and satisfying applicable obligations. NOTICE is not a dump of all license texts. Preserve existing module META-INF legal-file conventions and inspect final archives. Preserve required license comments or provide equivalent compliant accompanying notices; verify minification configuration. No third-party legal notices may be removed merely because Wicket is being replaced.

Generate frontend SBOM and reconcile its scope with the Maven SBOM; decide publication and aggregation format in R08. Do not claim Maven's existing BOM automatically sees npm code.

## R01-D05 — Source headers and assets

Use ASF headers on new contributed TS/TSX, CSS, HTML and other comment-capable source formats as applicable; preserve third-party headers. JSON cannot contain comments: document targeted handling in RAT configuration for non-commentable/generated files, without broad exclusions. Review documentation headers before any upstream submission. Do not add ASF ownership headers to third-party files. Audit fonts, SVGs, icon data, images and templates independently. Prefer system fonts initially and locally packaged approved assets; avoid mandatory public CDN requests. Generated concept mockups are research references, not approved release assets. Respect Apache branding and trademark rules separately from code licensing.

## Alternatives and rationale

- Rely on npm metadata alone: rejected as inadequate for bundled and vendored code.
- Automatically reject every non-A license irrespective of scope: not an ASF requirement; conservative review gate is preferred over misclassifying build-only tools.
- Separate frontend compliance pipeline: avoid duplicating existing Maven release controls; use npm-native evidence with Maven integration.
- Commercial MUI extensions: rejected for the proposed official baseline; evaluate open alternatives in R15.

## Implementation acceptance criteria (future)

1. Clean frozen frontend install and build integrated with Maven, with pinned versions and no dependency cache in source artifacts.
2. Versioned dependency evidence and generated CycloneDX inventory; direct/transitive changes trigger review.
3. No unapproved distributed dependencies, commercial MUI components or unknown license evidence.
4. Verify actual output bundles and final JAR/distribution archives against legal inventory.
5. Correct LICENSE/NOTICE and copyright attribution retained for each distributed artifact.
6. Existing RAT and legal-file checks remain effective for new source formats; narrow documented exclusions only.
7. No mandatory external CDN access; all shipped assets inventoried.
8. Build/release checks exercised on representative supported platforms; source release can produce corresponding binary artifacts.

## Open items and handoff

R08 must establish Maven integration, package manager, Node distribution, artifact inventory, SBOM merge/publication, offline build expectations and RAT configuration. R09/R11/R15 select exact library versions. Actual resolved dependency/license audit and archive checks are mandatory in foundations before release readiness. Seek ASF legal guidance for unclear licensing or category exceptions. No code, lockfile, CI or release artifacts created in R01.

Next: R02 current architecture.
