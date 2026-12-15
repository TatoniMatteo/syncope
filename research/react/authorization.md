# R05 — Authorization architecture

Status: source-backed authorization design and baseline matrix; operation-level UI call graphs and persistence-specific checks remain open. Baseline apache/syncope 7748a378ef0478c81cb2007ff63e8259c1a9a7eb (5.0.0-SNAPSHOT). Upstream strictly read-only. Wicket remains supported; no application changes.

## Evidence and findings

Inspected IdRepoEntitlement, IdMEntitlement, AMEntitlement, AnyEntitlement, RealmUtils, SyncopeGrantedAuthority, AuthDataAccessor, AnyDAO interface, Console BasePage, ActionPanel, RealmsUtils, AnyPanel, UserDirectoryPanel, DashboardOverviewPanel, and authorization annotations of the Core logic classes listed below. R02/R04 supply session and self endpoint evidence. Extension entitlement classes identified by tree; not every constant or service call traced. No runtime tests.

- SyncopeClient.Self carries user, Map<String, Set<String>> entitlements and delegations. Preserve existing effective entitlements, never derive access from role names. AnyEntitlement generates anyTypeKey + '_' + operation (SEARCH, CREATE, READ, UPDATE, DELETE); extensions can contribute strings. Standard constants can be generated from Java during build, but runtime identifiers must remain extensible. ANONYMOUS, MFA_ENROLL, MUST_CHANGE_PASSWORD are restricted states, not ordinary assignable permissions (excluded from IdRepoEntitlement.values()).
- Console SyncopeConsoleSession.owns uses startsWith after stripping manager suffix; Core RealmUtils.subtree uses equality or slash-delimited prefix. /employees must not grant /employees-external. Confirmed predicate discrepancy, not an established Core vulnerability.
- Core ManagerRealm encodes realmPath@AnyTypeKind@anyKey. AuthDataAccessor generates manager grants for specifically managed users/groups/objects; Base manager entitlements are also granted. Console RealmsUtils.getFullPath strips suffix, losing entity scope. Do not equate manager grant with entire subtree. Exact DAO/binder membership semantics and persistence implementations must be verified before an exact evaluator is implemented.
- Core RealmUtils.getEffective intersects requested and granted static subtrees in both directions and includes manager scopes. Search from a parent can yield authorized descendants even when exact parent mutation is denied. Distinguish search overlap, realm administration and entity operation. Do not assume separate dynamic-realm semantics from older releases; verify whether/how supported in this baseline.
- owns returns on first present entitlement in a comma-separated string, including a failed scope check; it does not express explicit AND or reliable OR. UserDirectoryPanel EDIT invokes restClient.read and declares USER_READ,USER_UPDATE. Both read and update are needed for existing edit flow. ActionPanel invokes owns for render authorization. Row action uses directory realm, not necessarily entity realm. Audit history action declares USER_READ,AUDIT_LIST while Core AuditLogic.search needs AUDIT_SEARCH; trace AuditHistoryModal to establish full call graph before final mapping.
- BasePage gates Anys on REALM_SEARCH, Types on ANYTYPECLASS_LIST, Notifications on NOTIFICATION_LIST, Engagements on TASK_LIST/IMPLEMENTATION_LIST. A parent menu predicate does not capture independent child features. Build navigation from authorized child routes instead.
- DashboardOverviewPanel calls anonymous numbers() and system() at construction and refresh. Anonymous access is a server technical capability, not a grant to expose those data to every signed-in browser. R18 must define approved metrics and exposure scopes.
- RealmLogic.search is authenticated, uses REALM_SEARCH for attribute visibility and constrains attribute queries; structure visibility is not administration. DelegationLogic allows owner operations or administrative entitlements, list returns own when no DELEGATION_LIST. FIQLQueryLogic checks owner and skip conditions. These cannot be mapped to invented CRUD entitlements.

## Baseline operation matrix (Core declaration, not complete UI permission)

Notation: P = authenticated (ordinary BFF session for protected operations); prefix + suffix denotes literal existing entitlement; "-" means not mapped, not unrestricted. Additional scope/ownership/inputs and auxiliary calls must be verified. No fallback to anonymous for protected operations.

