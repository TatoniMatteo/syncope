# Syncope 5 React frontend redesign

Status: research completed; implementation is tracked in subsequent commits. Baseline: apache/syncope master at 7748a378ef0478c81cb2007ff63e8259c1a9a7eb (2026-12-15).

## Vision
Redesign the Enduser first and Console second, sharing a coherent, accessible, extensible Material UI design system. Preserve Core business logic and functional parity unless an explicit decision documents a frontend change. Target Syncope 5, not 4.x.

## Constraints
- React and MUI; no mandatory commercial dependencies. Verify ASF third-party licensing, distributed bundles, assets and transitive dependencies.
- Never expose anonymous technical credentials to the browser. Preserve server-side authorization and existing authentication semantics.
- Reuse existing entitlements, improving consistency rather than inventing a replacement authorization model.
- Support customization without forking; shared application shell; progressive non-blocking loading.
- Research before implementation. Pin source revisions, cite official documentation, compare alternatives and record decisions. Proposed technologies (TypeScript strict, Spring BFF, Vite, TanStack Query, React Hook Form, Storybook) remain subject to study.
- Use a single project branch, `syncope-5-react`, on the personal fork. Consolidate the complete research and F00 decisions into one documentation-only commit, then keep implementation changes in separate, reviewable commits on that branch. Implementation agents receive bounded specifications after design review. Never write to the upstream repository.

See REQUIREMENTS.md and ROADMAP.md.

## Repository write boundary (mandatory)
`apache/syncope` is strictly read-only. All writes, including commits, branches, issues, pull requests, comments and settings changes, must target `TatoniMatteo/syncope` only. Never write to the upstream repository. This overrides any earlier wording about upstream PR approval.

## Frontend coexistence (confirmed)
Wicket remains supported and unchanged by default. React is an optional alternative, independently selectable for Enduser and later Console through a simple supported deployment or configuration mechanism. No removal of Wicket or forced migration. Properties are not mandatory: Maven dependency/profile selection is also acceptable. The exact selector, module layout, dependency isolation and Spring auto-configuration strategy remain to be designed and validated in R08.

## Independent UX redesign (confirmed)
Preserve functional behavior and business rules, not Wicket visual layouts, page hierarchy, interaction patterns or class architecture. React is a new UX designed with native React composition and MUI; existing UI and extension points are evidence of capabilities, not templates to reproduce.

## Immutable Core boundary (confirmed)
Core must not be modified, including REST contracts and business logic. Recover existing functional capabilities, improve UX and efficiency, not Wicket implementation details. Use existing Core APIs and Wicket-independent client infrastructure. If a desired feature cannot be achieved safely within existing APIs, document the limitation and redesign or defer it; never change Core. This supersedes previous wording permitting justified Core changes.

## Confirmed product and research decisions
- Enduser fully responsive; Console desktop-first with usable smaller-screen layouts.
- Extensive customization, including whole pages and application shell, while preserving security invariants.
- Administrative UI configuration where existing Core APIs permit; deployment configuration and personal preferences remain distinct. Shared MUI visual identity confirmed: spacious Enduser, compact Console. Theme definition and branding are deployment file configuration, not administrative UI settings. Personal light/dark/system mode selection remains a preference within the configured theme; no UI editing of theme tokens. Administrative UI configuration for other supported settings and personal preferences confirmed.
- Any proposed removal or replacement that drops existing functionality requires explicit prior user discussion and approval.
- TypeScript strict, Storybook and linting accepted. Defer new automated test implementation to the final project phase; evaluate Java Selenium or Java Playwright for browser tests, consistent with existing Java tests. Do not remove existing tests or equate deferred tests with validated behavior; targeted feasibility checks remain distinct and require agreement.
- Independent research project, no release commitment or upstream PR action. Add React without disrupting existing Wicket. A potential future PR is outside current scope; upstream write prohibition remains absolute.
- User-facing research summaries should be concise; detailed evidence belongs in repository documents.

- Confirmed palette strategy: generate complete light/dark schemes by default from one seed (#28A745 Console, #DC3545 Enduser), optionally a second secondary seed; support fully custom light and dark palettes through file configuration. Shared visual system does not require identical brand color. Both modes always supported.
