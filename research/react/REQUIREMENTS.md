# Requirements

Initial baseline, subject to refinement through research. Acceptance criteria are design targets, not verified behavior.

| ID | Requirement | Acceptance criterion |
|---|---|---|
| REQ-01 | Consistent inputs | Shared visual and interaction states, including read-only, disabled, invalid, focus, icons and sizing; documented in showcase |
| REQ-02 | Shared base page | Common shell and page contract for applications and extensions |
| REQ-03 | Modern visual design | MUI theme and documented design tokens; no arbitrary per-page styling |
| REQ-04 | Extensibility | Branding, declarative configuration and documented extension contracts without a fork |
| REQ-05 | Accessibility, locale, theme | WCAG 2.2 AA target, keyboard and screen-reader support, runtime language and theme changes, persisted preferences |
| REQ-06 | Motion | Shared motion tokens, reduced-motion support and measured rendering cost |
| REQ-07 | Loading | Local skeletons/progress/error states; no unnecessary global blocking; background refresh preserves usable data |
| REQ-08 | Authorization | Inventory existing Core entitlements and scopes; consistent route, action, widget and query guards; no knowingly unauthorized requests; server remains authoritative |
| REQ-09 | Productivity | Simplify common workflows and preserve navigation/filter context |
| REQ-10 | CRUD interaction | Prefer direct editing, sections, drawers or inline editing where appropriate; retain sequential flows only where justified |
| REQ-11 | Dashboard | Configurable authorized widgets, meaningful and documented metrics, independent loading, bounded query cost and error isolation; zero widget queries on login critical path |
| REQ-12 | ASF compliance | Audit exact dependency versions, transitive licenses, source and binary distribution, LICENSE/NOTICE, assets and headers |
| REQ-13 | Security | Anonymous credentials server-side only; assess sessions, SSO, CSRF, logout, domain isolation and authorization |
| REQ-14 | Compatibility | Inventory current features, modules, extensions, configurations, deployment and migration impacts |
| REQ-15 | Performance | Establish reproducible budgets and representative datasets; measure startup, interactions, query cost and bundle size |
| REQ-16 | Optional frontend coexistence | Wicket remains default; React is opt-in via a simple supported dependency, profile or configuration mechanism; only selected frontend routes, filters and security configuration are active; existing Wicket customizations and deployments continue working. |

| REQ-17 | Independent UX redesign | Preserve functional capabilities and document intentional changes; do not reproduce Wicket layouts or interaction patterns 1:1; design native React composition and modern UX. |
| REQ-18 | Immutable Core | Existing Core code and REST contracts remain unchanged; new frontend/BFF uses existing APIs; unsupported capabilities are redesigned or explicitly deferred. |

All requirements apply across Enduser and Console where relevant. Core changes are prohibited; limitations must be documented and addressed in frontend/BFF only. Exact APIs, libraries and thresholds are not finalized.
