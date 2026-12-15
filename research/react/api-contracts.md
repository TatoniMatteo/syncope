# R07 — API contracts and data access

Status: source-backed design baseline; exact endpoint inventory and code-generation proof pending.
Baseline: apache/syncope 7748a378ef0478c81cb2007ff63e8259c1a9a7eb.
Mandatory: upstream strictly read-only; all writes to TatoniMatteo/syncope. Core must remain unchanged, including existing Core REST contracts and business behavior. No Wicket implementation port. Recover functional capabilities, redesign UX and improve efficiency within existing APIs. Document limitations rather than require Core changes.

## Source evidence

Inspected AnyService, UserSelfService, SchemaService, AbstractQuery, AnyQuery, PagedResult, RESTHeaders, SyncopeOpenApiCustomizer, OpenAPIITCase, RestClientExceptionMapper, BatchResponse, PlainSchemaTO, SyncopeForm, ProvisioningResult, UserUR and root POM. R02–R06 provide authentication, authorization, extensibility and form evidence. No live OpenAPI document fetched or build executed.

- https://github.com/apache/syncope/tree/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/common/idrepo/rest-api/src/main/java/org/apache/syncope/common/rest/api
- https://github.com/apache/syncope/tree/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/common/idrepo/lib/src/main/java/org/apache/syncope/common/lib
- https://github.com/apache/syncope/blob/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/core/idrepo/rest-cxf/src/main/java/org/apache/syncope/core/rest/cxf/SyncopeOpenApiCustomizer.java
- https://github.com/apache/syncope/blob/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/fit/core-reference/src/test/java/org/apache/syncope/fit/core/OpenAPIITCase.java
- https://github.com/apache/syncope/blob/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/client/idrepo/lib/src/main/java/org/apache/syncope/client/lib/RestClientExceptionMapper.java

Core already publishes openapi.json, verified in OpenAPIITCase; its customizer adds domain/delegation headers and error definitions. Core specification is reference evidence, not the browser-facing API. Some responses are generic JAX-RS Response, polymorphic schemas or multipart; generated types alone cannot verify wire semantics.

## R07-D01 — Thin BFF, no Core changes

Use existing Wicket-independent Java REST interfaces, DTOs and client library. New Spring MVC controllers/adapters are React-specific, not copied Wicket RestClient classes. Keep business logic, persistence, authorization and provisioning in Core. BFF owns browser session, explicit operation allowlist, input boundary validation, response projection, error mapping and bounded orchestration. Do not duplicate every Core DTO or blindly expose entire Core services. Reuse safe DTOs directly when wire contract and fields are appropriate; otherwise explicit projections/commands. Never forward arbitrary URLs, service names, identity headers or raw technical credentials. Public API is explicit R04 allowlist. No elevated technical identity for protected features. No Core changes for missing APIs, metrics, permission checks or metadata: document limits, use existing supported operations or defer feature differences for approval.

## R07-D02 — Contract generation

Candidate code-first BFF OpenAPI from Spring MVC and Java DTOs, deterministic local specification artifact, generated TypeScript paths/components, typed fetch client. Prefer openapi-typescript + openapi-fetch over large generated SDKs; compare OpenAPI Generator typescript-fetch if Maven-only generation or schema support better fits. springdoc-openapi 3.x advertises Spring Boot 4 compatibility, Apache-2.0; root POM pins Boot 4.2.0 and CXF 4.2.5. Exact compatibility/version/license audit pending R08/R09/R01 gates. Do not assume compatibility from major version. Official sources consulted: https://springdoc.org/ ; https://openapi-ts.dev/introduction ; https://openapi-ts.dev/openapi-fetch/ ; https://openapi-generator.tech/docs/generators/typescript-fetch/ .
Generate without requiring a running external Core or network at generation time after dependencies provisioned. Decide local build fixture vs checked-in reviewed spec in R08; no circular Maven/frontend lifecycle. Validate reproducibility, operation IDs, generics, nullability/optional distinction, discriminator, enums, dates, binary and error responses; TypeScript types do not provide runtime validation. Contract diff and compile checks detect drift. No generated files manually edited; generated source/header/legal treatment R01. API versioning and extension schema composition R06/R08; avoid exposing development OpenAPI endpoint publicly by default.

## R07-D03 — Data access

Central typed HTTP client uses same-origin deployment context path, CSRF, AbortSignal, structured errors and session transition handling. Feature modules define query keys/options and mutation invalidation. TanStack Query candidate for server state; local form/UI state separate. Query keys include app, effective identity/domain/delegation/session generation and canonical request parameters. No secrets in keys. Clear sensitive cache on logout/identity changes; prevent stale response adoption. No persistent sensitive cache. Authorization/availability gates before fetching or prefetching. Bounded retry only safe transient reads, no automatic mutations or blanket retry on 401/403/412. Cancellation propagates to browser request; server cancellation is not guaranteed. Bound BFF concurrency and timeouts, avoid N+1, never use aggregation that blocks login or unrelated widgets. Exact cache/staleness policies per feature R19.

## R07-D04 — Search and pagination

AbstractQuery uses one-based page, size default 25, orderBy string; AnyQuery adds realm, FIQL, details. PagedResult contains result, page, size, totalCount, prev/next URI. Candidate normalized Page<T> contains items/page/pageSize/totalCount; no Core internal URL leakage. Preserve server-side count, sorting and filtering; no full-list fetch solely for local sorting. Validate bounds and permitted sort fields, canonical query params; map UI zero-based indexes once. Use details=false only when supported and compatible with requested columns/actions; avoid follow-up N+1. Java long totalCount needs safe integer handling, document limits. No invented pagination for APIs that return full list; adapt with explicit cost limits where needed. FIQL structured AST and existing Java builders candidate; preserve special operators, grouping, escaping, raw expert mode with safe validation and existing Core parser as authority. R15 to inspect full FIQL features and saved-query semantics.

