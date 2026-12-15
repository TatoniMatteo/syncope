# R06 — Extensibility and customization

Status: source-backed design proposal; packaging and runtime extension PoC pending. Baseline apache/syncope 7748a378ef0478c81cb2007ff63e8259c1a9a7eb. Upstream strictly read-only; Wicket remains supported/default and React optional.

## Design boundary (confirmed)

Functional parity is not visual or structural parity. React is a redesigned product experience, not a port of Wicket pages, panels, wizards, navigation or inheritance patterns. Existing extension points inform required capabilities but do not dictate new APIs or UX. Preserve business behavior and customization outcomes; document deliberate functional differences and migration paths. Use native React composition, hooks and declarative rendering. R11/R12/R14 define new visual and interaction patterns.

## Existing extension points

Console ClassPathScanImplementationLookup scans BasePage, BaseExtPage, BaseExtWidget, ExtAlertWidget, BaseSSOLoginFormPanel, BinaryPreviewer, ReportConf, AccountRuleConf and PasswordRuleConf. Contributors add filters and labels (IdM adds inbound/push correlation rule configurations). Annotated pages/widgets are sorted by priority; binary previewers selected by MIME type. PolicyTabProvider returns Wicket ITab; AnyDirectoryPanelAdditionalActionsProvider exposes panel, modal, page reference, FIQL, realm, schemas and rows, coupling extensions to presentation internals. Enduser discovery, @Resource and conditional Spring beans described in R02. FlowableEnduserContext declares conditional REST adapter beans; its artifact depends on Wicket Enduser. Optional UI artifacts therefore cannot simply be reused unchanged in React mode.

EnduserProperties supports page/sidebar class overrides, customFormLayout location, CAPTCHA, reauth and propagation feedback. SidebarLayout toggles edit profile, password, question, MFA dismissal and named extensions. UserFormLayoutInfo provides attribute customization and sections; AbstractAnyFormBaseLayout contains Java formClass and flags for auxiliary classes, groups, plain/derived attrs and resources. ConsoleProperties supports page overrides, defaultAnyPanelClass and default columns map. AnyLayoutUtils.fetch reads layouts using owned roles; exact precedence and merge behavior to verify before migration. Archetype metadata includes separate console/enduser modules and resources. Existing extension contexts use AutoConfiguration.imports; reuse Spring conventions for Java contributions.

Pinned evidence:
- https://github.com/apache/syncope/blob/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/client/idrepo/console/src/main/java/org/apache/syncope/client/console/init/ClassPathScanImplementationLookup.java
- https://github.com/apache/syncope/blob/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/client/idrepo/console/src/main/java/org/apache/syncope/client/console/commons/AnyDirectoryPanelAdditionalActionsProvider.java
- https://github.com/apache/syncope/blob/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/client/idrepo/console/src/main/java/org/apache/syncope/client/console/layout/AnyLayoutUtils.java
- https://github.com/apache/syncope/blob/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/client/idrepo/enduser/src/main/java/org/apache/syncope/client/enduser/layout/SidebarLayout.java
- https://github.com/apache/syncope/blob/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/ext/flowable/client-enduser/pom.xml
- https://github.com/apache/syncope/tree/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/archetype

## R06-D01 — Three customization tiers

1. Branding: application name, logos, favicon, supported colors, typography, radius, default theme. External configuration/assets resolved server-side, no frontend build. Stable Syncope design tokens adapted to MUI, not raw ThemeOptions or arbitrary CSS/JS injection. Validate contrast, asset type/size, paths, no remote URL by default; sanitize or restrict SVG.
2. Declarative: navigation visibility/order, field layout/order/read-only/visibility, columns/default views, translations, widgets/default dashboard, enabled features. Reuse existing neutral layout semantics where possible. Versioned JSON schema and server-side validation; no executable expressions. Config may narrow availability but cannot grant entitlement or override Core validation. Keep server secrets separate from public DTO. Startup/redeploy configuration acceptable initially, no mandatory live reload. Explicit distinction between deployment defaults, realm/role layout, user preferences and enforced restrictions; exact existing role layout resolution in R13 and preference precedence R16. Existing Wicket class references require explicit migration, never silently resolve to arbitrary React components.
3. Programmatic: versioned SDK with declarative registrations and typed component/operation contexts. No fork of host. Customer developer builds own extension; operator uses prebuilt artifact. Trusted installed code only.

## R06-D02 — Extension delivery alternatives

A. Build-time composition: npm/workspace packages imported into generated registry, lazy import per route. Single host dependency graph and straightforward type checking, tree shaking, licensing and CSP. Requires host build for new code; no source fork needed. Recommended first implementation and fallback.
B. Deployment-time discovery of prebuilt JS modules packaged in Maven JARs: closest to existing Syncope model. Spring Boot auto-config registers Java descriptor beans, static immutable resources namespaced by extension ID/version/content hash, validated manifest lists installed modules. Host loads module only when required. Requires robust shared dependency identity (React, ReactDOM, MUI, Emotion, router, query and SDK contexts), asset URL handling, SDK compatibility, CSP and legal inventory. Candidate for ready-to-use distribution, not proven yet. No arbitrary remote URLs or installation from browser.
C. Module Federation or microfrontend framework: runtime shared dependencies and independently deployed modules; more complex version negotiation, tooling and failure/security handling. Not baseline; only revisit if B needs it and simpler approaches fail. Iframes not appropriate for ordinary shared UI, consider only separately isolated untrusted applications, not a way to trust arbitrary same-origin code.

