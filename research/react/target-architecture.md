# R20 — Consolidated target architecture

Status: design baseline for review, not implemented or validated. Upstream baseline apache/syncope 7748a378ef0478c81cb2007ff63e8259c1a9a7eb. PROJECT.md confirmed requirements override provisional proposals. R00–R19 research evidence and limitations remain authoritative; this document resolves their composition, not every implementation detail.

## System boundary

Browser: optional independently built Enduser or Console React SPA, TypeScript strict, MUI, same origin and deployment context path. Spring BFF: static delivery, explicit session/security boundary, operation-specific APIs, authorization, configuration/extension discovery and orchestration. Existing Wicket-independent Java client lib and REST contracts communicate with unchanged Core. Existing Wicket application remains supported/default with no code or dependency regression. React is not an SSR/Node production service.

    Browser (React + MUI)
       | same-origin HTTPS, opaque session cookie, CSRF
    Spring Boot React BFF / explicit API
       | existing Java client, authenticated Core identity
    Existing Core REST / existing extensions / Keymaster

Public technical calls are separately allowlisted and projected; no arbitrary proxy or browser-visible Core JWT. Security invariant applies even to fully replaced visual shells. Existing business logic, persistence, entitlement model and REST contracts immutable. No parallel RBAC, direct database access or generic privileged bypass.

## Layers and dependency rules
- Maven: additive Wicket-free react-common candidate, Enduser React artifact first, Console React later, optional IdM/AM/extension adapters only as needed. Separate artifacts and build-time opt-in preferred; existing archetype defaults unchanged. Verify exact reactor, dependency isolation, WAR/Boot/Docker/FIT/standalone packaging before claiming supported deployment.
- Frontend: single npm workspace candidate; apps/enduser and console independent composition roots. api-client generated from reviewed BFF OpenAPI, platform host/session/query/i18n/config/router/preferences, design-system theme/semantic components/Storybook, extension-sdk public contract, feature-local adapters/hooks and optional extensions. No app-to-app imports or circular dependencies. Do not generate empty packages just to match diagram.
- BFF: mode-specific security chains, typed session state and immutable authentication snapshot candidate, request-local Core proxy, bounded concurrency and coordinated refresh/logout. Explicit public/restricted/normal operations and DTO allowlists. No fall-through to anonymous. Existing client transport reuse subject to concurrency proof.
- Host: session authority and query generation isolation, entitlement expressions and route guards, registry, router, theme/locale, error and notification boundaries. Visual shell and pages replaceable; security stays outside extension-controlled visual subtree.
- Features: React Router Data mode lazy routes, TanStack Query sole remote state, RHF forms and local drafts, Zod where useful, no duplicated state or custom framework. Generated API client plus typed domain operations; BFF handles exact Core ETag/diff, binary, provisioning and batch semantics.
- Design system: MUI Material/System/icons plus community X pickers/tree/charts where needed; TanStack Table for shared directories; no competing CSS toolkit or mandatory commercial library. R11 seed generation one/two seeds, Console #28A745, Enduser #DC3545, full custom light/dark file option, light/dark/system personal mode. Responsive Enduser, desktop-first Console. WCAG 2.2 AA target, local loading and reduced motion.
- Extensibility: versioned declarative config and public typed contributions, build-time composition first; runtime classpath discovery/bundle composition remains proof gate. Stable IDs, explicit replacement selection, deterministic priority, diagnostics, no arbitrary code through configuration, shared host contexts.
- Data: server-side list processing, FIQL visual and expert modes, column registry, explicit selection and per-item outcomes. Preferences split by deployment/admin/personal/ephemeral; no sensitive persistent cache. Dashboard authorized widget registry, no login-path queries, correct metric definitions and bounded source sharing.

## Architecture alternatives
Direct browser-to-Core rejected (technical credentials/session/security boundary and explicit orchestration). Reimplementing Core or modifying REST rejected by confirmed scope. Wicket-in-React and class-by-class conversion rejected (independent UX, dependency coupling). SSR/Next.js not needed for authenticated same-origin SPA. Microfrontends/module federation not foundational; build-time composition is simpler and runtime extension mechanism must be proven. Generic global state store and dependency injection framework unnecessary until concrete need. Separate optional artifacts preferred over co-bundling competing security chains. All alternatives remain constrained by feature parity and ASF distribution audit.

## Decision register
See ADRs.md for status, rationale, consequences and remaining gates. Confirmed user decisions are distinguished from recommended technical choices and unresolved issues. Do not treat this architecture as permission to remove a feature or start production implementation.

## Critical review/validation gates
1. Exact dependency license and artifact/NOTICE audit; pinned stack and reproducible Maven/npm build.
2. Spring session/CSRF/restricted authentication proof, Core proxy concurrency and token ownership/refresh behavior, SSO callback correlation/MFA proof; no security compromise to pass a slice.
3. Opt-in artifacts, unchanged Wicket default, extension composition and custom deployment proof; physical paths and selectors not final.
4. Exact OpenAPI/DTO codec and Core operation/entitlement matrix per feature, including role/realm form resolution and ETag/partial outcomes.
5. Preference policy and administrative defaults via supported APIs, no new durable store without approval; dashboard aggregate visibility and placement review.
6. Visual review, accessibility and performance verification, no new automated tests until final phase per PROJECT.md; targeted feasibility checks require agreement. No unsupported parity/compliance claims.

Acceptance: R01–R19 constraints traceable, security/dependency boundaries explicit, R21 implementation specs ordered and bounded. No production code, build or tests in research. No upstream writes.
