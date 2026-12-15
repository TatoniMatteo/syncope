# R03 — Feature inventory

Status: baseline feature catalogue established; operation-level parity verification pending.
Baseline: apache/syncope 7748a378ef0478c81cb2007ff63e8259c1a9a7eb (5.0.0-SNAPSHOT). Upstream strictly read-only.
Scope: complete recursive tree enumeration of client and extension page/widget classes and directory, wizard and REST adapter names; targeted body inspection of Enduser login, registration, recovery, profile, sidebar and forms; Console Anys, Security, Engagements, Types, Dashboard, Realms, Policies, WA, Connectors, Resources, Remediations, Audit, Domains, Implementations, Logs, NetworkServices, Notifications, Parameters, Reports and dashboard panels. Remaining extension bodies and operation-level call chains were not exhaustively inspected. No runtime tests. Inventory IDs are research identifiers, not API names or entitlements.

## Enduser baseline

| ID | Feature | Source evidence (relative to client/idrepo/enduser/src/main/java/org/apache/syncope/client/enduser unless noted) | Availability |
|---|---|---|---|
| EU-01 | Login/domain | pages/Login, common-ui BaseLogin | Public |
| EU-02 | Logout | pages/Logout | Session |
| EU-03 | MFA enrollment | pages/MfaEnroll | Conditional auth flow |
| EU-04 | Mandatory password change | pages/MustChangePassword | Conditional auth flow |
| EU-05 | Registration | pages/SelfRegistration, panels/UserSelfFormPanel | SELF_REGISTRATION_ALLOWED |
| EU-06 | Reset request | pages/SelfPasswordReset | PASSWORD_RESET_ALLOWED |
| EU-07 | Reset token confirmation | pages/SelfConfirmPasswordReset | Token flow |
| EU-08 | Profile overview | pages/Dashboard, widgets/UserProfileWidget | Authenticated |
| EU-09 | Edit profile | pages/EditUser, panels/UserFormPanel | Layout-dependent |
| EU-10 | Password management | pages/EditChangePassword | Layout-dependent |
| EU-11 | Security question | pages/EditSecurityQuestion | Configuration-dependent |
| EU-12 | Dismiss MFA | pages/DismissMfa | Conditional |
| EU-13 | Reauthentication | pages/ReauthLogin, BaseReauthPage | Timeout/configuration |
| EU-14 | Operation results | pages/SelfResult, panels/ResultPanel | Operation-dependent |
| EU-15 | Authentication profile | client/am/enduser pages/AuthProfile | AM module |
| EU-16 | Workflow requests | ext/flowable/client-enduser pages/Flowable, panels/UserRequestDetails | Flowable |
| EU-17 | OIDC login/logout | ext/oidcc4ui/client-enduser pages/OIDCClientLogin, OIDCClientBeforeLogout, OIDCClientLogout, resources/EnduserCodeConsumerResource, EnduserLogoutResource | OIDCC4UI |
| EU-18 | SAML login/logout | ext/saml2sp4ui/client-enduser pages/SAML2SPLogin, SAML2SPBeforeLogout, SAML2SPLogout, panels/SAMLSSOLoginFormPanel | SAML2SP4UI |

Availability descriptions are preliminary UI conditions; R04/R05 must verify server-side authorization and exact predicates.

Observed details:
- Login.java 49–58 reads PASSWORD_RESET_ALLOWED and SELF_REGISTRATION_ALLOWED via confParamOps, includes domain in links; discovers SSO panels; rejects anonymous/admin login names (110–113).
- SelfPasswordReset checks configured CAPTCHA and PASSWORD_RESET_SECURITY_QUESTION; confirm page consumes token and new password. Preserve URL compatibility and avoid leaking token or account-existence information; R04 to specify.
- SelfRegistration uses configurable UserFormLayoutInfo and user classes. AnyFormPanel contains details, groups, plain/derived attributes, resources and CAPTCHA sections. UserSelfFormPanel creates UserCR and handles storePassword and propagation results.
- UserFormPanel 105–120 restores omitted attributes, computes UserUR with AnyOperations.diff, skips empty updates, passes original ETag and handles propagation statuses. AnyFormPanel 133–152 handles omitted and empty plain and membership attributes. Preserve distinction between excluded fields and explicit deletion; do not blindly serialize browser form as replacement UserTO.
- Sidebar discovers IdM/AM/extension pages; extension visibility consults realm-specific SidebarLayout. Preserve config-driven visibility and avoid mounting unauthorized or unavailable features.
- BaseReauthPage intercepts access when reauth has expired. SSO/MFA/reauth state machines belong to R04.
- Candidate React information architecture: Overview, My profile, Security, optional Authentication profile and Requests, Preferences (new). No fixed routes or layout yet.

## Console baseline

