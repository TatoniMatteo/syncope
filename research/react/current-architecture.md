# R02 — Current architecture

Status: baseline architecture research complete; detailed feature, security, extension and packaging investigations deferred to dedicated rounds.
Baseline: apache/syncope 7748a378ef0478c81cb2007ff63e8259c1a9a7eb (5.0.0-SNAPSHOT).
Upstream strictly read-only; all writes to TatoniMatteo/syncope only.

## Scope and evidence

Static inspection of recursive Git tree, module POMs, application entry points, Enduser context, security configuration, sessions, selected REST adapters, client library APIs, preferences, configuration, form/discovery classes. No build, execution, profiling or exhaustive class-by-class inventory. Source links are pinned to the baseline.

## Module topology

- client/pom.xml aggregates idrepo, idm, am.
- client/idrepo contains lib, common-ui, enduser, console.
- client/idm contains lib and console; client/am contains lib, console and enduser.
- IdRepo Enduser and Console modules are JARs. Their POMs use Wicket Spring Boot starter, Spring Security, Actuator and common-ui. Console also uses Spring cache/Caffeine. Existing WebJars include Font Awesome, Ionicons, jsPlumb, jQuery utilities and Bootbox; Console additionally includes CodeMirror, diff-match-patch, Chart.js and Bootstrap toggle.
- Optional AM, IdM and extension dependencies appear in application POMs and reference/custom deployments. Flowable, SAML2SP4UI and OIDCC4UI are present for Enduser; Console additionally includes SCIMv2.
- Archetype Enduser POM includes WAR and Spring Boot packaging; fit/enduser-reference uses Cargo and depends on Core and Console reference artifacts. R08 must preserve supported deployment modes, module selection and archetype customization. Do not equate the IdRepo JAR with the complete deployable application.

