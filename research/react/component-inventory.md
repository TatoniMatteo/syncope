# R10 — Component capability inventory

Status: source tree inventory and targeted source inspection; proposed component catalog, not implementation. Baseline apache/syncope 7748a378ef0478c81cb2007ff63e8259c1a9a7eb. Core immutable; Wicket untouched; no feature removal without user approval. Existing implementation is evidence of behavior, not a component architecture to reproduce.

## Evidence and coverage

Non-truncated recursive tree, 787 Java source paths under client/ or ext/ with src/main/java and console, enduser or ui/commons package path. This includes nonvisual infrastructure, not 787 UI components. A narrower path filter (panels/widgets/form/wizard/preview/pages/markup/topology/reports/layout/wizards/tasks) identified 70 common-ui, 43 Enduser, 269 IdRepo Console, 56 IdM Console, 21 AM and 59 extension paths. Counts are heuristic, not exhaustive UI class classification. Targeted bodies inspected: AjaxTripleStateButtonPanel, AjaxGridFieldPanel, AjaxPalettePanel, BinaryFieldPanel, AjaxDateTimeFieldPanel, EncryptedFieldPanel, SyncopeFormPanel, DisplayColumnSelection, CrontabPanel, AbstractMappingPanel, TopologyNodePanel, FlowableModelerPopupPage. R03 feature inventory and R04–R09 provide cross-cutting requirements.

Pinned source directories:
- https://github.com/apache/syncope/tree/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/client/idrepo/common-ui
- https://github.com/apache/syncope/tree/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/client/idrepo/enduser
- https://github.com/apache/syncope/tree/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/client/idrepo/console
- https://github.com/apache/syncope/tree/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/client/idm/console
- https://github.com/apache/syncope/tree/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/client/am
- https://github.com/apache/syncope/tree/7748a378ef0478c81cb2007ff63e8259c1a9a7eb/ext

## R10-D01 — Component taxonomy and ownership

Use MUI directly for ordinary primitives, shared design-system compositions for recurring semantics, platform components for routing/auth/loading/extensions, feature components for domain-specific operations. Do not create a wrapper for every MUI component, reproduce Wicket class hierarchy, or build generic business CRUD before requirements. Components use typed props, composition, controlled values as appropriate, public extension contracts and file-configured theme. Enduser spacious/responsive, Console compact/desktop-first with smaller-screen usability. Shared visual tokens, not identical layouts.