| Feature / source logic | List/search | Read | Create | Update | Delete | Other |
|---|---|---|---|---|---|---|
| UserLogic | USER_SEARCH | USER_READ | USER_CREATE | USER_UPDATE | USER_DELETE | status/link/unlink/assign/unassign/provision/deprovision USER_UPDATE; verifySecurityAnswer USER_SEARCH |
| GroupLogic | GROUP_SEARCH | GROUP_READ | GROUP_CREATE | GROUP_UPDATE | GROUP_DELETE | own P excluding anonymous; resource operations GROUP_UPDATE; group task operation TASK_CREATE AND TASK_EXECUTE |
| AnyObjectLogic | type_SEARCH | type_READ (binder path to verify) | type_CREATE | type_UPDATE | type_DELETE | dynamic identifier and DAO checks |
| RealmLogic | P; REALM_SEARCH controls attribute visibility/filtering | - | REALM_CREATE on parent | REALM_UPDATE before/after | REALM_DELETE | scope checks |
| RoleLogic | ROLE_LIST | ROLE_READ | ROLE_CREATE | ROLE_UPDATE | ROLE_DELETE | getAnyLayout P; setAnyLayout ROLE_UPDATE |
| AnyTypeLogic | ANYTYPE_LIST | ANYTYPE_READ | ANYTYPE_CREATE | ANYTYPE_UPDATE | ANYTYPE_DELETE | |
| AnyTypeClassLogic | ANYTYPECLASS_LIST | ANYTYPECLASS_READ | ANYTYPECLASS_CREATE | ANYTYPECLASS_UPDATE | ANYTYPECLASS_DELETE | |
| RelationshipTypeLogic | RELATIONSHIPTYPE_LIST | RELATIONSHIPTYPE_READ | RELATIONSHIPTYPE_CREATE | RELATIONSHIPTYPE_UPDATE | RELATIONSHIPTYPE_DELETE | |
| SchemaLogic | P | P | SCHEMA_CREATE | SCHEMA_UPDATE | SCHEMA_DELETE | dropdown values P |
| SecurityQuestionLogic | P | SECURITY_QUESTION_READ | SECURITY_QUESTION_CREATE | SECURITY_QUESTION_UPDATE | SECURITY_QUESTION_DELETE | readByUser ANONYMOUS explicit reset path only |
| PolicyLogic | POLICY_LIST | POLICY_READ | POLICY_CREATE | POLICY_UPDATE | POLICY_DELETE | all policy types |
| ImplementationLogic | IMPLEMENTATION_LIST | IMPLEMENTATION_READ | IMPLEMENTATION_CREATE | IMPLEMENTATION_UPDATE | IMPLEMENTATION_DELETE | |
| TaskLogic | TASK_LIST | TASK_READ | TASK_CREATE | TASK_UPDATE | TASK_DELETE | execute/actionJob TASK_EXECUTE; list executions TASK_READ; recent/jobs TASK_LIST; delete executions/purge TASK_DELETE |
| CommandLogic | IMPLEMENTATION_LIST | IMPLEMENTATION_READ | - | - | - | run COMMAND_RUN; implementation CRUD separate |
| ReportLogic | REPORT_LIST | REPORT_READ | REPORT_CREATE | REPORT_UPDATE | REPORT_DELETE | execute/actionJob REPORT_EXECUTE; export/list executions REPORT_READ; recent/jobs REPORT_LIST; delete executions REPORT_DELETE |
| NotificationLogic | NOTIFICATION_LIST | NOTIFICATION_READ | NOTIFICATION_CREATE | NOTIFICATION_UPDATE | NOTIFICATION_DELETE | getJob NOTIFICATION_LIST; actionJob NOTIFICATION_EXECUTE |
| MailTemplateLogic | MAIL_TEMPLATE_LIST | MAIL_TEMPLATE_READ | MAIL_TEMPLATE_CREATE | MAIL_TEMPLATE_UPDATE | MAIL_TEMPLATE_DELETE | getFormat READ, setFormat UPDATE |
| AuditLogic | AUDIT_LIST (confs) | AUDIT_READ | AUDIT_SET | AUDIT_SET | AUDIT_DELETE | events AUDIT_LIST OR NOTIFICATION_LIST; search AUDIT_SEARCH |
| DelegationLogic | P (own) / DELEGATION_LIST (all) | P + owner or DELEGATION_READ | P + owner or DELEGATION_CREATE | P + owner or DELEGATION_UPDATE | P + owner or DELEGATION_DELETE | invalidates delegated user's token on changes |
| FIQLQueryLogic | P + owner | P + owner | P | P + owner | P + owner | skip conditions apply |
| AccessTokenLogic (R04) | ACCESS_TOKEN_LIST | - | - | - | ACCESS_TOKEN_DELETE | login/refresh/logout authenticated with additional restrictions |
| SyncopeLogic | - | - | - | - | - | exportInternalStorageContent KEYMASTER; assignable groups and type extensions P |
| Domain/network/parameters/logs | Pending direct Keymaster/Actuator service tracing | - | - | - | - | Wicket menu KEYMASTER (domain/network also Master); LOGGER_LIST/UPDATE constants not sufficient evidence for complete flow |

