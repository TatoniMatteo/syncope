# R04 — Authentication and session architecture

Status: source-backed design proposal; security protocol edge cases and concurrency PoCs remain required before implementation. Baseline apache/syncope 7748a378ef0478c81cb2007ff63e8259c1a9a7eb (5.0.0-SNAPSHOT). Upstream strictly read-only. Wicket remains supported/default; React is optional.

## Evidence and scope

Inspected BaseLogin, BaseMfaEnroll, ReauthLogin, existing sessions (R02), SyncopeClient/FactoryBean/AnonymousClient and obtaining JWT handler, Core AccessTokenLogic, AccessTokenDataBinderImpl, UserSelfLogic, MfaLogic, UsernamePasswordAuthenticationProvider, AuthDataAccessor, OIDC LoginResource/CodeConsumerResource and SAML AssertionConsumerResource. Located extension Core logic entry points; did not audit complete protocol internals, JWT validation/filter chain, all logout resources or deployment session behavior. No build or runtime testing.

Pinned source roots:
- https://github.com/apache/syncope/tree/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/client/idrepo
- https://github.com/apache/syncope/blob/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/core/idrepo/logic/src/main/java/org/apache/syncope/core/logic/AccessTokenLogic.java
- https://github.com/apache/syncope/blob/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/core/provisioning-java/src/main/java/org/apache/syncope/core/provisioning/java/data/AccessTokenDataBinderImpl.java#L128-L151
- https://github.com/apache/syncope/blob/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/core/idrepo/logic/src/main/java/org/apache/syncope/core/logic/MfaLogic.java
- https://github.com/apache/syncope/blob/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/core/idrepo/logic/src/main/java/org/apache/syncope/core/logic/UserSelfLogic.java
- https://github.com/apache/syncope/blob/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/core/spring/src/main/java/org/apache/syncope/core/spring/security/AuthDataAccessor.java
- https://github.com/apache/syncope/tree/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/ext/oidcc4ui
- https://github.com/apache/syncope/tree/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/ext/saml2sp4ui
- Spring Security session management: https://docs.spring.io/spring-security/reference/7.0/servlet/authentication/session-management.html
- Spring Security CSRF: https://docs.spring.io/spring-security/reference/servlet/exploits/csrf.html
- OWASP session management: https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html
- OWASP CSRF: https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html

## Observed behavior

SyncopeClient default credential flow uses ObtainingJWTAuthenticationHandler, obtains a token and expiry via AccessTokenService.login, stores Bearer header and clears Basic credentials. Explicit Basic and JWT handlers exist. Anonymous client uses Basic credentials, including Actuator info requests. self() reads UserTO plus owned entitlement and delegation headers. Core AccessTokenLogic rejects anonymous token issuance. Enduser session falls back to anonymous in getService when no user client exists; do not copy this behavior into BFF. Console reloadSettings performs sequential anonymous info requests and self; not all data belongs on login critical path.

Core UserSelfLogic requires ANONYMOUS for registration, reset request/confirmation and compliance; registration and reset are also gated by config. Update requires authenticated non-anonymous and excludes MFA_ENROLL/MUST_CHANGE_PASSWORD. Mandatory password change requires its limited entitlement. MfaLogic requires ANONYMOUS for generate/enrolled/check; enroll requires MFA_ENROLL or admin-specific condition; self dismiss excludes anonymous and restricted states. Core auth provider already throttles attempts and audits; BFF must complement, not replace or circumvent, these controls.

BaseLogin checks MFA_ENABLED and enrollment; for enrolled users combines password and OTP in existing Core credential format, for unenrolled users stores credentials temporarily in Wicket session and redirects to enrollment. AuthDataAccessor grants MFA_ENROLL authorities after password verification for unenrolled users, supports TOTP and consumes recovery codes. MUST_CHANGE_PASSWORD authorities are also restricted. BaseMfaEnroll generates QR, verifies OTP, shows recovery codes and enrolls. ReauthLogin locks username/domain and marks SSO panels as reauth. Existing Enduser disallows admin/anonymous login; Console must preserve its distinct admin handling.

## R04-D01 — Same-origin BFF, explicit identity boundary

Use existing Spring Boot deployment and Java REST library, not a second identity provider or Node backend. React receives an opaque HttpOnly session cookie, sanitized session DTO and CSRF token; never receives Core JWT, technical credentials or raw configuration. Explicit public operation allowlist, with server-selected validated domain. Separate anonymous and authenticated client providers; protected requests never fall back to anonymous. No generic arbitrary Core proxy, no browser-chosen Core URL/service/identity. Core remains authorization authority. Public DTOs omit secrets and sensitive administrative data. Use existing config and CAPTCHA semantics; server enforces availability and challenge verification. Apply rate limits and generic public errors to reduce enumeration/abuse; do not swallow Core unavailability as enrollment=false.