| ID | Capability | Existing evidence | Proposed implementation / owner |
|---|---|---|---|
| C01 | Text/textarea/character/number input | AjaxTextFieldPanel, TextFieldPanel, AjaxNumberFieldPanel, AjaxCharacterFieldPanel | MUI TextField; shared numeric parsing/formatting semantics |
| C02 | Password/encrypted attributes | AjaxPasswordFieldPanel, PasswordPanel, EncryptedFieldPanel, SyncopePasswordStrengthConfig | MUI input adornment; explicit replace/keep/clear semantics, no plaintext secret exposure; strength feedback not Core policy guarantee |
| C03 | Single/multiple choice, remote autocomplete | AjaxDropDownChoicePanel, AjaxSearchFieldPanel, SelectOption/Renderer | MUI Select/Autocomplete; remote options bounded/cancellable; stable IDs |
| C04 | Boolean and nullable boolean | AjaxTripleStateButtonPanel, CheckBoxPanel | MUI Checkbox/Switch for binary; accessible three-state segmented radio composition for true/false/unset |
| C05 | Date/time | AjaxDateFieldPanel, AjaxDateTimeFieldPanel, DateFieldPanel | MUI X Community pickers; locale/timezone/conversion pattern, manual input support |
| C06 | Multi-value | AbstractMultiPanel, MultiFieldPanel | repeatable RHF fields, stable IDs, add/remove/order where semantics permit |
| C07 | Assignment / ordered selection | AjaxPalettePanel, NonI18nPalette, SelectableRecorder | searchable assignment component; dual list or autocomplete/chips depending size/order; preserve filter, selected items and optional ordering/move-all |
| C08 | Editable key/value grid | AjaxGridFieldPanel, AjaxGrid | MUI Table + RHF field array, inline editing, no mandatory row edit/save mode; validate key uniqueness; commit parent form |
| C09 | File and preview | BinaryFieldPanel, BinaryFieldDownload, BinaryCert/Image/PDF/TextPreviewer, DefaultPreviewer | upload/download/remove + MIME-specific preview registry; size constraints, safe preview and fallback |
| C10 | Dynamic schema/workflow forms | PlainAttrs, DerAttrs, SyncopeFormPanel, FormPropertyDefsPanel, BeanPanel, AnnotatedBeanPanel | typed field registry, shared form sections; R13 exact metadata |
| C11 | Shell and page | BaseWebPage, BasePage, BaseNoSidebarPage, BaseReauthPage, BaseExtPage | route layouts and replaceable shell slots, host security outside shell |
| C12 | Authentication | BaseLogin, BaseMfaEnroll, BaseSSOLoginFormPanel, CaptchaPanel, password-reset/reauth pages | dedicated accessible auth screens, provider registry and R04 state flow |
| C13 | Navigation | Sidebar, MultilevelPanel, AnyTypeMenuItem, tab pages | MUI navigation/list/tabs/breadcrumbs, route registry, no hardcoded Wicket structure |
| C14 | Dialog/drawer/confirmation | BaseModal, ModalPanel, TogglePanel, SubmitableModalPanel, ConfirmBehavior | MUI Dialog/Drawer, confirmation for consequential actions; page for complex editing |
| C15 | Sequential workflow | AjaxWizard, AjaxWizardBuilder, WizardModalPanel, wizard builders | MUI Stepper only when genuine dependencies; normal CRUD uses sections/direct editing |
| C16 | Feedback | NotificationPanel, ResultPanel, AbstractResultPanel, PropagationErrorPanel, ExecMessageModal | Snackbar/Alert and detailed operation result views, per-resource partial failures |
| C17 | Loading and progress | IndicatorAjax*, VeilPopupSettings, ProgressPanel/ProgressesPanel | Skeleton, inline Progress, loading button, no global HTTP blocker |
| C18 | Directory/table | DirectoryPanel, ActionDataTablePanel, AjaxDataTablePanel, AnyDirectoryPanel, all entity directories | TanStack Table + MUI; R15 shared table contract |
| C19 | Column customization | DisplayColumnSelection, *DisplayAttributesModalPanel, ConsoleProperties defaults | stable column IDs including detail/plain/derived, ordered visibility, global defaults + personal preferences |
| C20 | Row/toolbar/bulk actions | ActionPanel, ActionsPanel, ActionLinksTogglePanel, CheckGroupColumn, BatchResponseColumn | typed action registry with authorization and context; explicit bulk result handling |
| C21 | Search/filter | SearchClausePanel, SearchUtils, *SearchPanel, FIQLQueries, SaveFIQLQuery | structured FIQL AST builder + advanced raw mode and saved queries; R15 |
| C22 | Entity selection | AnySelectionDirectoryPanel, User/Group/AnyObjectSelectionDirectoryPanel, DelegationSelectionPanel | remote searchable selector or selection dialog; no unnecessary full datasets |
| C23 | Realm navigation | RealmChoicePanel, RealmDirectoryPanel, RealmSearchPanel | MUI X Tree View Community or searchable hierarchical selector; lazy load via existing APIs as supported; actual scope from R05 |
| C24 | Mapping editor | AbstractMappingPanel, ResourceMappingPanel, AttrRepoMappingPanel, AuthModuleMappingPanel, SSO/SCIM mapping panels | specialized inline table with contextual field conditions, transformers and per-row validation |
| C25 | Code/text/XML/JSON/JEXL editor | TextEditorPanel, JsonEditorPanel, XMLEditorPanel, transformer widgets | CodeMirror 6 lazy loaded; syntax support and diagnostics where available, no fake JEXL parser |
| C26 | Audit/diff | JsonDiffPanel, audit history and restoration | CodeMirror Merge or simpler semantic comparison, secret masking and explicit restore authorization |
| C27 | Schedule | CrontabPanel, StartAtTogglePanel, task/report start panels | Quartz-compatible schedule editor, presets and raw expression; no Unix-only cron library assumption |
| C28 | Topology | Topology, TabularTopology, TopologyNodePanel, TopologyWebSocketBehavior | React Flow candidate + accessible tabular view, stable entity IDs, status updates based on supported BFF APIs |
| C29 | Dashboard | BaseWidget, BaseExtWidget, ExtAlertWidget, JobWidget, NumberWidget, LoadWidget, completeness/status widgets | widget registry, MUI X Charts Community, independent data and errors; layout candidate React Grid Layout |
| C30 | Provisioning and reconciliation | StatusPanel, ConnObjectPanel, RemoteObjectPanel, LinkedAccountsStatusModalPanel, ProvisioningReportsPanel | contextual comparison/status/result components; preserve existing Core operations |
| C31 | Connector/resource configuration | ConnectorWizardBuilder, ResourceWizardBuilder, capabilities/config/mapping/provision panels | structured edit page with sections and inline mapping; conditional fields; guided flow only when needed |
| C32 | Identity editing | User/Group/AnyObjectWizardBuilder, Details/Groups/Roles/Relationships/Attrs/Management | shared dynamic form engine + entity-specific sections, not one component per old wizard step |
| C33 | Tasks/reports/commands | Task/Report/Command directories, execution details, macro task forms | reusable directory/result/schedule/form components, domain feature compositions |
| C34 | AM configuration | WAConfig, AttrRepo, AuthModule, PasswordManagement, OIDC/SAML entities, AuthProfile, AMSession | domain features using same editors/forms/table/action contracts |
| C35 | Workflow/BPMN | FlowableModelerPopupPage, BpmnProcessDirectoryPanel, UserRequestFormPanel, UserRequestFormsWidget | retain required BPMN editing capability; assess existing Flowable modeler integration first, separate license gate |
| C36 | Extension configuration | OIDC/SAML provider mappings, SCIMConf* panels | public SDK contributions, structured configuration form/mapping; no private host internals |