Prefer modular monolith with native registry. R08 must decide whether Maven-packaged prebuilt modules can be supported at launch; implement bounded PoC before committing. Native ESM/import maps or host-owned SDK facade are candidate B mechanisms, not interchangeable with build-time Vite imports. Vite library mode externalizes dependencies but browser bare imports need resolution; React.lazy handles lazy component loading, not plugin discovery. No additional framework mandatory.

Documentation references for follow-up: https://docs.spring.io/spring-boot/reference/features/developing-auto-configuration.html ; https://vite.dev/guide/build.html ; https://react.dev/reference/react/lazy .

## R06-D03 — Registries and stable contracts

Illustrative extension descriptor: id (namespaced stable ID), version, supported SDK range, target applications, dependencies, contributions. Contributions use stable IDs, ordering and explicit requirements from R05. Built-ins and official optional modules use same SDK as third parties.

| Registry | Contract |
|---|---|
| Routes/navigation | route ID/path, lazy component, title key, parent, authorization and availability |
| Widgets/alerts | widget ID, settings schema, component, size constraints, queries and requirements |
| Actions | target entity/list/row/bulk, label/icon, authorization, typed input and result, host dialogs/notifications |
| Slots | named documented placements with typed minimal context, additive contributions |
| Replacement | explicit named replaceable component contract; operator selects one registered implementation |
| Fields/forms | renderer by schema/type or explicit ID, form section contributions, validators; Core validation authoritative |
| Binary preview | supported MIME types, priority, safe download/preview interface |
| Policies/reports/implementation configuration | type-specific metadata/renderers and tab contributions |
| SSO | provider descriptor and server adapter; host controls auth state and callbacks |
| Translations | namespaced keys and locale bundles; deployment overrides explicit |
| Theme | approved token overrides; host MUI theme remains authoritative |

Do not expose global mutable store, internal router implementation, page references, arbitrary DOM selectors or private component internals. Prefer typed contexts and stable host services. Extension imports public SDK only. Support both additive slots and explicitly replaceable components; no unrestricted replacement of authentication, authorization, session or security-critical shell. Replacement selected by configuration, not incidental registration order. Preserve base authorization and validation invariants for replacement components. Deterministic ordering (priority then ID); duplicate IDs/routes, missing dependencies and incompatible versions produce clear startup diagnostics. Required modules fail startup if invalid; optional failures isolated and reported, never bypass security. No automatic arbitrary override.

## R06-D04 — Java and frontend integration

Use Spring auto-configuration for trusted Java extension contributions; candidate bean interface declares descriptor and backend operation registrations. No Wicket types in React SPI. Separate shared Java business/REST logic from Wicket-specific adapters only where justified; keep existing Wicket artifact coordinates. Same-origin BFF endpoints under explicit extension namespace, with R04/R05 security, CSRF, entitlement and context checks. Backend manifest only reports installed, compatible and available contributions; no raw secrets. Do not equate client manifest visibility with server authorization. Host uses one React/MUI context and passes SDK services; lazy load authorized components, error boundary at extension contribution, local loading/error handling. No arbitrary plugin marketplace, remote script injection or sandbox claim: installed JS runs with host origin privileges and must be trusted like installed Java code.

## R06-D05 — Compatibility and versioning

SDK separate public surface from implementation packages. Semantic compatibility range and explicit breaking-change policy; host validates manifest before loading. Test extension against supported SDK versions. Build/deploy inventory includes extension bundles and transitive dependencies under R01. Preserve existing Wicket extensions in Wicket mode; no automatic conversion of Java UI classes. Map existing declarative configuration fields to new neutral schema, emit diagnostics for unsupported class-based overrides. Provide example extension with page, widget, entity action, translation and optional backend endpoint. Official AM/IdM/Flowable/SSO modules should exercise the same SDK rather than private integration shortcuts; R08 resolves dependency graph.

## Validation and open issues

- Branding and declarative layout change without rebuilding host; invalid config diagnosed; no ability to grant permissions.
- Add page/widget/action through supported extension artifact without modifying host sources; validate installation complexity and whether host rebuild is required.
- Shared React/MUI/SDK context, no duplicate singleton libraries, correct lazy imports and context-path assets; test both packaged WAR and executable deployment.
- Duplicate routes, missing module, incompatible SDK, invalid descriptor, extension rendering failure handled deterministically.
- Authorization applies to navigation, query, action, direct API and replacement; no anonymous fallback.
- Wicket defaults and customizations unaffected; React extension cannot accidentally activate Wicket auto-config.
- Exact packaging mechanism, role layout precedence, extension API signatures, dependency license audit and CSP/import-map feasibility remain open. No build or runtime PoC performed. R07 next; R08 and R09 resolve composition/build contracts; R11–R16 define UX and extension surfaces. No application changes.