## R04-D02 — Client concurrency and token lifecycle

SyncopeClientFactoryBean and underlying CXF factory contain mutable domain/header/authentication state. getService synchronizes proxy creation but refresh/logout/delegatedBy mutate headers outside that scope; current wrappers cache/reset proxies and use ETags. Do not share mutable proxies across independent BFF requests. Candidate: session stores immutable auth snapshots (domain, identity, token, expiry, delegation, generation); request-local client/proxy constructed from validated snapshot; reuse underlying transport only if safe and measured. Never globally mutate factory/domain/delegation. Coordinate refresh/logout per session; reject stale completion after generation changes, cancel/invalidate outstanding requests where feasible. Never retry mutations automatically on authentication failure. Evaluate cross-session coordination because Core tokens are owner-based: AccessTokenDataBinderImpl.create reuses unexpired token when replace=false; AccessTokenLogic refresh/logout use findByOwner. Do not assume one Core JWT per browser, or logout independence. Verify same-user parallel sessions, Enduser/Console and Wicket/React interaction, old token validity after refresh, domain isolation and delegated token semantics; preserve Core semantics unless separate approved change. Start with explicit session expiry/relogin or refresh matching existing behavior; do not introduce unlimited silent refresh. Use idle/absolute timeout and Core token expiration; exact values/configuration deferred. No periodic widget activity should automatically extend user session without explicit policy.

## R04-D03 — State machine and restricted flows

Authoritative server states: anonymous, authentication transaction, MFA challenge, MFA enrollment required, mandatory password change required, authenticated, expired; reauthentication is a purpose-bound transaction attached to an authenticated identity, not a global privilege elevation. Frontend uses discriminated unions; no XState requirement. Restricted transactions have opaque IDs, short TTL, session/domain/principal binding, single-use completion, cancellation and attempt limits. Never set ordinary authenticated SecurityContext for partial states. Access to normal endpoints is denied until full authentication; transaction-specific allowlists only.

MFA: prefer password verification before generating enrollment secret. Core supports limited Basic authentication for MFA_ENROLL; investigate whether a safe purpose-bound credential proof is available without Core changes. Candidate requiring credential re-entry on final enroll rather than storing plaintext in ordinary session. Do not issue/store a general-purpose JWT for a partial authentication state until Core behavior validated. Generate secret/recovery codes server-side, return only display data required by user, verify OTP against server-held generated secret, never accept arbitrary client-supplied Mfa object, clear on cancel/expiry/success. Preserve admin recovery-code and Master-domain admin behavior. Reauthenticate after successful enrollment. Password change: use restricted Core Basic path and MUST_CHANGE_PASSWORD, prompt current credentials again if needed, clear transaction then authenticate anew; verify MFA ordering and SSO password-change behavior. No password/OTP/recovery code persistence in browser storage/logs. Reauth: lock principal/domain, check same identity after SSO, server checks freshness on sensitive operations, preserve configured timeout; do not allow user to change identity under reauth. Validate all restricted paths against Core, including special admin behavior, before implementation.

## R04-D04 — SSO adapter, not protocol reimplementation

OIDCC4UI LoginResource calls createLoginRequest via anonymous service and stores OP/request ID in Wicket session; callback calls service.login. SAML AssertionConsumerResource calls validateLoginResponse. Both pass returned token/expiry/logout support through Wicket PageParameters or prepare self-registration. No claim that current Wicket redirect exposes token publicly without further inspection. React BFF controllers consume response on server and redirect without token or user attributes in URL. Keep OIDC/SAML protocol logic in existing Core extensions; register frontend provider adapters only when installed/configured. Store provider, domain, purpose, correlation, expected callback and validated local return path server-side. Verify state/nonce/PKCE, SAML signature/audience/recipient/InResponseTo and replay protections in actual Core implementation before release; do not assume all are present. Reject unsolicited/mismatched/reused callbacks unless explicitly supported and safely designed. Preserve self-registration, reauth and SLO; store pending registration data server-side, allowlisted editable fields, never trust query-provided identity. Keep callback URI stable/configurable and trust forwarded headers only from configured proxies. OIDC GET and SAML cross-site POST require distinct cookie/correlation design; SameSite=Lax alone may not carry session on SAML POST. Use narrowly scoped secure correlation cookie or server-side transaction mechanism after PoC; never globally weaken session cookie or disable CSRF. Validate logout callbacks and clear session even if Core/IdP logout fails; define cross-app effects.