## R07-D05 — Mutations, ETag and batch

AnyService advertises If-Match and 412 for supported operations; UserSelfService uses PATCH UserUR and PUT full update. Preserve exact opaque ETag where supported; no silent unconditional retry. On conflict keep dirty form, reload or compare explicitly; distinguish 409/412. Use create/update request types or narrow BFF commands, not uncontrolled full UserTO replacement. AnyOperations.diff candidate server-side when complete original and edited data are available; omitted/hidden fields must not become deletion. Explicit field removal vs absence, membership-scoped attributes and password updates. Validate exact ETag behavior per endpoint (not universal). ProvisioningResult contains entity and propagationStatuses; HTTP success does not imply all external resources succeeded. Preserve async null-priority semantics and Prefer/Preference-Applied where useful, expose normalized result and partial outcomes. BatchRequest/BatchResponse already support multipart parsing and polling; BFF adapts per-item outcomes and monitor state rather than exposing raw multipart or Core JWT/monitor URI. Bounded batch size, authorized operations only, no assumption of atomicity or automatic retry; polling cancellable and session-bound, no arbitrary monitor URL. Use existing async Core mechanisms where available; no new Core job system.

## R07-D06 — Dynamic metadata and sensitive projection

PlainSchemaTO includes type, mandatoryCondition, multivalue, uniqueConstraint, readonly, conversionPattern, validator, enumValues, dropdownValueProvider, secretKey, cipherAlgorithm, mimeType and _class discriminator. Raw schema DTO is NOT safe as public/self-service form metadata (secretKey and internal configuration). Define purpose-specific field descriptor: key, label/help, renderer kind, multiplicity, read-only/required hint, allowed options, format, safe constraints and contextual dropdown capability. Administrative schema editing has separate authorized contract, write-only secrets where feasible; verify whether existing Core round-trip requires secret values and handle server-side. Do not leak encryption keys, passwords, security answers, tokens or raw internal expressions. Core mandatoryCondition/validator remains authoritative; never execute arbitrary JEXL in browser or reimplement Core semantics. SchemaService dropdownValues uses POST with attributable context; send only authorized context, validate and bound input; debounce/cancel and avoid per-keystroke calls. SyncopeForm contains FormProperty list for workflow/macro task; R13 maps it and schema/layout metadata into shared renderer with explicit differences. Preserve realm and role layout semantics as feasible without Wicket, not class-valued form overrides.

## R07-D07 — Error contract

RestClientExceptionMapper parses ErrorTO or list, falls back to X-Application-Error-Code/Info, creates SyncopeClientException/composite or JAX-RS exceptions. Preserve meaningful Core error types and composite errors but never forward raw messages/headers/stack traces. Map to Spring ProblemDetail (RFC 9457 candidate) with stable application code, HTTP status, safe localized parameters, optional field issues and correlation ID. RFC: https://www.rfc-editor.org/rfc/rfc9457.html . Verify status preservation where mapper discards original status, map unknown codes safely. Separate 401 expiry, 403 entitlement/CSRF, 400 validation, 404, 409, 412, 429, 503; no logout on generic 403. Only provide field errors where reliable mapping exists. Public auth/reset errors generic to prevent enumeration. Inspect existing client logging (mapper logs exceptions) for sensitive data before use. Binary/CSV/report download streams, correct MIME/content disposition, bounded upload size, no public caching or arbitrary URLs; R10/R15 detail. Preserve Core error confidentiality policies.

## Preliminary endpoint map (illustrative, not final)

| React BFF operation | Existing Core contract | Notes |
|---|---|---|
| public registration | UserSelfService.create | config/CAPTCHA, explicit anonymous |
| reset request/confirm | UserSelfService reset methods | R04 restricted exposure |
| self profile read/update | UserSelfService.read/update | self identity, patch, ETag where supported |
| form metadata | SchemaService, existing type/config/layout services | safe projection, no raw secretKey |
| dropdown options | SchemaService.getDropdownValues | contextual POST |
| user/group/any directory | AnyService.search | one-based pagination, FIQL |
| entity details | AnyService.read | actual entitlement/scope |
| resource association | AnyService.associate/deassociate | multipart outcome adaptation |
| workflow/macro form | installed Flowable/Task services | SyncopeForm, exact operation mapping pending |
| authentication/session | existing client and Core auth services | R04 design gates |
| extension endpoint | existing extension service interfaces | namespaced SDK, R06/R05 |

R05 operation registry documents mandatory/optional calls and authorization; each feature spec must expand endpoint map with input/output, config, scope, errors, concurrency and source evidence. No blanket forwarding of Core headers or API paths.

## Validation gates and handoff

Contract generation reproducible with pinned versions; schema fixtures cover polymorphism, optional/null, error, pagination, upload/download. Core unchanged; no Wicket class dependency in React adapters. Verify permissions, public DTO secret exclusion, CSRF, request identity, ETag conflicts, omitted fields, partial propagation/batch outcomes, FIQL escaping, bounded pagination, cancellation, stale session responses, context path and extension schema. No tests/build run. Exact BFF endpoints, live wire schema, Springdoc compatibility, generator licensing, binary and multipart operations, complete dynamic form and FIQL semantics remain open. R08 next: packaging and module selection; R09/R13/R15/R19 consolidate contracts. Any feature requiring Core changes must be redesigned within existing APIs or documented as a limitation, never implement Core changes.