## IdM matrix

| Logic | List | Read | Create | Update | Delete | Other |
|---|---|---|---|---|---|---|
| ConnectorLogic | CONNECTOR_LIST | CONNECTOR_READ | CONNECTOR_CREATE | CONNECTOR_UPDATE | CONNECTOR_DELETE | reload CONNECTOR_RELOAD; bundles/object classes READ; check READ AND (CREATE OR UPDATE) |
| ResourceLogic | RESOURCE_LIST | RESOURCE_READ | RESOURCE_CREATE | RESOURCE_UPDATE | RESOURCE_DELETE | sync token UPDATE; read connobject RESOURCE_GET_CONNOBJECT; search connobjects RESOURCE_LIST_CONNOBJECT; check CONNECTOR_READ AND (CONNECTOR_CREATE OR CONNECTOR_UPDATE) |
| ReconciliationLogic | - | RESOURCE_GET_CONNOBJECT (status) | - | - | - | push/pull including CSV TASK_EXECUTE |
| RemediationLogic | REMEDIATION_LIST | REMEDIATION_READ | - | REMEDIATION_REMEDY | REMEDIATION_DELETE | remedy also underlying entity operation checks to verify |

## AM matrix

| Logic | List | Read | Create | Update | Delete | Other |
|---|---|---|---|---|---|---|
| AuthModuleLogic | AUTH_MODULE_LIST | AUTH_MODULE_READ | AUTH_MODULE_CREATE | AUTH_MODULE_UPDATE | AUTH_MODULE_DELETE | Core list also ANONYMOUS; SAML configuration technical operations not public BFF |
| AttrRepoLogic | ATTR_REPO_LIST | ATTR_REPO_READ | ATTR_REPO_CREATE | ATTR_REPO_UPDATE | ATTR_REPO_DELETE | Core list also ANONYMOUS |
| PasswordManagementLogic | PASSWORD_MANAGEMENT_LIST | PASSWORD_MANAGEMENT_READ | PASSWORD_MANAGEMENT_CREATE | PASSWORD_MANAGEMENT_UPDATE | PASSWORD_MANAGEMENT_DELETE | Core list also ANONYMOUS |
| ClientAppLogic | CLIENTAPP_LIST | CLIENTAPP_READ | CLIENTAPP_CREATE | CLIENTAPP_UPDATE | CLIENTAPP_DELETE | |
| AuthProfileLogic | AUTH_PROFILE_LIST | AUTH_PROFILE_READ | AUTH_PROFILE_CREATE | AUTH_PROFILE_UPDATE | AUTH_PROFILE_DELETE | selfRead/selfUpdate/selfDelete P excluding anonymous |
| SAML2IdPEntityLogic | SAML2_IDP_ENTITY_LIST | SAML2_IDP_ENTITY_GET | SAML2_IDP_ENTITY_SET | SAML2_IDP_ENTITY_SET | SAML2_IDP_ENTITY_DELETE | GET/SET also technical ANONYMOUS |
| OIDCOpEntityLogic | - | OIDC_OP_ENTITY_GET | OIDC_OP_ENTITY_SET | OIDC_OP_ENTITY_SET | OIDC_OP_ENTITY_DELETE | OIDC_JWKS_GENERATE; get/set/generate also technical ANONYMOUS |
| WAConfigLogic | WA_CONFIG_LIST | WA_CONFIG_GET | WA_CONFIG_SET | WA_CONFIG_SET | WA_CONFIG_DELETE | WA_CONFIG_PUSH; list also technical ANONYMOUS |
| WA sessions | WA_SESSION_LIST candidate | - | - | - | WA_SESSION_DELETE candidate | direct WA service authorization pending |