## R04-D05 — Spring Security and session persistence

Use native SecurityFilterChain, AuthenticationProvider/Manager, SecurityContextRepository, SessionAuthenticationStrategy, CsrfTokenRepository, entry point/access denied and logout handlers. For custom REST login explicitly execute session strategy and persist security context; rotate session ID and clear pre-auth state. No normal authentication until Core self/identity validation succeeds. Separate Actuator and React API chains; no unchanged Wicket permissive chain in React mode. Default deny unknown API routes; public static assets and explicitly listed public endpoints only. Mode coexistence R08. Session cookie HttpOnly, Secure in HTTPS, no broad Domain, context-appropriate path, SameSite candidate Lax with SSO-specific validation. Disable URL session tracking. CSRF active for unsafe operations including login/logout, refresh token after login/logout; token available to SPA through dedicated endpoint or framework-supported mechanism, separate from HttpOnly session cookie. Exact Spring version/config to be pinned in R08. CSP compatible with MUI styling (nonce strategy to study), no arbitrary external scripts, no-store sensitive responses, validated redirect paths, bounded request size, trusted forwarded headers. Session store defaults to existing supported servlet deployment model; evaluate sticky sessions/replication and Spring Session only if needed. Do not serialize live CXF clients or plaintext credentials.

## Candidate BFF API (not final R07 contract)

GET /api/public/config: sanitized domain/config/provider availability; no credentials.
GET /api/auth/csrf: obtain CSRF token; no-store.
GET /api/auth/session: sanitized state/identity/entitlements as appropriate; no JWT.
POST /api/auth/login: credentials/domain/OTP as required; returns state or transaction reference; no automatic dashboard data.
POST /api/auth/mfa/enrollment/start, /complete, /cancel: transaction-bound.
POST /api/auth/password/change-required: restricted flow.
POST /api/auth/reauth: authenticated identity-bound proof.
POST /api/auth/logout: revoke according to Core semantics and invalidate local state.
POST /api/public/registration, /password-reset/request, /password-reset/confirm: explicit anonymous operations, config and anti-abuse checks.
SSO start/callback/logout endpoints per installed provider; preserve protocol methods and callbacks; exact URLs R07/R08.
GET /api/self and protected feature routes: ordinary authenticated state only.

Use 401 for missing/expired authentication, 403 for authenticated denial, separate structured transaction-required state/error codes and 409/412 where appropriate for conflicts/ETags. Distinguish invalid CSRF from expiry; never global logout on every 403. No raw Core exception messages, stack traces or technical headers exposed. Localized stable error codes R07. Login/bootstrap retrieves only identity/entitlements and necessary config; other data after shell. Cache query keys by identity/domain/delegation, clear on logout/change, guard stale requests across generation. Do not persist sensitive query caches. Domain change requires new authentication or explicit approved flow; do not trust browser header on protected APIs.

## Validation gates before implementation sign-off

- Credential login success/failure, suspended/disabled, forbidden admin Enduser, anonymous login rejection, no credential/JWT leakage in browser/network response/logs.
- MFA enrolled/unenrolled, TOTP/recovery code, invalid OTP, cancel/expire/replay, admin exceptions, mandatory password change, combined restricted states, no ordinary route access before completion.
- Reauth freshness and same identity, SSO login/self-registration/logout/reauth, invalid callback/state/replay, reverse proxy and context path, cross-site SAML POST cookie behavior.
- CSRF login/logout and mutations, token rotation, session fixation, cookie scope, expiry and direct URL access, Actuator isolation, CORS/CSP, public endpoint enumeration/rate limit and config gating.
- Concurrent requests with different domain/user/ETag/delegation, refresh/logout race and same-owner Core token behavior across browsers/apps; transport reuse and cost measurement.
- Wicket default unchanged, React mode security active, no React endpoints in Wicket mode; deployment packaging R08.
- No widget requests on authentication critical path; frontend invalidates cache on identity transitions.

These are future PoC/test criteria, not executed results. R04 is a design baseline, not a production-ready security specification: unresolved MFA credential proof, token revocation semantics, SSO protocol verification/correlation and exact Spring wiring are blocking decisions for authentication implementation. R05 next; R07/R08/R20 consolidate contracts and validate design. No upstream or application code changes.