## R10-D02 — Targeted behavioral requirements

- Triple state is nullable boolean, not checkbox indeterminate selection. AjaxTripleStateButtonPanel hides unset when required; optional state must remain distinct from false, including serialization of empty vs string values. Use accessible radio semantics, keyboard, labels, consistent size. Do not discard existing behavior.
- AjaxGridFieldPanel currently maps add/delete/save callbacks to a Map and uses required text key/value columns. Prefer direct editing and explicit whole-form save, preserving duplicate prevention, add/remove, read-only inputs rather than plain text and equal alignment. Avoid making permanent row identity depend on editable key. Exact persistence semantics per feature.
- AjaxPalettePanel supports filtering, ordering, move-all, customizable labels and attributes; simple chips alone may not preserve large list or ordered assignment capabilities. Preserve selected options even when remote filter changes.
- BinaryFieldPanel has configured max upload size, MIME, preview, reset, download and read-only; preserve. Existing encoded string transport must be inspected per endpoint (R07/R13); avoid large unnecessary copies in browser. Allow safe local object URLs with cleanup, never render untrusted HTML/SVG inline; PDF/certificate preview needs separate safe handling, no unreviewed parser dependency.
- SyncopeFormPanel uses property writable flag; preserve readonly/workflow semantics. Dynamic schema vs workflow form adapters are distinct; common rendering not common business model.
- AbstractMappingPanel coordinates internal/external attribute, key/password, mandatory condition, purpose, item/JEXL transformers; contextual constraints must be retained, validated by Core. No blanket simplification that drops capabilities.
- DisplayColumnSelection prefixes detail:, plain:, derived:; use stable namespaced column identity, migration of stored selections where feasible.
- CrontabPanel exposes seconds, minutes, hours, day-of-month, month, day-of-week. Verify Quartz syntax including special fields, optional year and timezone behavior from actual scheduling contract before library choice.
- TopologyNodePanel distinguishes node kinds/status and keeps actual key; use stable IDs, never derive identity from lossy display label. Preserve context operations and tabular alternative. Existing WebSocket UI mechanism is not necessarily a reusable Core API; R07/R19 verify status refresh using existing endpoints.
- FlowableModelerPopupPage exists, but body/underlying asset integration not fully traced. No decision to remove modeler or substitute generic graph for BPMN semantics.

