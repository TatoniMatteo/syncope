# Research roadmap

No production implementation before relevant research and design review. Each round records source commit, evidence, as-is behavior, requirements, alternatives, licensing implications, decision status, risks and acceptance criteria. Prototypes may be commissioned to resolve specific uncertainties.

| Round | Topic | Deliverable |
|---|---|---|
| R00 | Vision and requirements | PROJECT.md, REQUIREMENTS.md, ROADMAP.md |
| R01 | ASF compliance | licensing.md |
| R02 | Current architecture | current-architecture.md |
| R03 | Feature inventory | feature-inventory.md |
| R04 | Authentication and sessions | authentication.md |
| R05 | Existing entitlements and scopes | authorization.md |
| R06 | Extensibility | extensibility.md |
| R07 | API contracts | api-contracts.md |
| R08 | Build, Maven, archetypes, packaging | build-and-deployment.md |
| R09 | React architecture | frontend-architecture.md |
| R10 | Component inventory | component-inventory.md |
| R11 | MUI design system | design-system.md |
| R12 | Shared application shell | application-shell.md |
| R13 | Dynamic forms | dynamic-forms.md |
| R14 | Interaction patterns | interaction-patterns.md |
| R15 | Data tables | data-table.md |
| R16 | Accessibility and personalization | accessibility.md |
| R17 | Motion and loading | motion-and-loading.md |
| R18 | Dashboard | dashboard.md |
| R19 | Performance | performance.md |
| R20 | Consolidated architecture | target-architecture.md and ADRs |
| R21 | Implementation plan | bounded agent specifications |

R00 draft established. R01 policy-level research documented in licensing.md; exact dependency and distribution audit deferred to foundations. R02 baseline architecture documented in current-architecture.md; optional Wicket/React coexistence confirmed. R03 baseline feature catalogue documented in feature-inventory.md; operation-level parity verification remains open. R04 authentication design baseline documented in authentication.md; MFA proof, SSO correlation and token/concurrency validation remain implementation gates. R05 authorization baseline documented in authorization.md; operation-level call graphs and complex scope checks remain implementation gates. R06 extensibility design documented in extensibility.md; independent UX redesign confirmed; packaging/runtime module composition remains an implementation gate. R07 API contracts documented in api-contracts.md; immutable Core boundary confirmed; exact wire contracts and generation proof remain implementation gates. R08 packaging design documented in build-and-deployment.md; effective POM, build and deployment/extension PoCs remain implementation gates. R09 frontend architecture documented in frontend-architecture.md; exact package versions, physical workspace and runtime composition remain implementation gates. New automated tests deferred to final phase per PROJECT.md. R10 component capability inventory documented in component-inventory.md; specialized behavior, exact dependencies and BPMN licensing remain gates. R11 design system documented in design-system.md; seed-based light/dark palette strategy confirmed; sizing, role mapping, theme schema and visual/accessibility validation remain provisional. R12 shared application shell documented in application-shell.md; navigation IA, exact slot contracts and runtime validation remain open. R13 dynamic forms documented in dynamic-forms.md; exact codecs, layout/default compatibility and scoped mutation semantics remain implementation gates. R14 interaction patterns documented in interaction-patterns.md; feature-specific workflow semantics and final UX validation remain open. R15 data tables documented in data-table.md; exact FIQL and column semantics remain gates. R16 accessibility and personalization documented in accessibility.md; preference storage and administrative configuration policy remain open. R17 motion and loading documented in motion-and-loading.md; timing and reduced-motion behavior require validation. R18 dashboard documented in dashboard.md; aggregate authorization and metric semantics remain gates. R19 performance documented in performance.md; budgets provisional and not measured. R20 consolidated architecture and decision register documented in target-architecture.md and ADRs.md. R21 bounded agent specifications and implementation/validation gates documented in implementation-plan.md. All 22 research rounds R00–R21 are documented; research is complete at design level, not implementation or release approval. No application changes, builds, or tests performed in R15–R21. F00 decisions approved and recorded in F00-architecture-review.md. Research uses pinned upstream master revisions; baseline changes must be recorded. Implementation sequence: foundations, vertical slice, Enduser parity, Console migration. Keep the full research and F00 decisions in one documentation-only commit on syncope-5-react, followed by separate implementation commits.
