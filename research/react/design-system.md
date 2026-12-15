# R11 — MUI design system

Status: proposed visual and component specification, not implemented or validated. Baseline apache/syncope 7748a378ef0478c81cb2007ff63e8259c1a9a7eb. R10 capability inventory and confirmed PROJECT.md decisions govern scope. Core immutable, Wicket untouched, React native redesign. Enduser spacious and responsive; Console compact and desktop-first. Theme and branding configured through files only. User can choose light/dark/system within configured theme. No functionality removed without prior approval.

## R11-D01 — MUI as single visual foundation

Use MUI Material, MUI System, MUI icons and selected community MUI X packages. No Bootstrap, Tailwind or additional competing design system. Use createTheme/ThemeProvider, CssBaseline and color schemes/CSS variables where compatible with pinned MUI version. Central component defaultProps, styleOverrides and variants; TypeScript augmentation for Syncope tokens. Use sx for local layout referencing theme tokens; styled for reusable compositions, not arbitrary local palettes, spacing or control sizing. Do not prohibit feature-specific layout; avoid indiscriminate global CSS or styling internal generated class names. Use public MUI slots and documented state classes. No wrapper for every primitive: expose compositions only for repeated semantics and accessibility (nullable boolean, multivalue, key/value, field renderer, page state). Extension SDK uses same theme and documented tokens, not private app CSS. Shell/page replacement supported under R06 invariants.

Official documentation consulted:
- https://mui.com/material-ui/customization/theming/
- https://mui.com/material-ui/customization/theme-components/
- https://mui.com/material-ui/customization/css-theme-variables/configuration/
- https://mui.com/material-ui/customization/how-to-customize/
- https://mui.com/x/react-date-pickers/custom-components/
- https://mui.com/x/react-date-pickers/adapters-locale/
- https://storybook.js.org/docs/essentials
- https://storybook.js.org/docs/essentials/viewport
- https://www.w3.org/TR/WCAG22/

## R11-D02 — Visual identity and semantic tokens

Confirmed default seed colors from pinned source:
- Console #28A745: client/idrepo/console/src/main/resources/META-INF/resources/css/syncopeConsole.scss line 21, $syncope_default_green; common-ui _theme.scss lines 60,111.
- Enduser #DC3545: client/idrepo/enduser/src/main/resources/org/apache/syncope/client/enduser/assets/css/syncopeEnduser.scss line 25, $palette_base.
Same design system and visual language, distinct app brand color. The previous fixed blue palette is superseded.

Default palette generation uses one required primary seed and at most one optional secondary seed. One seed derives primary, secondary, supporting tonal palettes and neutral surfaces automatically; two seeds use the second as secondary palette source. Generate complete light and dark schemes deterministically from same seed(s), including foreground/on-colors, background/surface, borders, hover/selected/focus and component state colors. Semantic error/warning/success/info retain their distinct meanings even when brand primary is red or green; use accessible role-specific color derivation and labels/icons, not hue alone. A seed is a source color, not a requirement to use exact seed hex as every primary role: tonal adjustment for contrast and mode is expected. No hardcoded blue default.

Preferred candidate @material/material-color-utilities (Apache-2.0 repository license, exact package audit pending) with HCT tonal palettes and Material scheme generation; override secondary tonal palette from optional second HCT seed, then map semantic roles into MUI colorSchemes via a small deterministic adapter. MUI augmentColor alone generates shades of individual palette colors, not a complete coherent light/dark scheme. Compare tonal/fidelity scheme options visually, verify exact installed TypeScript API and license; do not implement own color science. References https://github.com/material-foundation/material-color-utilities ; https://github.com/material-foundation/material-color-utilities/blob/main/dev_guide/creating_color_scheme.md ; https://mui.com/material-ui/customization/palette/ .
Full custom palette mode is also supported, requiring explicit complete light and dark role sets under documented Syncope schema. No requirement to provide seeds in custom mode. Validate required roles and contrast; no silent mixing with generated palette when custom definition incomplete. Both modes must always support light, dark and system preference. Generated mode is default; no theme editing UI. 
Use explicit on-color/contrast text and semantic foreground/background pairs, not all palette values interchangeably. Divider is decorative and not sufficient for essential control boundary. Verify actual foreground/background, hover, focus, selection, disabled and error combinations in both schemes and custom themes; WCAG 2.2 AA target (normal text 4.5:1, large text 3:1, essential nontext UI 3:1 where applicable). Never use color alone for meaning. Default system font stack, no required remote font/CDN; typography 14px body baseline, 16px prominent body/mobile form controls, 12px supporting metadata sparingly, heading hierarchy 20/24/32px candidate. Use rem and respect browser zoom. Numeric tables tabular figures where appropriate. Spacing base 4 CSS px; scale 4,8,12,16,24,32,48,64. MUI spacing configured consistently, document mapping to sx multipliers; avoid magic numbers. Radius 8px common controls/cards, 12px larger surfaces candidate; modest elevations only for overlays/raised surfaces. Responsive breakpoints initially MUI defaults, validated against actual content not device labels. No default ornamental gradients, heavy shadows or animation.

