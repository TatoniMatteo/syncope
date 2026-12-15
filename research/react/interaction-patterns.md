# R14 — Interaction patterns

Status: source-backed UX proposal, not implementation or visual approval. Baseline apache/syncope 7748a378ef0478c81cb2007ff63e8259c1a9a7eb. Core immutable, Wicket untouched/default, React alternative. Preserve capabilities and business semantics; never remove a feature without prior user approval. R03 feature inventory, R05 authorization, R07 API contracts, R10 components, R11 design system, R12 shell, R13 forms govern scope.

## Evidence

Targeted source inspection at pinned revision:
- client/idrepo/console/.../wizards/any/UserWizardBuilder.java onApplyInternal: create, AnyOperations.diff, empty update detection, ETag update.
- GroupWizardBuilder.java: diff plus type extension comparison, create/update.
- client/idrepo/enduser/.../panels/UserFormPanel.java: diff/no-op/ETag self update.
- client/idm/console/.../wizards/resources/ConnectorWizardBuilder.java: details, configuration, capabilities; create/update.
- ResourceWizardBuilder.java: details, connector configuration, capabilities, security; connector change affects config/check; create/update.
- client/idm/console/.../wizards/CSVPullWizardBuilder.java: details/upload and CSV config, column/key/ignore selection, pull task parameters.
- client/idm/console/.../wizards/any/MergeLinkedAccountsWizardBuilder.java: search, resource selection, review, batch delete/update; do not assume transactional atomicity.
- client/idrepo/console/.../tasks/MacroTaskExecWizardBuilder.java: optional form property step and start-at/dry-run.
- UserDirectoryPanel.java: edit, must-change-password, password management, reset request, dismiss MFA, propagation/notification tasks, audit history/restoration; batch actions include must-change-password/delete/suspend/reactivate. Actual operation-level prerequisites R05/R07.
- BatchModal.java and ActionPanel.java: result view and entitlement-based action visibility.
Source roots: https://github.com/apache/syncope/tree/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/client/idrepo/console/src/main/java/org/apache/syncope/client/console ; https://github.com/apache/syncope/tree/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/client/idm/console/src/main/java/org/apache/syncope/client/console .
Not an exhaustive wizard/action call graph; inspect remaining feature-specific semantics before implementation.

## R14-D01 — Choose interaction by task, not legacy component

| Pattern | When to use | Examples |
|---|---|---|
| Dedicated detail/edit page | Complex entity, multiple related sections, deep linking | user/group/any object, resource, connector, policies |
| Drawer | Bounded contextual edit while retaining list | simple properties, short action forms |
| Inline draft editing | Repeated small structured values | attributes, key-value maps, resource mappings |
| Dialog | Short focused decision or confirmation | deletion, reset, suspend, small selection |
| Stepper | Real sequential data dependency or irreversible review | CSV import, linked-account merge, MFA enrollment |
| Independent result/progress view | External or long-running operations, partial outcomes | provisioning, batch, task execution |

Avoid nested dialogs, wizard for every CRUD, forced edit mode per row and gratuitous confirmation for reversible local changes. Keep feature-specific workflow semantics, not old Wicket step count. Drawer can expand to full-screen on narrow viewport; complex editing uses page by default. Edit vs read route can share composition but permissions distinct; read-only fields remain field-like and accessible, not disabled low contrast or unrelated text. UI must preserve every existing action/section; grouping or moving action is not deletion. MUI Dialog/Drawer/Stepper official references: https://mui.com/material-ui/react-dialog/ ; https://mui.com/material-ui/react-drawer/ ; https://mui.com/material-ui/react-stepper/ .

## R14-D02 — Entity editing and navigation

Proposed identity detail page: heading with identity, realm and status; primary Edit/Save where authorized; context menu for operational actions. Sections Overview/Details, Attributes (own/aux/membership/relationship, R13), Memberships and Roles as appropriate, Relationships, Resources/Linked accounts when installed, Security, History/Operations according to authorization and feature availability. Section placement illustrative; do not load hidden tabs or call unauthorized endpoints. Prefer side section navigation or tabs for complex forms with stable IDs/deep links; direct navigation to section when safe. One logical form draft for related edits, common validation/save/cancel, explicit independent security/operational commands where Core semantics require them. No forced sequence across independent sections. Inline editors stage local changes; key/value and mapping edits use stable row IDs and parent save, not per-row network requests. Validate dependent fields and preserve omitted fields, ETag, no-op behavior, provisioning outcomes R13/R07. No silent loss of changes if metadata reloads. Prompt for unsaved navigation when dirty; browser history/return to directory preserves page/sort/filter/realm and selected row where safe. Route state in URL only non-sensitive values; ephemeral state for sensitive searches. New entity creation uses same renderer/section model with create-specific defaults and required fields. Do not equate create and update contracts.

Connector/resource editing: choose connector/bundle before dependent configuration; update affected sections when selection changes, reset incompatible fields only with explicit explanation and confirmation if dirty. Check connection is a separate authorized operation, with progress and outcome; do not imply successful connection guarantees save/provisioning. Capabilities, mapping and security sections remain available. Existing dependencies may justify guided creation but ordinary edit can be direct; verify Core API constraints and each configuration mode. Template forms remain distinct expression-aware adapter.

## R14-D03 — Guided workflows retained