Never expose technical anonymous AM operations via generic browser API. Self auth profile suboperations and WA client-side service checks still require tracing.

## Extensions

- BpmnProcessLogic: list P, export definition/diagram BPMN_PROCESS_GET, import BPMN_PROCESS_SET, delete BPMN_PROCESS_DELETE.
- UserRequestLogic: list/start own/cancel/claim/unclaim/get/list forms/submit annotated P; start for other user USER_REQUEST_START. Programmatic ownership/assignment and additional entitlements pending.
- UserWorkflowTaskLogic: available tasks WORKFLOW_TASK_LIST AND USER_READ; execute next USER_UPDATE.
- OIDCC4UIProviderLogic: list P, create/discovery OP_CREATE, read OP_READ, update OP_UPDATE, delete OP_DELETE.
- SAML2SP4UIIdPLogic: list P, read IDP_READ, import IDP_IMPORT, update IDP_UPDATE, delete IDP_DELETE.
- SCIMLogic inspected service provider configuration/schema/resource type discovery P; SCIM administration configuration endpoint and entitlement mapping pending. Do not infer CRUD rules from discovery.
- R04 covers Enduser authentication, self registration/reset, MFA and self update. Enduser AM/Flowable self flows require detailed verification.

## R05-D01 — Existing entitlement model, no parallel RBAC

Use authoritative Core effective entitlements returned by self for the active domain and delegation. Keep raw scopes intact server-side; expose sanitized normalized representation to UI only as required. No role-name checks, no default wildcard, no special admin bypass inferred from username. Restricted auth states never authorize normal application routes. Unknown entitlement, absent module or missing context does not imply access. Evaluate normal static scopes with slash boundary. Preserve manager scopes and defer complex entity-specific cases to trusted server decision based on existing semantics. Do not copy Core persistence code or add dependencies from BFF to persistence modules simply to reuse a predicate.

## R05-D02 — Central declarative requirements

Define operation identifiers for UI documentation and reuse (not new Core permissions). Each feature registers routes, queries, actions and required expressions. An expression supports explicit allOf/anyOf, authenticated state, entitlement with operation-specific scope, ownership and availability conditions. Distinguish entitlement presence for unscoped Core methods, static subtree for mutations, subtree overlap for searches, exact context/entity checks for manager scopes, and server-resolved conditions. No CSV entitlement lists or ad hoc role checks. Compose prerequisites from all mandatory calls in a UI operation (read+update for existing edit flow; search for directory). Do not require unrelated optional queries: omit optional fields/subfeatures if unauthorized. Prefer a single source of requirements for frontend navigation/queries/actions and BFF checks/docs, e.g. versioned manifest generated/shared from Java contracts; exact generation/SDK R06/R07/R09. Core remains final authority. Do not parse Spring SpEL mechanically as a complete authorization policy.

Illustrative operation registry: users.list = USER_SEARCH scoped search; users.edit = allOf(USER_READ, USER_UPDATE) scoped to selected entity; connectors.check = allOf(CONNECTOR_READ, anyOf(CONNECTOR_CREATE, CONNECTOR_UPDATE)); audit.history = required call chain including AUDIT_SEARCH, pending exact scope. Registry IDs are not assignable roles or entitlements.

## R05-D03 — UX and query gating