Density tokens:
| Token | Enduser comfortable | Console compact |
|---|---:|---:|
| single-line input target height | 48 | 40 |
| standard button min height | 40 | 36 |
| table row min height | 48 | 40 |
| field gap | 16 | 12 |
| card padding | 24 | 16 |
| icon visual size | 20 | 20 |

CSS px are reference sizes, not fixed clipping heights; allow wrapping, text scaling and helper text. Touch layouts enlarge targets (prefer 44–48px where practicable); WCAG 2.2 AA 24px minimum target rule with applicable exceptions. Compact table rows can expand for complex content. Shared tokens for control height, icon, gap, focus outline (candidate 2px visible with offset), border, states. Density is app default, configurable via deployment file; personal density preference not assumed until R16. Motion/loading tokens R17. Dark mode does not imply inverted image/logo; provide optional distinct approved assets.

## R11-D03 — File-based theme and branding contract

Candidate versioned JSON configuration, separate from secrets and Wicket settings. Example: schemaVersion:1, branding:{applicationName,logo,logoDark,favicon}, theme:{defaultMode:"system",palette:{mode:"generated",primarySeed:"#28A745",secondarySeed:optional},typography:{fontFamily:"system"},shape:{borderRadius:8},density:{enduser:"comfortable",console:"compact"}}. Enduser defaults to #DC3545 instead. Custom alternative palette:{mode:"custom",light:{complete documented roles},dark:{complete documented roles}}; discriminated schema rejects mixed modes and more than two seeds. Generated palettes are computed once per resolved configuration, cached/memoized; switching mode selects an existing scheme, not regenerating on every render. Exact filename/location/profile integration R08/R12; external deployment file or packaged defaults, no admin UI editing theme. Safe partial overrides merge into built-in defaults with explicit precedence (built-in < deployment theme file < permitted app-specific file override). User mode only selects supported scheme, never overrides configured tokens. Validate schema version, known keys, color syntax, bounded numeric values and allowed font/asset references; report invalid configuration with precise key, do not silently substitute arbitrary values. Invalid explicit theme should fail configuration validation rather than render inaccessible/broken app; optional missing file uses defaults. Contrast validator for defined token pairs is candidate; manual review required for arbitrary overrides and actual rendered combinations. No arbitrary JS, CSS expressions or remote assets from config. SVG/assets validated and safely served same origin, avoid inline untrusted markup. Only public resolved theme/branding data exposed in bootstrap; no credentials/config dump. Startup/redeploy load sufficient, no hot reload commitment. React developer may implement advanced customization in extension code, still uses SDK/theme conventions. MUI internal ThemeOptions is not stable public file schema: adapter translates Syncope tokens, preserves defaultProps/styleOverrides and MUI version isolation. Theme CSS variables and mode initialization prevent unnecessary flicker; verify CSP-compatible style injection/nonce and prepaint initialization under R04/R08. No global mutable theme object or rebuilding theme on each render.

## R11-D04 — Unified field contract

All single-line inputs in same density share visible field height, outline/radius, font, baseline, label placement, helper text rhythm and adornment size; helper/error text extends layout below, not included in control height. MUI outlined variant candidate default. Use real labels and stable IDs, accessible name/description, required marker and localized text, never placeholder as sole label. Consistent optional indication, focus-visible ring and invalid state. Preserve entered values on error; errors associated with field and summarized where useful. Avoid layout shifts where practical; do not reserve excessive empty helper text everywhere.

| State | Behavior |
|---|---|
| default | clear outline, readable value/label |
| hover | subtle border change, no layout change |
| focus | visible high contrast ring, keyboard focus not obscured |
| required | semantic required/aria-required, localized marker and validation |
| invalid | error border + text/icon, aria-invalid and describedby |
| readonly | recognizable input, normal readable contrast, selectable/copyable where safe; no editing affordance |
| disabled | unavailable control, separate semantics and styling; reason explained where useful |
| loading | local progress, preserve value when safe, prevent conflicting interaction only |
| empty/unset | explicit placeholder or unset state without conflating false/zero/empty |
| sensitive | masked by default, show only when authorized and appropriate; no secret persistence |

Readonly is not disabled; native readOnly when available. For select/picker/complex widgets without reliable readOnly semantics, render equivalent readonly field presentation with correct accessible name and no open/change affordance, not an interactive fake or bare text. Never expose existing secret value just because field is readonly. Readonly and disabled are UI states not authorization boundaries. Use shared field layout/adornment primitives only where needed.

