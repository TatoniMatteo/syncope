# Architecture decision register — R20

Baseline: apache/syncope 7748a378ef0478c81cb2007ff63e8259c1a9a7eb. Status C = confirmed user constraint; P = recommended proposal pending design/implementation review; G = unresolved proof or approval gate. IDs are local research identifiers, not Core contracts. Detailed evidence, alternatives and acceptance are in the linked rounds.

| ADR | Status | Decision and rationale | Consequence / gate |
|---|---|---|---|
| A01 | C | Syncope 5, Enduser first, Console second; independent UX (PROJECT/R00/R03) | preserve capabilities, not legacy layouts |
| A02 | C | Immutable Core/REST, Wicket default untouched, React optional | unsupported functions documented, no silent removal |
| A03 | C | ASF-compatible distribution, no mandatory commercial dependencies (R01) | audit resolved artifacts and NOTICE; no MUI Pro |
| A04 | P | Same-origin Spring BFF + existing Java client (R04/R07) | opaque cookie, CSRF, explicit allowlist; concurrency/MFA/SSO proof |
| A05 | C/P | Existing entitlements and scopes only; shared operation registry proposed (R05) | server authoritative, no invented RBAC; exact call graphs |
| A06 | P | Separate additive artifacts, build-time opt-in preferred (R08) | prove archetype/WAR/Boot/Docker and unchanged Wicket |
| A07 | P | Vite SPA, npm workspace, React Router Data mode, Query, RHF, generated types (R07/R09) | exact versions and generation ordering gates; no Node production |
| A08 | C/P | Extensive customization confirmed; typed SDK and build-time composition proposed (R06/R08/R12) | runtime extension composition unresolved; no replacement of security host |
| A09 | C | Shared MUI, theme defined by file, one or two seeds or complete custom light/dark, distinct Console/Enduser seed (R11) | palette/contrast generation proof; no theme editing UI |
| A10 | P | Metadata-driven forms with direct editing, explicit scoped codecs (R13/R14) | preserve omitted/null, ETag, dynamic layout and partial outcomes |
| A11 | P | TanStack Table + MUI, server search/sort/page and FIQL AST/expert (R15) | accessible reorder, stable schema IDs; FIQL/column contract proof |
| A12 | C/P | WCAG 2.2 AA target, locale/theme preference; non-sensitive local persistence proposal (R16) | policy, translation inventory, administrative default APIs and cross-device decision |
| A13 | P | CSS/MUI motion and local loading, no animation library initially (R17) | reduced motion, measure/tune timing |
| A14 | P/G | Dashboard widget registry, CSS grid, community charts (R18) | aggregate authorization and relocation of admin views need review |
| A15 | P | Lazy routes, bounded fetch/cache/poll, server pagination (R19) | provisional budgets calibrated against measured baseline |
| A16 | C | No new automated tests until final project phase; targeted feasibility checks require agreement (PROJECT) | existing tests preserved; Java Selenium/Playwright evaluated later |
| A17 | G | Exact Core contracts, module and extension parity | feature-specific source trace before implementation; no parity claim from inventory |
| A18 | C | All writes only to TatoniMatteo/syncope; one branch syncope-5-react, one research commit followed by implementation commits | upstream strictly read-only |

## Change control
A proposal can become accepted only after applicable user/design review. Record superseding ADR and rationale, not silent edits to confirmed decisions. Changes that remove capabilities require explicit prior approval. Open issues do not authorize Core changes or weakened security. R21 includes hold points; no production implementation authorized by this study alone.
