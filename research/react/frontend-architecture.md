# R09 — Native React architecture

Status: proposed architecture baseline; no implementation or runtime validation. Baseline apache/syncope 7748a378ef0478c81cb2007ff63e8259c1a9a7eb. Core unchanged; Wicket untouched/default; all writes to fork. Independent research, no release commitment. Enduser first, Console later. Preserve functional outcomes, not existing Wicket architecture. Feature removal/replacement that drops functionality needs prior user approval.

## Evidence and technology choices

React official guidance favors minimal state, derived values and component composition (https://react.dev/learn/thinking-in-react, https://react.dev/learn/choosing-the-state-structure, https://react.dev/learn/managing-state). React Router supports Declarative, Data and Framework modes (https://reactrouter.com/start/modes, https://reactrouter.com/how-to/spa). TanStack Query supports serializable unique query keys and cancellation via AbortSignal; default staleness/refetch/retry behavior must be configured deliberately (https://tanstack.com/query/latest/docs/framework/react/guides/query-keys, https://tanstack.com/query/latest/docs/framework/react/guides/query-cancellation, https://tanstack.com/query/latest/docs/framework/react/guides/important-defaults). RHF supports controlled component integration, granular form-state subscriptions and dirty tracking (https://react-hook-form.com/docs/usecontroller/controller, https://react-hook-form.com/docs/useformstate, https://react-hook-form.com/docs/useform). Zod requires strict TypeScript (https://zod.dev/). R07 supplies generated contract approach and R08 packaging constraints.

| Library | Purpose | Status / expected license |
|---|---|---|
| React, ReactDOM | Rendering and composition | confirmed React; MIT expected |
| TypeScript | Static types, strict | confirmed strict; Apache-2.0 expected |
| Vite | Native development/build | preferred; MIT expected |
| MUI Material + Emotion | Shared design system | confirmed MUI; MIT expected |
| React Router | Client routing | preferred Data mode; MIT expected |
| TanStack Query | Remote data state | preferred; MIT expected |
| React Hook Form | Local form control | preferred; MIT expected |
| Zod | Runtime boundary and local form validation | preferred; MIT expected |
| i18next/react-i18next | Localization | preferred; MIT expected |
| openapi-typescript/openapi-fetch | BFF contract types and transport | R07 candidates; MIT expected |
| Storybook | Component showcase | confirmed; MIT expected |
| ESLint/typescript-eslint/Prettier | Lint and formatting | confirmed linting; MIT expected |
| Redux/Zustand/XState | Additional state orchestration | not baseline; add only for proven needs |
| Next.js/SSR frameworks | Full-stack frontend | unnecessary for same-origin Spring BFF |
| Module Federation | Independently built modules | deferred R06/R08 feasibility |

Expected licenses are not version-specific verification or approval to distribute. R01 audit applies to exact versions, peer/transitive dependencies, tooling, assets and emitted bundles. No commercial MUI X features. Table, chart, topology, editors and specialized libraries are R10/R15/R18 decisions. Do not select latest versions blindly; pin mutually compatible React/MUI/Vite/TS/Node stack in implementation foundation.

## R09-D01 — Workspace and dependency boundaries

Prefer a single npm workspace and lockfile, independently built applications, shared packages and optional extension packages. Illustrative logical layout (physical location and Maven build owner R08):
frontend/apps/enduser, apps/console; packages/api-client, platform, design-system, extension-sdk, i18n; extensions/am, idm, flowable, oidcc4ui, saml2sp4ui, scimv2 as needed.
Start with real Enduser vertical slice; do not generate empty Console or extension packages or speculative framework abstractions. Shared platform owns session/authz, configuration, router assembly, preferences, extension registration and host services; design-system owns theme, reusable UI and stories; api-client owns generated transport contracts, middleware and generic errors, not React feature behavior; extension-sdk exposes stable typed contracts and supported host-service access without importing app internals. i18n can initially live in platform and split when useful. Public SDK must not create circular dependencies with platform; contract-only interfaces or injected services. Feature-specific hooks and adapters live beside feature. Applications are composition roots; official extensions depend on public SDK and shared approved packages, not application internals. Do not export every file; package exports define API. No app-to-app imports, no deep imports into internal packages, no cycles. Host and extension peer dependencies share single React/ReactDOM/MUI/Emotion/query/router/SDK contexts; runtime delivery remains R08 PoC. No multi-package build complexity solely for conceptual separation: directories may precede separate packages when independent contracts unnecessary.

Example Enduser feature:
src/app/{bootstrap,providers,routes}
src/features/profile/{api.ts,queries.ts,model.ts,ProfilePage.tsx,ProfileForm.tsx,components/}
src/features/security/...
src/features/registration/...
src/features/requests/...
src/shared/ only for genuinely app-wide reusable utilities.
Avoid compulsory folders per feature, global dumping grounds (components/services/utils), universal base components, generic CRUD superclass, class-based page inheritance. Keep related behavior colocated and cross-feature dependencies explicit. Shared generic directory/form/renderers extracted once semantics understood in R10–R15.

## R09-D02 — React patterns

Functional components, composition through props/children/slots; custom hooks encapsulate reusable stateful behavior; pure functions for domain-independent transformation and validation; explicit providers for stable cross-cutting services; typed registries for extensions and dynamic fields; adapters for Core-facing BFF DTOs and UI view models only when shape differs. Hooks do not share state merely by being reused. No dependency injection container, service locator, singleton mutable global, event bus or framework on top of React. No mapping each Wicket class to component. Avoid wrappers that simply mirror MUI props; use MUI directly for primitives and shared components for actual repeated semantics (field, loading/error, page, action contracts). Prefer ordinary TypeScript functions and types over class hierarchies. Effects synchronize with external systems, not derive values or execute user mutations on mount; compute derived data in render, handle actions in events. StrictMode in development; effect cleanup, idempotent read setup. Never rely on memo/useMemo as correctness guarantee; optimize measured hot paths. Hooks unconditional per React rules.

## R09-D03 — State ownership

| State | Owner | Examples |
|---|---|---|
| Server state | TanStack Query | profile, entities, metadata, session snapshot, authorization snapshot, dashboard data |
| Local component | useState | expanded section, dialog open, temporary selection |
| Complex local flow | useReducer + discriminated union | enrollment UI, multi-step operation state |
| Form draft | React Hook Form | dirty fields, validation, submit state |
| URL state | React Router search params | shareable directory filter, sort, page, active tab |
| Stable cross-cutting context | React Context | host services, theme, locale, registry; derived session view |
| Persisted preferences | approved BFF/config/browser storage per R16 | theme mode, locale, column order |

One source of truth per value. Do not mirror query data into context/store or copy props to state; context can expose derived session/query access, not second mutable identity. Server owns authentication state and authority. Auth transaction references opaque; no JWT, password, OTP, recovery code or anonymous credentials in persistent storage. Sensitive query data not persisted. URL contains no credentials, sensitive search values or unauthorized data; use ephemeral state for sensitive filters. Form initializes from loaded baseline and keeps draft independent of refetch; explicit reset on entity/version transition, prompt before losing dirty changes, handle ETag conflict. Use RHF Controller/useController for MUI where needed; granular subscriptions; dynamic fields use stable keys. Zod for local/contract boundary constraints where valuable, not duplicate generated API schemas indiscriminately or Core JEXL/custom validators. Core validation remains final.

No global store initially. Reconsider Zustand only if shared client-only state becomes complex and context causes measurable issues; Redux if explicit requirements justify it; XState if state transitions become demonstrably too complex for reducer. Decision by evidence, not popularity.

## R09-D04 — Routing and application composition

React Router Data mode preferred (createBrowserRouter, nested layouts, lazy route modules, route error boundaries and navigation blockers) with Vite SPA, no framework-mode SSR/server runtime. Declarative mode simpler but fewer routing data/error/lazy facilities; avoid introducing Next.js. Router built from validated stable route registry, official and customer contributions. R08 runtime extension discovery may require resolving descriptor routes before router initialization or supported route patching; exact mechanism PoC. Context path supplied by trusted server bootstrap, never hardcode /. Public routes login/registration/reset, restricted MFA/password flow routes, authenticated shell routes, not-found and denied routes. BFF session snapshot is authoritative; route guards prevent mounting known-forbidden queries, not server security. Use TanStack Query as sole remote cache; loaders may use same queryClient/query options for essential route data, not separate fetch caches or await every page widget. Guards wait only for necessary session/config; no global all-data Suspense. Dashboard independent widget queries. Lazy load feature routes and heavy editors when accessed; prevent unauthorized prefetch. Direct URL, browser history and refresh preserve behavior. Unsaved navigation protection for dirty edits (including browser close when justified). Host owns security and session providers outside replaceable visual shell. Entire shell/page replacement allowed via public SDK, preserving routing/auth/accessibility/loading invariants. Responsive Enduser, desktop-first Console, common MUI identity with differing density. Theme tokens/branding file configured, mode personal preference. R11/R12 specify visual contracts.

## R09-D05 — Transport and async conventions

Generated types from BFF OpenAPI per R07; centralized openapi-fetch middleware handles base URL, CSRF, structured problem errors, credentials same-origin, AbortSignal, session events. Feature APIs express business operations, not generic proxy. Query key factory includes domain/effective identity/delegation/session generation and normalized parameters; no secret values. Prefer queryOptions reused by hooks/loaders/prefetch. Configure staleTime, gcTime, retry, refetchOnWindowFocus/reconnect per resource cost/freshness; do not accept library defaults indiscriminately. Bounded safe read retries on transient failures only; no automatic mutations, no retry 401/403/412; cancel queries on identity transitions, discard stale results. Invalidate targeted keys after mutations, not entire cache; update cached object only if returned representation authoritative. Optimistic changes limited to reversible low-risk UI preferences, not provisioning, deletes or permission changes. Stale data during refresh where safe; skeleton on initial empty load, action progress local, no global blocking HTTP interceptor. BFF request cancellation not guaranteed by AbortSignal, server bounded concurrency/timeouts R07/R19. Error boundaries at application/route/extension/widget scope for render failures, query/mutation errors explicitly handled; don't assume boundary catches event-handler async errors. Localized messages with correlation ID; user-visible fallback safe. No raw technical exception or sensitive logs.

## R09-D06 — Code quality and conventions

TypeScript strict, noImplicitAny, strictNullChecks via strict; candidate noUncheckedIndexedAccess, exactOptionalPropertyTypes subject to generated library compatibility (isolate generated code rather than disable strict globally). Use unknown and narrow at boundaries, no any or unsafe assertions except documented interop. Discriminated unions for mutually exclusive states, exhaustive switches. Types generated where contract-derived; no manual duplicate DTOs. Prefer named exports, PascalCase components/types, camelCase functions/hooks, consistent feature file naming. ESLint flat config with React hooks and TypeScript rules, import boundary restrictions, accessibility lint where applicable; Prettier handles formatting. Typecheck separate from Vite transpilation; package scripts canonical; Maven orchestration R08. No secrets in env exposed to Vite. Public APIs documented with examples and compatibility expectations; no mandatory verbose JSDoc on trivial internals. ASF headers and legal inventory R01. Storybook documents actual design-system variants and states, not substitute for automated tests. No new automated test suites during initial implementation per user direction; plan final phase Java Selenium or Java Playwright E2E and assess appropriate unit/integration approach then. Keep existing tests unchanged. Targeted technical feasibility checks require agreement; don't claim validated behavior without running. No release commitment.

## Illustrative vertical slice

Profile route -> ProfilePage -> useProfileQuery -> generated BFF API -> existing UserSelfService. ProfileForm uses RHF draft and shared field renderer; submit calls mutation, preserves omitted fields/ETag, handles structured errors and provisioning outcomes, invalidates targeted profile/session metadata as necessary. Route and actions consult existing entitlement/session requirements; self-service not forced to have administrative USER_READ/UPDATE. Extension may register additional profile section or replace profile editor through SDK while host security remains enforced. No Wicket implementation dependency. Exact form metadata and API mapping R13/R07.

## Acceptance and open items

- Enduser can build independently, shared contracts reusable by future Console, no cycles or Wicket dependencies.
- One effective identity/session source, isolated query cache, explicit async loading/error states.
- Authorized routes/queries only; independent dashboard/widget loading; deep links and context path work.
- Add or replace page/shell through documented SDK without host source edits (build-time composition sufficient initially, runtime PoC separate).
- Strict typecheck, lint, formatting and Storybook build; no test implementation now, final-phase test plan.
- Exact physical workspace placement, package split, versions/peer compatibility, OpenAPI build cycle, runtime registry integration, browser support matrix, security/performance PoCs remain pending. No code/build/test executed. R10 next; R11–R19 specify components and UX; R20 consolidates decisions and R21 agent specs.