Parent menu visible iff at least one authorized child is available; route guard and query enabled state use the same requirement. No unauthorized requests fired on mount, prefetch, refresh or hidden tabs. Hide unauthorized actions by default; disable with reason for contextual unavailability or where useful to explain a prerequisite. Evaluate row actions with actual entity metadata, not selected directory realm. Bulk action evaluate every selected entity; present authorized subset only with explicit user choice and report partial results, never silently act on subset. Direct navigation returns controlled access-denied page; backend checks remain mandatory. Unknown/initializing state must not flash privileged UI; avoid showing unavailable features during authorization loading.

## R05-D04 — Complex rules and freshness

Use tri-state allowed/denied/unknown for local decisions. Unknown requires trusted server resolution or action remains unavailable; no probing by invoking mutations. Prefer enriching existing authorized list/detail response with action availability where genuinely required, not N+1 checks. Evaluate exact feasibility of read-only server resolution using existing Core services; if no safe way to determine complex rules without Core changes, document limitation and handle actual 403 gracefully rather than guessing. Do not grant extra Core privilege to BFF. Re-evaluate on domain/delegation change, login, refresh and relevant mutations; isolate query keys by effective identity. Handle authorization revocation and stale in-flight responses. 401 authentication invalid, 403 denial (or distinct CSRF code); refresh session metadata when appropriate, no automatic mutation retries, no global logout for generic 403. No guarantee that UI can predict all dynamic server checks.

## R05-D05 — Administrator documentation

For every feature/operation maintain matrix entry: stable UI operation ID, mandatory and optional Core service calls, entitlement expression, scope/context, config/module prerequisite, evidence path/method, error behavior and status verified/pending. Generate user-facing permission docs from reviewed registry if feasible. Include examples for least-privilege roles without inventing role requirements. Extension SDK must require same metadata and fail closed when missing. R03 feature IDs tie to matrix. R07 will map endpoint contracts; each implementation spec must complete operation-level entries before code.

## Validation gates

Static realm equality, child, sibling prefix, root, parent search overlap; manager user/group/object scope without privilege expansion; dynamic any type; missing scope; AND/OR order independence; owner vs admin delegation/FIQL; same username different domains; delegation changes and revocation; restricted MFA/password states; list-only/read-only/update-only role and auxiliary query restrictions; unauthorized routes, menu, row, bulk and widgets issue zero known-forbidden queries; anonymous technical AM APIs never publicly exposed; direct BFF calls still checked by Core; 403 race handling, no N+1 permission requests. Validate against real Core and supported persistence backends. No tests run.

## Source references

All pinned to 7748a378ef0478c81cb2007ff63e8259c1a9a7eb:
- https://github.com/apache/syncope/blob/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/core/persistence-api/src/main/java/org/apache/syncope/core/persistence/api/utils/RealmUtils.java
- https://github.com/apache/syncope/blob/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/core/spring/src/main/java/org/apache/syncope/core/spring/security/AuthDataAccessor.java
- https://github.com/apache/syncope/blob/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/client/idrepo/console/src/main/java/org/apache/syncope/client/console/SyncopeConsoleSession.java
- https://github.com/apache/syncope/blob/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/client/idrepo/console/src/main/java/org/apache/syncope/client/console/panels/UserDirectoryPanel.java
- https://github.com/apache/syncope/blob/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/client/idrepo/console/src/main/java/org/apache/syncope/client/console/pages/BasePage.java
- https://github.com/apache/syncope/tree/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/core/idrepo/logic/src/main/java/org/apache/syncope/core/logic
- https://github.com/apache/syncope/tree/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/core/idm/logic
- https://github.com/apache/syncope/tree/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/core/am/logic
- https://github.com/apache/syncope/tree/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/ext

## Open items

Exact persistence-specific manager/relationship security checks, delegation effective identity refresh, Keymaster/Actuator and WA paths, SCIM configuration, extension programmatic checks, full UI action call graph and contract sharing are not yet complete. Matrix is declaration-level baseline, not a certification of all UI permissions. R06 next; R07/R15/R18/R20 complete relevant requirements before implementation. No production code, tests or upstream writes.