CSV import: upload/configure delimiter/format -> inspect actual columns, choose key and ignored columns -> configure matching/unmatching/remediation/actions/correlation -> review and run using existing Core operation. Only show supported preview from parsed file/available API; don't invent dry-run or transaction guarantee. CSV push equivalent to inspect actual source contract. Bound file size and preview data, safe cancellation before submission, no misleading cancellation once Core accepted execution.

Linked-account merge: choose identities -> choose resources/accounts and conflicting values -> review consequences (including potential delete/update) -> explicit submit -> per-operation outcome. Preserve existing Core batch sequence and ETag/authorization; verify dependency and partial failure handling. No automatic retry or rollback claim. Sensitive values masked. MFA/security enrollment remains guided per R04. Macro execution: optional dynamic form plus schedule/dry-run in one short dialog or page if independent; use steps only if form dependencies warrant. Scheduled task/report execution supports existing start-at and dry-run where actually available, not invented options. Distinguish submitting job vs actual completion.

## R14-D04 — Action system

Reuse R05 operation registry. Stable action IDs, translation, placement (primary/toolbar/row/bulk/context), icon, required entitlement expression, scope/context, availability predicate, confirmation semantics, handler and result contract. Extend through public SDK. No redundant authorization strings in menu and handler; UI guards before data fetch, BFF/Core enforce. Unauthorized actions hidden; authorized but temporarily unavailable actions disabled with explanatory text (accessible even when tooltip unavailable). Unknown authorization handled conservatively. Row scope uses actual entity metadata; selection actions evaluate all selected rows; no hidden partial application. Common operations use recognizable text/icon, secondary actions in accessible overflow menu, not a row of unlabeled icons. Preserve all UserDirectoryPanel actions enumerated above. Grouping by purpose (edit/security/provisioning/history/destructive) proposed, not new entitlement groups. Destructive action confirmation names target, scope, consequence and selected count; typed confirmation only unusually high impact, not all deletes. No modal stack for trivial operations. Explicit user intent before any external side effect; local draft operations may offer undo, no pretend undo for irreversible Core mutation.

## R14-D05 — Bulk and async operations

Selection per list query and actual keys, clear or reconcile when filters/domain/realm change; distinguish selected current page from all matching. All-matching action only if supported safely by existing API or explicitly bounded enumerated selection; never silently perform unbounded search/operation. Show count, scope, action, authorized eligibility and excluded items, confirmation when warranted. If partial eligible selection, user explicitly chooses authorized subset; server rechecks. Batch result per item and per-resource where provided; completed/failed/pending/unknown separately. No success before Core acknowledges, no assume transaction, no automatic mutation retry. Existing batch monitor adapted server-side (R07), bounded polling while active, cancellation of observation not operation. If backend supports cancel, show explicit authorized cancel operation only. Preserve results on page while navigating within feature where feasible, no sensitive local persistence. Long-running operation does not block unrelated application tasks. Error summary and details with safe correlation ID; retry failed items only when safe explicit user action and actual operation semantics permit. Export result only if authorized and useful, no new Core APIs assumed.

## R14-D06 — Productivity and contextual navigation

Candidate features: preserve list state on return; stable deep links to entities/sections; contextual breadcrumbs; clear search and filter controls; saved FIQL queries using existing services; keyboard access to menus/actions; copy identifiers where allowed; consistent row/toolbar action placement; meaningful empty/error states with permitted next action. Global command palette/search is optional candidate, not required foundation: global search only across available authorized operations/data, no broad expensive multi-endpoint query at login, no leakage of unauthorized entity existence; assess benefit/cost R15/R19. Do not introduce shortcut conflicts with browser/assistive technology; shortcuts optional/discoverable. Personal defaults vs administrative enforced layout per R16; theme file only. Keep Enduser overview/profile/security/request tasks straightforward, responsive and not Console-style administrative tables by default. Console desktop-first compact with keyboard/touch access.

## R14-D07 — Feedback and errors

Immediate local pending state, disable only conflicting submission, keep other controls usable. Success notification for simple operations; persistent inline errors and result panel for consequential/partial failures. Use Core's actual status/propagation/ETag semantics; preserve dirty draft on validation/conflict, offer reload/compare not blind overwrite. On 403 show safe denied state and refresh entitlement metadata when appropriate; no logout generic403. Confirmation wording describes action not implementation (avoid Java exceptions). Accessible focus management: focus initial meaningful input in dialog/drawer, trap/restore focus correctly, focus error summary/field on failed submit, announce async status without constant live-region chatter. Reduced motion and stable layouts per R11/R17. No global veil or page-wide blocking for local operations.

## Acceptance and open items

- Ordinary CRUD no mandatory wizard, no nested modal chain or row edit toggles for local draft; all existing fields and actions remain available.
- Complex forms preserve draft, dependent configuration, ETag, no-op and scoped attribute behavior; direct links and return state work.
- CSV import and merge retain necessary sequence and review; no unsupported cancel/rollback/dry-run promises.
- Action registry uses actual entitlements/scopes; bulk selection explicit, per-item results and independent loading.
- Enduser responsive, Console compact, accessibility and keyboard considered; exact IA, action grouping, step boundaries and component placement provisional, refine per feature.
- Full operation call graphs, CSV/BPMN and merge edge cases, exact batch monitoring, feature-specific UX and final usability validation pending. No new automated tests until final phase; targeted feasibility checks require agreement. No implementation/build/test performed. All writes only to fork. R15 data tables next.
