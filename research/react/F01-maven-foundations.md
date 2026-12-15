# F01 — Maven foundations: implementation report

Status: initial Maven foundation committed; verification and deployment selection incomplete.
Implementation branch: syncope-5-react. Baseline: 7748a378ef0478c81cb2007ff63e8259c1a9a7eb.
The two original F01 implementation commits have been consolidated into this single F01 commit, following the consolidated study/F00 commit. The Maven source blobs are unchanged.

## Changes
- client/idrepo/enduser-react/pom.xml: standalone Maven JAR coordinate org.apache.syncope.client.idrepo:syncope-client-idrepo-enduser-react, inherits existing parent and dependency management; uses existing IdRepo client lib, Spring Boot web/security/log4j2; separate Enforcer execution rejects direct and transitive Wicket/common-ui/legacy frontend dependencies. No Java entrypoint or JS sources yet.
- client/idrepo/pom.xml: opt-in enduser-react reactor profile; original module list untouched. No root dependency version changes or new JavaScript toolchain.
- No speculative empty react-common module; extract real shared functionality when needed.

## Selection and packaging boundary
The new profile selects inclusion in the source reactor, not a deployed frontend switch. Existing generated Enduser POM depends on AM Enduser, with Wicket-specific standalone main class and all-profile extensions. Do not expose a consumer profile that claims to replace that dependency until corresponding React application, entrypoint, and module adapters exist. Keep generated archetype untouched for now. Consumer dependency/profile selection and enforcement on the final deployable classpath are still required; an enforcer rule in a library POM does not constrain unrelated downstream consumer dependencies. WAR/standalone/Docker/FIT integration and runtime extension JAR composition remain open. No Core/Wicket changes.

## Verification
Remote files read back; reviewed parent profile and module direct dependencies; baseline and branch blob SHAs match for existing IdRepo Enduser POM and generated archetype Enduser POM. Maven Enforcer rule syntax checked against official documentation: https://maven.apache.org/components/enforcer/enforcer-rules/bannedDependencies.html .
Build NOT RUN: available environment lacks mvn, has Java 21 (baseline targets Java 25 and requires Maven >=3.9.5), and direct GitHub DNS access failed. No tests or runtime checks. No claim that transitive isolation or effective POM is proven.
Suggested local check from root with JDK 25 and Maven >=3.9.5:
    mvn -Penduser-react -pl client/idrepo/enduser-react -am -DskipTests -DskipITs package
Review resolved dependency tree and inherited legal checks before accepting F01. Do not bypass Enforcer or lower JDK requirement to make the check pass.

## Remaining
F01 code foundation ready for review, build proof blocked. F02 depends on confirmation of Maven foundation and will add actual frontend workspace/application bootstrapping with no authenticated business endpoints yet. Exact frontend versions and license audit remain open. No new automated tests until final phase. No upstream writes.