## R10-D03 — Advanced library selection

| Capability | Preferred candidate | Alternative / reason |
|---|---|---|
| Tables | TanStack Table + MUI Table | Material React Table candidate reduces work but assess MUI version coupling and extension control R15; MUI X Community not default due to Pro column drag reorder |
| Column drag/drop | dnd-kit | Provide keyboard move controls, not drag-only; exact package version/license pending |
| Virtualization | TanStack Virtual | Only when data/measurement justifies; server pagination first; accessibility/focus tradeoffs |
| Date/time | @mui/x-date-pickers Community | Choose compatible date adapter (Day.js/date-fns candidates), audit locale/timezone and serialization |
| Tree | @mui/x-tree-view Community | Avoid Pro-only drag/reorder; custom composition only if necessary |
| Charts | @mui/x-charts Community | Apache ECharts candidate if metrics need richer charts; do not install both by default |
| Topology | @xyflow/react | MIT documented, preserve node/edge semantics and keyboard/tabular alternatives |
| Editors | CodeMirror 6 | MIT documented; modular languages, merge package; Monaco alternative heavier, not default |
| Dashboard arrangement | react-grid-layout | candidate only, verify maintained API, keyboard accessible alternative, responsive constraints; R18 |
| BPMN | existing Flowable modeler integration | bpmn-js specific license watermark restriction; hold until ASF compatibility established, no unapproved new dependency |

Verified official documentation: MUI Community MIT vs commercial Pro/Premium and Pro column drag reorder https://mui.com/x/introduction/licensing/ and https://mui.com/x/react-data-grid/column-ordering/ ; TanStack Table ordering and DnD https://tanstack.com/table/v8/docs/guide/column-ordering and virtualization https://tanstack.com/table/latest/docs/framework/react/guide/virtualization ; React Flow MIT https://reactflow.dev/ ; CodeMirror MIT https://codemirror.net/ and https://github.com/codemirror/merge ; BPMN-specific license https://github.com/bpmn-io/bpmn-js/blob/develop/LICENSE . Other candidates' exact licenses, versions and peer compatibility not verified here. R01 audit mandatory for all shipped artifacts, no Pro/Premium or commercial dependency. Do not copy restricted examples or remove required watermark. No package approved for distribution yet.

## R10-D04 — Design system and showcase backlog

Foundation stories cover shared states: default, hover, focus visible, disabled, readonly, required/optional, validation, loading, empty, long text, keyboard, high contrast, light/dark, locale and responsive density. Uniform height, borders, typography, spacing, helper text, icons and focus treatment across TextField, select, date/time, number steppers, password eye and search. Preserve triple-state functionality and consistent visual size. Readonly fields remain recognizable as fields with selectable values and no edit affordance, not disabled low contrast or unrelated plain labels. Avoid mandatory animation, use reduced-motion setting.
Priority A (Enduser foundation): C01–C12, C14–C17, C22, C32; C35 requests and C34 self auth profile for optional modules. Priority B (Console foundation): C18–C29, C30–C34, C36. Build only required shared components for first vertical slice; refine from actual feature use. R11 visual tokens and Storybook structure, R12 shell, R13 forms, R14 interactions, R15 tables/search, R16 accessibility, R17 motion/loading, R18 dashboard, R19 performance.

## Open items and acceptance

Inventory is capability-level, not a body-by-body audit of 787 files; R03 feature IDs and R05 authorization matrix remain source of parity requirements. Every implementation spec maps applicable components and existing API operations; investigate untraced behavior before coding. No removal or functionality reduction without prior approval. Exact component APIs, dependency versions, license verification, BPMN integration, Quartz grammar, binary previews, topology refresh, performance and accessibility verification pending. No new automated tests until final phase per user direction; no builds or tests executed. All documentation writes to fork. R11 next.
