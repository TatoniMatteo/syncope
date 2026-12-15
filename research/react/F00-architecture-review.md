# F00 — Architecture review: confirmed decisions

Date: 2026-12-15. User confirmation recorded in the project conversation.
Implementation repository: TatoniMatteo/syncope only. The project uses one branch: syncope-5-react.
Implementation branch: syncope-5-react, created from apache/syncope baseline 7748a378ef0478c81cb2007ff63e8259c1a9a7eb (5.0.0-SNAPSHOT). The later user instruction consolidates the former research branch into one documentation-only commit preceding implementation commits.

| Decision | Confirmed choice | Consequence |
|---|---|---|
| F00-D01 / A12 | Local browser preferences | Versioned non-sensitive preferences, scoped to deployment/app/domain/identity; no new server persistence or cross-device synchronization. Administrative defaults remain separate, using supported existing APIs or deployment configuration. |
| F00-D02 / A08 | Runtime extensions, including Maven JAR distribution | Runtime composition is a target requirement, not merely an optional future enhancement. Preserve extensibility without rebuilding the host for every customer module; exact discovery, dependency sharing, packaging and CSP mechanism remains a proof gate. Build-time registry may be an intermediate foundation, not a substitute for the final requirement. |
| F00-D03 / A06 | Maven dependency/profile frontend selection | Wicket remains default; opt-in React artifacts, independently selectable for Enduser and Console. Do not require runtime properties to switch bundled competing frontends. |
| F00-D04 / A18 | syncope-5-react implementation branch | One project branch; one consolidated study/F00 commit followed by implementation commits; all writes on personal fork, never apache/syncope. |
| F00-D05 / A16 | Build, lint and type checking permitted | Compilation/build and static checks allowed; no new automated tests and no test execution in implementation rounds. Use appropriate skip flags and report actual commands/outcomes. Runtime PoCs and manual execution remain subject to separate agreement. Final validation remains deferred. |

These choices supersede conflicting provisional text in R08/R16/R21 and supplement ADRs.md. The other confirmed constraints in PROJECT.md remain unchanged. Other technical recommendations in ADRs.md are not silently promoted to explicit user approvals.

## Remaining gates and sequencing

F01: inspect exact Maven reactor, artifact dependencies, opt-in selection and license inventory; propose minimal additive changes, preserving Wicket default.
F02: select mutually compatible pinned frontend dependencies and verify build/toolchain.
F03–F05: exact OpenAPI and security/session/entitlement contracts.
F06: theme implementation and visual review.
F07: Maven JAR runtime extension composition proof (separate approval for runtime experiments).
C08: aggregate metrics authorization and dashboard administration placement.
V01–V06: final validation, including test framework selection.

F00 records the five user choices and branch creation. Dependency versions and precise technical proofs remain open at their assigned rounds. No production code, build, lint or test executed in F00.