| ID | Area | Evidence classes / pages |
|---|---|---|
| CO-01 | Authentication | Login, Logout, MfaEnroll, MustChangePassword |
| CO-02 | Dashboard/control | Dashboard, DashboardOverviewPanel, DashboardControlPanel, DashboardSystemPanel, DashboardAccessTokensPanel, DashboardExtensionsPanel |
| CO-03 | Users | Anys, UserDirectoryPanel, UserWizardBuilder |
| CO-04 | Groups | Anys, GroupDirectoryPanel, GroupWizardBuilder |
| CO-05 | Any objects | Anys, AnyObjectDirectoryPanel, AnyObjectWizardBuilder |
| CO-06 | Realms/templates | Realms, RealmDirectoryPanel, RealmWizardBuilder, TemplateWizardBuilder |
| CO-07 | Domains | Domains, DomainDirectoryPanel |
| CO-08 | Types | Types, AnyTypesPanel, AnyTypeClassesPanel, RelationshipTypesPanel, TypeExtensionDirectoryPanel |
| CO-09 | Schemas | Types, SchemasPanel, SchemaTypeWizardBuilder |
| CO-10 | Security | Security, RoleDirectoryPanel, DelegationDirectoryPanel, SecurityQuestionsPanel |
| CO-11 | Policies | Policies, PolicyTabProvider, AccountPolicyDirectoryPanel, PasswordPolicyDirectoryPanel, PolicyRuleDirectoryPanel |
| CO-12 | Implementations | Implementations, ImplementationDirectoryPanel |
| CO-13 | Engagements | Engagements, SchedTaskDirectoryPanel, CommandsPanel, MacroTaskDirectoryPanel |
| CO-14 | Notifications | Notifications, NotificationDirectoryPanel, MailTemplateDirectoryPanel, NotificationTaskDirectoryPanel |
| CO-15 | Reports | Reports, ReportDirectoryPanel |
| CO-16 | Audit | Audit, AuditRestClient |
| CO-17 | Logs | Logs, LogsPanel, LoggerConfRestClient |
| CO-18 | Parameters | Parameters, ParametersDirectoryPanel |
| CO-19 | Network services | NetworkServices, NetworkServiceDirectoryPanel |
| CO-20 | FIQL | FIQLQueryDirectoryPanel, FIQLQueryRestClient, realm and any search builders |

Observed page composition: Anys changes realm and any-type content; Types contains relationship types, any types, classes and schemas; Security contains roles, delegations and security questions; Engagements contains scheduled tasks, commands and macro tasks; Policies discovers provider tabs; Notifications contains notifications and mail templates; Logs offers Core/Console/Enduser/WA service tabs; Dashboard includes overview, access tokens, control, system and optional extension widgets. R05 must map actual Core entitlements and scopes for every action.

## Optional module inventory

| ID | Area | Source class evidence |
|---|---|---|
| IDM-01 | Connectors | Connectors, ConnectorDirectoryPanel, ConnectorWizardBuilder |
| IDM-02 | Resources | Resources, ResourceDirectoryPanel, ResourceWizardBuilder |
| IDM-03 | Mapping | ProvisionWizardBuilder, resource mapping components (detailed inventory R10) |
| IDM-04 | Provisioning | ProvisionWizardBuilder, ResourceWizardBuilder |
| IDM-05 | Policies | InboundPolicyDirectoryPanel, PropagationPolicyDirectoryPanel, PushPolicyDirectoryPanel |
| IDM-06 | Reconciliation/status | ReconciliationRestClient, AnyStatusDirectoryPanel, ResourceStatusDirectoryPanel |
| IDM-07 | Remediation | Remediations, RemediationDirectoryPanel, RemediationsWidget |
| IDM-08 | Linked accounts | LinkedAccountDetailsPanel, LinkedAccountWizardBuilder, MergeLinkedAccountsWizardBuilder |
| IDM-09 | CSV operations | CSVPullWizardBuilder, CSVPushWizardBuilder |
| IDM-10 | Provisioning tasks | PullTaskDirectoryPanel, PushTaskDirectoryPanel, PropagationTaskDirectoryPanel, LiveSyncTaskDirectoryPanel (shared Console infrastructure, module-specific availability to verify) |
| IDM-11 | Topology | jsPlumb-based topology candidate; exact page placement and operations pending R10 |
| AM-01 | Auth modules | WA, AuthModuleDirectoryPanel |
| AM-02 | Attribute repositories | AttrRepoDirectoryPanel |
| AM-03 | Password management | PasswordManagementDirectoryPanel |
| AM-04 | Client apps | ClientAppDirectoryPanel, CASSPDirectoryPanel, SAML2SPDirectoryPanel, OIDCRPDirectoryPanel |
| AM-05 | SAML2 IdP | SAML2IdPEntityDirectoryPanel |
| AM-06 | OIDC provider | OIDCOpEntityRestClient, WA OIDC tab |
| AM-07 | WA config | WAConfigDirectoryPanel |
| AM-08 | Auth profiles | AuthProfileDirectoryPanel, AuthProfileItemDirectoryPanel |
| AM-09 | Sessions | AMSessionDirectoryPanel, WASessionRestClient |
| AM-10 | Config push | WA, WAPushModalPanel |
| AM-11 | Policies | AccessPolicyDirectoryPanel, AttrReleasePolicyDirectoryPanel, AuthPolicyDirectoryPanel, TicketExpirationPolicyDirectoryPanel |