Text, multiline, number, password, select, autocomplete, date/time, nullable boolean, multivalue, assignment, key/value and binary stories required. Numeric input preserves intermediate editing text, locale decimal rules and actual precision; don't coerce empty to zero or accidentally lose Java long/decimal precision. Prefer native supported input behaviors or accessible explicit increment/decrement only where needed; align arrow icons and hit targets with date/time picker, password visibility, clear and search. Date/time picker uses MUI X community, public slots/slotProps and theme overrides for its actual accessible field DOM; don't disable accessible DOM for cosmetic uniformity. Manual keyboard input, locale and conversion/timezone semantics R13/R16. Password visibility toggle labeled and keyboard accessible; readonly secrets masked. Triple state radio group/segmented control preserves true/false/unset, required hides/disallows unset as existing semantics; distinguish indeterminate selection from nullable boolean. Accessible label/selection not color-only. Preserve existing behavior rather than copy appearance. Multivalue stable row keys, add/remove and reorder only where semantics support. Key/value grid edits directly, readonly cells look like fields, equal aligned widths; explicit whole-form save, duplicate keys validation and no gratuitous row edit toggles. Assignment selector retains filtered selections/order/move-all capabilities as required. Upload/download/preview controls share action patterns, keyboard, errors and MIME safety R10/R13.

## R11-D05 — Interaction and component appearance

Buttons: one primary action per logical action group when sensible; secondary outlined, tertiary text; destructive actions explicitly labeled and confirmed proportionate to impact. Icon-only controls have accessible names and tooltips, no reliance on tooltip alone for touch. Consistent icon family (MUI icons candidate, license audit) and size, no mixed visual styles. Cards for meaningful grouping rather than every section; page sections use spacing and typography. Tables use semantic headers, consistent row density, restrained separators, selection and focus distinct from hover, row action menu with keyboard access. Details R15. Dialog sizes content-driven, focus management and return focus; drawers for quick edits, full page for complex form. Chips/status labels include text and optional icon, semantic colors. Alerts inline for persistent issues, Snackbar for transient feedback; errors not exclusively transient. Loading local and skeleton matched to final layout, R17. No mandatory continuous decorative motion. Empty states explain context and next permitted action; no unauthorized CTA.

## R11-D06 — Storybook as design system reference

Use Storybook React/Vite integration, real ThemeProvider/CssBaseline, i18n and date localization decorators, fake data and mocked host services, no live Core or credentials. Public stories grouped:
- Foundations: colors, typography, spacing, icons, elevation, density, light/dark.
- Inputs: text, number, password, select/autocomplete, date/time, boolean/triple-state, multivalue, key/value, binary.
- Compositions: assignment, dynamic field, form sections, entity picker, validation.
- Navigation/layout: page header, shell slots, tabs, breadcrumbs, responsive examples.
- Feedback: skeleton, progress, notifications, errors, empty, provisioning results.
- Data display: table, row actions, filters, status, trees, charts when implemented.
- Extensions: example custom renderer/widget/page using public SDK/theme.

Controls for props, viewport toolbar, mode/density/locale toggles and state matrix stories. Compare components side-by-side at equal density, not only isolated examples; long translations, zoom, keyboard focus, readonly, disabled, validation, loading, RTL where applicable and custom theme fixture. Use fixture data only; no secrets or network required. Storybook is component documentation and visual review tool, not a new test suite at this stage. User requests all new automated tests at final project phase, preferably Java Selenium/Playwright for browser tests; no new tests now. Plan accessibility and visual regression verification at final phase, no claims of WCAG conformance before validation. Existing tests unchanged. Storybook development artifact not shipped in production app by default; license inventory distinguishes tooling from shipped assets.

## Implementation acceptance and open items

- One theme source, no per-feature hardcoded colors or inconsistent field heights; valid overrides propagate to built-in and extension components.
- Theme file config only, default one seed, optional second seed and complete custom light/dark palettes; both schemes always available, user mode selection, no theme admin editor. Shared design system, Console green and Enduser red defaults, density differs.
- Readonly input semantics and triple-state preserved; date/time/number/password adornments consistent.
- Accessible labels, focus, errors, target size and contrast, responsive layout and zoom without clipping; actual verification final phase.
- Showcase covers shared states using actual components. No need to fork to theme or replace supported compositions.
- Exact generated role mapping, scheme variant, typography/spacing/density values, MUI versions, picker adapter, icon set, configuration filename/schema and CSP initialization remain provisional. Validate visually and technically before freezing. No source implementation, build, automated tests or mockup generation in this round. R12 shared application shell next.