Evidence: [client POM](https://github.com/apache/syncope/blob/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/client/pom.xml), [Enduser POM](https://github.com/apache/syncope/blob/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/client/idrepo/enduser/pom.xml), [Console POM](https://github.com/apache/syncope/blob/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/client/idrepo/console/pom.xml), [archetype Enduser POM](https://github.com/apache/syncope/blob/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/archetype/src/main/resources/archetype-resources/enduser/pom.xml), [FIT Enduser](https://github.com/apache/syncope/blob/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/fit/enduser-reference/pom.xml).

## Application lifecycle

SyncopeEnduserApplication is already a SpringBootApplication and SpringBootServletInitializer; main sets spring.config.name=enduser, servlet configuration disables Wicket websocket endpoint registration. It creates the Wicket application, health indicator with technical credentials and Keymaster registration/unregistration beans. SyncopeConsoleApplication has analogous entry point, health and Keymaster beans. Preserve service discovery, health, configuration profile semantics and deployment lifecycle.

IdRepoEnduserContext declares conditional beans for classpath scanning, MIME types, preview utilities, REST adapters and dynamic menu resource loader. SyncopeWebApplication initializes AdminLTE/Bootstrap, authorization strategy, Wicket request listeners, forwarded headers, resource isolation, CSP, routes/resources, dynamic menu translations and custom form layout. Home page selection handles password change, authenticated dashboard/profile and login. New sessions are Wicket sessions. Client factory resolves Core via ServiceOps/Keymaster, with compression settings.

Evidence: [application](https://github.com/apache/syncope/blob/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/client/idrepo/enduser/src/main/java/org/apache/syncope/client/enduser/SyncopeEnduserApplication.java), [context](https://github.com/apache/syncope/blob/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/client/idrepo/enduser/src/main/java/org/apache/syncope/client/enduser/IdRepoEnduserContext.java), [web application](https://github.com/apache/syncope/blob/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/client/idrepo/enduser/src/main/java/org/apache/syncope/client/enduser/SyncopeWebApplication.java).

## Confirmed decision R02-D01 — Optional frontend coexistence

User explicitly requires Wicket to remain the existing frontend and React to be an optional alternative; properties, Maven dependencies or other simple ready-to-use selection mechanisms are acceptable. Wicket remains default; no forced migration or removal. Selection is proposed at application startup, independently for Enduser and later Console. Candidate property names enduser.frontend and console.frontend with values wicket/react are NOT final. Unknown values or a selected implementation missing from deployment should fail clearly at startup. No simultaneous exposure of both implementations in a single application instance is required.

Candidate design: common Spring Boot lifecycle plus two isolated frontend configurations, retaining existing Wicket behavior and introducing React static assets and BFF controllers only in React mode. Prefer native conditional configuration over custom switching infrastructure. ConditionalOnProperty alone is not sufficient until Wicket starter auto-configuration, component scanning, resource mappings, filters, servlet listeners, security chains and optional extension beans have been analyzed. Do not introduce React-mode dependencies on Wicket Session.get() or Wicket page classes. Consider separate optional artifacts vs both bundled in one deployable application during R08; property-based selection requires the chosen implementation to be available. Preserve existing context paths and profile override conventions. Do not modify default properties in customer deployments; document overrides. No hot switching; no shared authenticated session between implementations assumed.

Acceptance criteria: default/missing selector behaves like current Wicket, existing customizations still work; explicit React mode exposes only intended React routes and BFF security; Wicket-only auto-config is inactive in React mode; React-only endpoints and beans inactive in Wicket mode; Actuator/Keymaster continue working in both; invalid selection fails closed; WAR and supported executable deployment validated. No production changes during research.

## Java client and session boundary

client/idrepo/lib POM uses CXF, Jackson, SLF4J and common REST API; no direct Wicket dependency observed. SyncopeClientFactoryBean configures address/domain/compression/HTTP/TLS, supports credential and JWT authentication and createAnonymous. SyncopeClient exposes Self(user, entitlements, delegations), JWT metadata, refresh/logout, delegation, service proxies, FIQL/order builders and batch operations. Prefer reuse, not a second Java transport implementation. Validate mutable factory/client/header state and concurrency under parallel BFF requests before deciding lifetime/scoping.

SyncopeEnduserSession and SyncopeConsoleSession extend Wicket session infrastructure. They combine client identity, domain, token expiration, MFA, password-change and logout behavior with Wicket session binding/error feedback. Extract or adapt behavior for the React BFF, while leaving Wicket path intact. Enduser session getService falls back to anonymous if authenticated client is absent; React BFF should have explicit public and authenticated service paths instead of implicit fallback. Existing Enduser UserSelfRestClient implements create, update with ETag, mandatory password change and reset request; BaseRestClient uses Wicket static session and SortParam. Reuse REST contracts and operation semantics, not static session access. Verify ETag, header reset and shared mutable proxies in concurrent execution.

Enduser SecurityConfig protects Actuator using HTTP Basic, permits non-Actuator requests in that chain and disables Spring CSRF. Wicket adds its own request isolation/security behavior. Do NOT expose new BFF controllers under unchanged permissive configuration. Separate chains or mode-specific configuration with explicit authenticated endpoints, CSRF, secure cookies, session rotation, MFA and password change states. R04 must inspect SSO and reauthentication, credential handling, token refresh/logout and session expiry. Existing public technical credentials remain server side.

Evidence: [client factory](https://github.com/apache/syncope/blob/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/client/idrepo/lib/src/main/java/org/apache/syncope/client/lib/SyncopeClientFactoryBean.java), [client](https://github.com/apache/syncope/blob/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/client/idrepo/lib/src/main/java/org/apache/syncope/client/lib/SyncopeClient.java), [Enduser session](https://github.com/apache/syncope/blob/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/client/idrepo/enduser/src/main/java/org/apache/syncope/client/enduser/SyncopeEnduserSession.java), [security](https://github.com/apache/syncope/blob/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/client/idrepo/enduser/src/main/java/org/apache/syncope/client/enduser/SecurityConfig.java).

## Console findings for R05 and R19

SyncopeConsoleSession.reloadSettings (lines 454–461) synchronously retrieves git/build info, platform info and system info via anonymous client and then self. It is called during authentication and refresh. Evaluate which fields are actually login-critical and defer others; this is source evidence of synchronous work, not a measured bottleneck or proof of widget timing. Login must not depend on widget queries.

owns (lines 393–429) evaluates existing entitlement map. Static realm matching uses startsWith, which also matches /employees-external for /employees. The comma-separated entitlement loop returns on the first entitlement present in the map, even if its realm test fails and a later entitlement would pass. Investigate actual semantics, call sites and Core authorization before proposing changes. These are potential UI correctness defects, not established Core vulnerabilities. getRoles flattens entitlement keys, so scope-aware checks must not rely on that alone. Preserve existing entitlement model, document AND/OR and realm semantics, no new role model.

PreferenceManager uses Wicket CookieUtils for preference persistence. R16 to study scope, migration and server-side/global defaults; do not assume all preferences should be cookies.

Evidence: [Console session](https://github.com/apache/syncope/blob/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/client/idrepo/console/src/main/java/org/apache/syncope/client/console/SyncopeConsoleSession.java), [PreferenceManager](https://github.com/apache/syncope/blob/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/client/idrepo/console/src/main/java/org/apache/syncope/client/console/PreferenceManager.java).

## Existing extension and configuration mechanisms

ClasspathScanImplementationLookup scans candidate subclasses of BasePage, BaseSSOLoginFormPanel and BinaryPreviewer; classifies pages using ExtPage, IdMPage and AMPage; registers menu translations through the application. Resource beans mounted using @Resource. EnduserProperties allows Java-class overrides of page and sidebar, custom form layout, captcha, reauth expiration and propagation feedback flags. ConditionalOnMissingBean allows Spring bean customization. CommonUIProperties extends SyncopeProperties with reverse proxy, CSRF, upload limits, max apply wait and security headers. Existing enduser.properties includes context path /syncope-enduser, static resource locations, Wicket and Enduser settings. Never expose raw properties to browser; use explicit public config DTO.

UserFormLayouts resolves closest configured ancestor realm and falls back to root. UserFormLayoutInfo extends Wicket-linked AbstractAnyFormBaseLayout and includes attribute customization, password/details management and sidebar layout. Preserve declarative behavior; separate class-valued configuration from UI-neutral metadata. Existing Wicket extensions remain operational in Wicket mode; React equivalents require dedicated compatibility study, no automatic ability to render Java page classes in React.

Evidence: [scanner](https://github.com/apache/syncope/blob/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/client/idrepo/enduser/src/main/java/org/apache/syncope/client/enduser/init/ClassPathScanImplementationLookup.java), [properties](https://github.com/apache/syncope/blob/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/client/idrepo/enduser/src/main/java/org/apache/syncope/client/enduser/EnduserProperties.java), [layouts](https://github.com/apache/syncope/blob/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/client/idrepo/enduser/src/main/java/org/apache/syncope/client/enduser/layout/UserFormLayouts.java), [defaults](https://github.com/apache/syncope/blob/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/client/idrepo/enduser/src/main/resources/enduser.properties).

## Preliminary reuse classification (React path only)

| Area | Classification | Notes |
|---|---|---|
| Core, common REST contracts, client/idrepo/lib | KEEP | Preserve identity and business logic; verify client concurrency |
| Keymaster lifecycle, Actuator | KEEP / ADAPT | Shared startup, mode-independent |
| Spring application entry points | REFACTOR | Conditional frontend bootstrap |
| CommonUIProperties | REFACTOR | Separate neutral settings from UI-specific ones |
| common-ui artifact | REFACTOR | POM has extensive Wicket dependencies; extract neutral subset only if useful |
| Wicket sessions, BaseSession, REST wrappers | REFACTOR / ADAPT | Separate behavior from Wicket-specific state |
| SecurityConfig | REFACTOR | Isolated mode-aware security |
| Classpath discovery, extension annotations | ADAPT | Preserve Wicket; design React registry |
| Form layouts | ADAPT | Preserve realm resolution and configuration semantics |
| Preferences, errors, translations | ADAPT | Neutral contracts; scope review |
| Pages, panels, widgets, markup, Wicket Ajax | ALTERNATIVE | Implement React equivalents; no deletion |
| AdminLTE and legacy WebJars | NOT USED in React mode | Retain Wicket dependencies as needed |

## Open questions and downstream handoff

R03: complete functional inventory including extensions, routes and migration parity.
R04: full authentication/SSO/MFA/reauth/security and concurrent REST client lifecycle.
R05: entitlement matrix and Core-vs-UI scope semantics.
R06: Spring and JS extension contracts, compatibility and discovery.
R07/R13: BFF contracts, schema metadata, layouts and ETags.
R08: compare dependency/profile selection and startup properties, conditional auto-configuration, resource isolation, optional modules, Maven/archetypes/FIT, release compliance.
R10/R11/R12: component inventory, MUI theme and shared shell.
R16/R18/R19: preferences, dashboard query costs and performance measurement.
R20: consolidate approved decisions and unresolved assumptions. No production code or tests changed in this round.

## R02-D01 refinement — Selection mechanism open

The user clarified that properties are not mandatory. Prefer evaluating isolated Maven frontend artifacts and an archetype profile/parameter, with prebuilt React resources, against a dual-bundled startup property selector. Existing Maven coordinates and default Wicket behavior should remain compatible. Dependency-only selection is not yet a drop-in solution: the generated Enduser archetype depends on syncope-client-am-enduser, whose POM depends transitively on syncope-client-idrepo-enduser (Wicket). AM Console has an analogous dependency. The standalone archetype explicitly references SyncopeEnduserApplication. R08 must map all AM/IdM/extension transitive dependencies, entry points, WAR/JAR/Docker packaging and Spring auto-configuration before choosing a mechanism. Do not instruct users to simply replace one dependency or exclude Wicket before these dependencies are resolved. Consider prebuilt React distributions for operators without Maven/Node. A dual-bundled property selector offers switching without rebuild but increases isolation complexity; a Maven profile offers build-time selection with lower runtime coupling if the module graph permits it. Exact artifact names are illustrative. No implementation authorized by this decision.