AM WA page body confirms conditional tabs and config push guarded by WA_CONFIG_PUSH and instance availability. Full entitlement map R05, not inferred from class names.

| Extension | Console | Enduser |
|---|---|---|
| Flowable | Flowable, FlowableModelerPopupPage, UserRequests, BpmnProcessDirectoryPanel, UserRequestDirectoryPanel, UserRequestFormDirectoryPanel, UserRequestFormsWidget | Flowable, UserRequestDetails |
| OIDCC4UI | OIDCC4UI, OIDCProvidersDirectoryPanel, OIDCProviderWizardBuilder, OIDCClientLogin/Logout/BeforeLogout/SelfReg | OIDCClientLogin/Logout/BeforeLogout, SSO panel and callback resources |
| SAML2SP4UI | SAML2SP4UI, SAML2IdPsDirectoryPanel, SAML2IdPWizardBuilder, SAML2SPLogin/Logout/BeforeLogout/SelfReg | SAML2SPLogin/Logout/BeforeLogout, SSO panel |
| SCIMv2 | SCIMConfPage, SCIMConfRestClient | No Enduser page identified |

Extension inventory primarily class-name evidence; inspect each operation and callback in R04/R06 before implementation.

## Dashboard baseline and future distinction

DashboardOverviewPanel creates total users/groups, any-type or role/resource counts, users-by-status, completeness, any-by-realm and load widgets; load calls anonymous system service. DashboardControlPanel uses JobWidget; DashboardAccessTokensPanel exposes access-token directory; DashboardSystemPanel has threshold/elements configuration; extensions add widgets, e.g. remediation and workflow forms. These are existing capabilities, not a requirement to replicate each chart. R18 must document metric definitions, query sources, accuracy, costs, permissions and replacement/deprecation rationale. Move administrative operations such as access-token management to an appropriate route if approved; dashboard can link there. No widget query on login critical path; independent loading and bounded concurrency.

## Cross-cutting parity and new requirements

Existing behaviors to preserve or explicitly migrate: configurable pages/menus and realm layouts; domain/realm scopes; localization; pagination, sorting, filters, ETags, bulk actions where present; binary fields and previews; error feedback, provisioning results; module-specific routes and callbacks; session/MFA/SSO flows; preferences; audit and Core validation. R10/R13/R15/R16 refine component and interaction contracts. New requirements (not represented as existing functionality): consistent MUI controls, shared shell, extension SDK, improved authorization-aware navigation/actions, theme/locale switching, progressive loading, customizable dashboard, improved CRUD interactions and productivity. Wicket remains supported/default; React is optional and ready to use. No forced migration.

## Implementation readiness and priority

Phase 1 foundations: shared auth/session, configuration, layout, extension registration, form renderer, error/loading, authorization, i18n/theme. Phase 2 Enduser: EU-01–14 core flows including conditional security; EU-15–18 module parity before claiming full Enduser parity. Phase 3 Console: shared directories and search, then IdRepo/IdM/AM/extensions based on dependencies. These are proposed sequencing groups, not release commitments. Feature status is inventoried, not implemented or verified. Each implementation spec must list exact operations, source evidence, API/entitlements, configuration predicates, UX states, extension dependencies and acceptance tests. No feature silently dropped; differences require documented decision.

## Source roots

- https://github.com/apache/syncope/tree/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/client
- https://github.com/apache/syncope/tree/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/ext
- https://github.com/apache/syncope/blob/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/client/idrepo/enduser/src/main/java/org/apache/syncope/client/enduser/panels/UserFormPanel.java
- https://github.com/apache/syncope/blob/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/client/idrepo/enduser/src/main/java/org/apache/syncope/client/enduser/panels/AnyFormPanel.java
- https://github.com/apache/syncope/blob/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/client/idrepo/console/src/main/java/org/apache/syncope/client/console/pages/Dashboard.java
- https://github.com/apache/syncope/blob/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/client/am/console/src/main/java/org/apache/syncope/client/console/pages/WA.java

## Open items

Tool call budget ended targeted inspection before all extension bodies could be read. Full operation-level parity remains open; R04–R19 and implementation specifications must expand this catalogue with verified details. No code or tests changed. Next R04 authentication and sessions.
