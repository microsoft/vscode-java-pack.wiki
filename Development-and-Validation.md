# Development and Validation

## Java Pack: localization validation

At full merged/source-tip commit `1898fa28d4cf1e1f364a879af206d7ce84b0817a`, `npm run l10n:check` validates that every pack-owned manifest UI field is externalized, shipped manifest/runtime locale sets and keys match, translated placeholders/links/icons/Markdown invariants are preserved, and a temporary extraction exactly matches the committed runtime catalog without rewriting it. `npm test` uses `node --test`; localization regressions cover English fallback, malformed/hostile bootstrap data, trusted reorderable rich text, untranslated functional values, translated action identity, and current-language webview restoration. These are configured executable checks, not an independently observed post-merge pass.

For installed-package UI validation, top-level `test-plans/localization-en.yaml` and `test-plans/localization-zh-cn.yaml` request native `en` and `zh-cn`, share isolated `test-plans/config/localization.json`, and exercise the seven currently routable pages, setting effects, and Help Center reload/restoration. The Chinese plan installs the Simplified Chinese language pack. The E2E workflow discovers these plans in its existing Windows/Linux/macOS matrix, resolves `@vscjava/vscode-autotest@latest` once per workflow run, and installs that exact discovered version in test and aggregate jobs. Only the two macOS locale cases set `TMPDIR` to the job-owned `RUNNER_TEMP` to keep VS Code's isolated-profile IPC socket path short. Test failures retain a nonzero exit; these source settings do not prove a particular run passed.

Contributor workflow and remaining boundaries are documented in [`docs/localization.md`](https://github.com/microsoft/vscode-java-pack/blob/1898fa28d4cf1e1f364a879af206d7ce84b0817a/docs/localization.md): run `npm run l10n:export` after message changes, translate every manifest/runtime key while preserving invariants, then run `npm run l10n:check`, `npm test`, `npm run build`, package a VSIX, audit its catalogs/eight browser assets, and test English, the target locale, and unsupported-locale fallback. Independent Chinese review and genuine installed unsupported-locale, legacy Runtime restoration, and VS Code 1.74 behavior remain unverified release gates.

Sources: `microsoft/vscode-java-pack`, [`scripts/check-localization.js`](https://github.com/microsoft/vscode-java-pack/blob/1898fa28d4cf1e1f364a879af206d7ce84b0817a/scripts/check-localization.js), `checkManifest`, `checkRuntime`, `checkCatalog`, and `checkExtraction`; [`tests/localization.test.js`](https://github.com/microsoft/vscode-java-pack/blob/1898fa28d4cf1e1f364a879af206d7ce84b0817a/tests/localization.test.js); [`tests/webview-localization.test.js`](https://github.com/microsoft/vscode-java-pack/blob/1898fa28d4cf1e1f364a879af206d7ce84b0817a/tests/webview-localization.test.js); [`.github/workflows/e2e-autotest.yml`](https://github.com/microsoft/vscode-java-pack/blob/1898fa28d4cf1e1f364a879af206d7ce84b0817a/.github/workflows/e2e-autotest.yml), `jobs.discover`, `jobs.e2e-test`, and `jobs.analyze`; full merged/source-tip commit `1898fa28d4cf1e1f364a879af206d7ce84b0817a`, [PR #1791](https://github.com/microsoft/vscode-java-pack/pull/1791), source identity `microsoft/vscode-java-pack#1791:1898fa28d4cf1e1f364a879af206d7ce84b0817a`.

## Java Pack: SDL source-analysis registry isolation

At full merged/source-tip commit `caf653f51598762e9dd3d0878a38fd1c2a587671`, the Java Pack CI, nightly, and release-candidate Azure Pipeline definitions set `extends.parameters.sdl.sourceAnalysisVariablesToReset` to `npm_config_registry`. The global `/.azure-pipelines/npm-cfs-variables.yml@self` import and Build-stage `/.azure-pipelines/npm-cfs.yml@self` use remain configured, so the reset is scoped to SDL source analysis rather than removing the repository's CFS-backed npm setup from build jobs.

The complete three-file PR inventory matched the PR's changed-file count. Full-file comparisons against parent `e9526f180260a4f9ed682c34953af35c66ca6937` show that each pipeline only adds this SDL reset configuration; existing pools, stages, Node versions, build/package/signing steps, and triggers remain unchanged. This documents source configuration, not an independently observed pipeline run, Guardian/feed authentication result, release, or deployment.

Sources: `microsoft/vscode-java-pack`, [`.azure-pipelines/ci.yml`](https://github.com/microsoft/vscode-java-pack/blob/caf653f51598762e9dd3d0878a38fd1c2a587671/.azure-pipelines/ci.yml), [`.azure-pipelines/nightly.yml`](https://github.com/microsoft/vscode-java-pack/blob/caf653f51598762e9dd3d0878a38fd1c2a587671/.azure-pipelines/nightly.yml), and [`.azure-pipelines/rc.yml`](https://github.com/microsoft/vscode-java-pack/blob/caf653f51598762e9dd3d0878a38fd1c2a587671/.azure-pipelines/rc.yml); [PR #1789](https://github.com/microsoft/vscode-java-pack/pull/1789), source identity `microsoft/vscode-java-pack#1789:caf653f51598762e9dd3d0878a38fd1c2a587671`.

## Java Debugger Extension: SDL source-analysis registry isolation

At full merged/source-tip commit `e0a2b4042adc5dcb156d9ca3a57153bbc9723fde`, the Java Debugger Extension CI, nightly, and release-candidate Azure Pipeline definitions set `extends.parameters.sdl.sourceAnalysisVariablesToReset` to `npm_config_registry`. The global `/.azure-pipelines/npm-cfs-variables.yml@self` import and Build-stage `/.azure-pipelines/npm-cfs.yml@self` uses remain configured, so the reset is scoped to injected SDL source analysis rather than removing the repository's CFS-backed npm setup from build jobs. CI also retains its existing SDL source-analysis pool.

The complete three-file PR inventory matched the PR's changed-file count. Full-file comparisons against parent `a114556f000e60fa2bf48924829d0b1118f0eac5` show that each pipeline only adds this SDL reset configuration; existing pools, stages, Node versions, build/package/signing steps, and triggers remain unchanged. This records source configuration, not an independently observed post-merge pipeline run, Guardian/feed authentication result, release, or deployment.

Sources: `microsoft/vscode-java-debug`, [`.azure-pipelines/ci.yml`](https://github.com/microsoft/vscode-java-debug/blob/e0a2b4042adc5dcb156d9ca3a57153bbc9723fde/.azure-pipelines/ci.yml), [`.azure-pipelines/nightly.yml`](https://github.com/microsoft/vscode-java-debug/blob/e0a2b4042adc5dcb156d9ca3a57153bbc9723fde/.azure-pipelines/nightly.yml), and [`.azure-pipelines/rc.yml`](https://github.com/microsoft/vscode-java-debug/blob/e0a2b4042adc5dcb156d9ca3a57153bbc9723fde/.azure-pipelines/rc.yml); [PR #1727](https://github.com/microsoft/vscode-java-debug/pull/1727), source identity `microsoft/vscode-java-debug#1727:e0a2b4042adc5dcb156d9ca3a57153bbc9723fde`.

## Java Debugger Extension: CI JDK setup action

At full merged/push-after/source-tip commit `eae34d5ebc6e1a1084ec897bedf7f79f40885c2f`, the Linux, Windows, and macOS jobs in the Java Debugger Extension CI workflow pin `actions/setup-java` v6.3.0 at `d1374f8ac74474200d16ef8ecee22c7ae7a51880`. All three jobs retain JDK 21 with the Temurin distribution and their existing install, lint, package, test, and failure-log steps; none configures a `problem-matcher` input.

The complete two-file PR inventory matched the PR's changed-file count. Full-file comparisons against parent `6a343addf7a9ca96e0ed47b0bfaf53bfca8268a4` show that only the three identical setup-action references and version comments changed from v6.2.0 in the CI workflow; the other changed file updates the team-memory workflow's App-token action pin as documented on [Java Debugger Extension](Java-Debugger-Extension#repository-team-memory-caller). This records configured workflow dependency usage, not an independently observed workflow pass, release, deployment, external action behavior, or debugger behavior change.

Source: `microsoft/vscode-java-debug`, [`.github/workflows/build.yml`, `jobs`](https://github.com/microsoft/vscode-java-debug/blob/eae34d5ebc6e1a1084ec897bedf7f79f40885c2f/.github/workflows/build.yml); [PR #1734](https://github.com/microsoft/vscode-java-debug/pull/1734), source identity `microsoft/vscode-java-debug#1734:eae34d5ebc6e1a1084ec897bedf7f79f40885c2f`.

## Java Debug Server: CI JDK setup action

At full merged/push-after/source-tip commit `f29e0110bc2871d8b3aa0478dd8386b987b1e0c2`, the Linux, Windows, and macOS jobs in the Java Debug Server CI workflow pin `actions/setup-java` v6.3.0 at `d1374f8ac74474200d16ef8ecee22c7ae7a51880`. All three jobs retain JDK 21 with the Temurin distribution and their existing Maven verify and Checkstyle steps.

The complete two-file PR inventory matched the PR's changed-file count. Full-file comparisons against parent `5cfcfcfffd31520c133fec4606d6beff59708376` show that only the three identical setup-action references and version comments changed from v6.2.0 in the CI workflow; the other changed file updates the team-memory workflow's App-token action pin as documented on [Java Debug Server](Java-Debug-Server#repository-team-memory-workflow). This records configured workflow dependency usage, not an independently observed workflow pass, release, deployment, external action behavior, or debug-server behavior change.

Source: `microsoft/java-debug`, [`.github/workflows/build.yml`, `jobs`](https://github.com/microsoft/java-debug/blob/f29e0110bc2871d8b3aa0478dd8386b987b1e0c2/.github/workflows/build.yml); [PR #652](https://github.com/microsoft/java-debug/pull/652), source identity `microsoft/java-debug#652:f29e0110bc2871d8b3aa0478dd8386b987b1e0c2`.

## Java Pack: E2E JDK setup action

At full merged/push-after/source-tip commit `3f102ae2cfa585728331c7c618937e0a74c29474`, the Java Pack E2E workflow pins `actions/setup-java` v6.3.0 at `d1374f8ac74474200d16ef8ecee22c7ae7a51880` in its Java 27, Java 25, and Java 21 setup steps. The existing plan conditions, Temurin distribution, and configured Java versions remain unchanged.

The complete one-file PR inventory matched the PR's changed-file count. Full-file comparisons against parent `fee2c4a79ecee0066ad35862b951b94798a25604` show that only the three identical setup-action references and version comments changed from v6.2.0. This records configured E2E dependency usage, not an independently observed workflow pass, release, deployment, external action behavior, or Java support change.

Source: `microsoft/vscode-java-pack`, [`.github/workflows/e2e-autotest.yml`, `jobs.e2e-test.steps`](https://github.com/microsoft/vscode-java-pack/blob/3f102ae2cfa585728331c7c618937e0a74c29474/.github/workflows/e2e-autotest.yml); [PR #1801](https://github.com/microsoft/vscode-java-pack/pull/1801), source identity `microsoft/vscode-java-pack#1801:3f102ae2cfa585728331c7c618937e0a74c29474`.

## Java Pack: Java 27 UI validation

These are source-backed test assertions and CI configuration in `microsoft/vscode-java-pack`, not independently observed test passes, released Java support, or a language-server implementation change. Verified at full merged/source-tip commit `eb203464c082d7aa98d15202236a8bdeb91b3b56`, [PR #1767](https://github.com/microsoft/vscode-java-pack/pull/1767). The existing [Test Plan](Test-Plan) remains the manual feature checklist; [Java Pack](Java-Pack) owns this automated-validation entry point.

### Coverage and runtime boundaries

Five AutoTest plans share `test-fixtures/java27`. Both Maven and Gradle build files target release 27 with preview enabled; each plan selects its intended importer. Plans register the project runtime as `JavaSE-27` without setting `java.jdt.ls.java.home`: the project toolchain is distinct from the language-server runtime. The fixture also includes JDT preview preferences, separate from Gradle compiler arguments. [1][2]

| Plan in `test-plans/` | Configured checks |
| --- | --- |
| `java-maven-java27.yaml` | Maven import, generated JDT source level 27, zero diagnostics, clean compilation and execution. |
| `java-gradle-java27.yaml` | Gradle 9.8.1 import/toolchain, source level 27, zero diagnostics, clean compilation and execution; Maven importer disabled. |
| `java27-api.yaml` | `LazyConstant` and `Set.ofLazy` fixture; completion for `Set.ofL` includes `ofLazy`; compile/run assertions. |
| `java27-preview.yaml` | Maven preview enabled → disabled → enabled; diagnostics and compiler failure while disabled, then recovery. |
| `java27-primitive-patterns.yaml` | `switch`, `instanceof`, and nested record patterns; intentional unresolved type, deletion/save back to zero errors, compile/run assertions. |

Coverage sources: the five named plans [1] and fixture/build files [2].

`verify.mjs` runs from the VS Code terminal, requires `JAVA27_HOME` with Java specification version 27, and sets the child build/runtime environment. It checks actual clean-build exit status, class-file major version 71 (also preview minor 65535 for non-project scenarios), and exact application output before emitting a success marker absent from the sent command. Preview-disabled verification requires both compilation failure and the expected primitive-pattern preview-disabled diagnostic, not an arbitrary failure. [3]

The primitive-patterns plan alone loads the test-only `java27-autotest-support` extension. Its `java27.autotest.insertUnresolvedTypeAfterClose` command rejects dirty or mismatched text, waits for actual document close, performs a `redhat.java` project-settings round trip checking source level 27, writes one unresolved-type insertion, then reopens a new document lifecycle and checks text, another round trip, and the specific fresh diagnostic. It rejects duplicate-field errors and incremental insertion events; the `Java 27 AutoTest` channel reports `REOPEN_INSERTION_CONFIRMED` or `REOPEN_FAILED`. This covers full-file reloading, not continuous editor edits or a production JDT fix. The fixture guide explains the former disk-write/Revert race; external JDT processing guarantees are not established here. [1][4][6]

### CI toolchain and reproduction

The E2E workflow runs on Windows, Linux, and macOS. For Java 27 plans it provisions JDK 27, sets `JAVA27_HOME`, and adjusts plan paths per platform. Gradle preparation verifies 9.8.1 and exports the resolved absolute `JAVA27_CI_GRADLE`. With `GITHUB_ACTIONS=true` or `CI=true`, the verifier requires that absolute executable for the primary Gradle build; it neither falls back to PATH nor retries a failed CI build with another Gradle. Local execution retains PATH-based Gradle; a diagnostic control build, when configured, cannot replace the original failure or emit its success marker. Gradle diagnostics use `--stacktrace --info`. [3][5]

For reproduction, the fixture guide describes Maven/JDK 27/Gradle 9.8.1 prerequisites, `JAVA27_HOME`, matching the plan's project-runtime path, and a platform-specific Java extension VSIX. CI manual inputs `test_plan`, `pre_release`, and `vsix_urls` allow a selected-plan/exact-release comparison; retain the failed run's extension release when isolating a toolchain problem. No particular external extension release's support or CI success is inferred from these instructions. [5][6]

### E2E artifacts and failure diagnosis

Discovery resolves `@vscjava/vscode-autotest@latest` once, then matrix and analysis jobs install that exact resolved release; there is no permanent 0.7.34 pin. Discovery uses nonrecursive `test-plans/*.yaml` and excludes `java-fresh-import`, so `test-plans/config/artifacts.yaml` is configuration, not an executable plan. [5]

Each case writes `test-results/<plan>/` with file logging and case analysis. Pre-run logs and redirected CLI output are staged separately in `RUNNER_TEMP/autotest-<plan>` because startup clears the output directory; `JAVA27_DIAGNOSTICS_DIR` points to its `terminal` subdirectory. The run uses `--logs`, case-local `--log-output`, `--artifacts-config`, and `--analysis-mode case`. A separate unconditional `autotest collect` step supplements artifacts, followed by unconditional upload under `results-<plan>-<os>` with 30-day retention. The original test exit code is preserved, and collection has its own status. Aggregate organization skips artifact roots lacking `results.json` with a warning: inspect the original uploaded artifact for setup failures. [5]

The aggregate `analyze` job's **Analyze results** step sets `AUTOTEST_AGGREGATE_ANALYSIS_MAX_TOKENS="16000"` for `autotest analyze test-results --output test-results --analysis-mode case --report-only`. This override is step-local, not applied to the matrix's per-case run step; PR #1764 changes no per-case analysis configuration. Verified in `microsoft/vscode-java-pack`, [`.github/workflows/e2e-autotest.yml`, `jobs.analyze`](https://github.com/microsoft/vscode-java-pack/blob/2f31798e4350d228aac40d2a237d98163df212b7/.github/workflows/e2e-autotest.yml), at full merged/source-tip commit `2f31798e4350d228aac40d2a237d98163df212b7`, [PR #1764](https://github.com/microsoft/vscode-java-pack/pull/1764); source identity `microsoft/vscode-java-pack#1764:2f31798e4350d228aac40d2a237d98163df212b7`. This records the workflow's configured aggregate budget, not verified CLI internals or proof that response truncation is eliminated.

The consumer artifact configuration declares these optional sources and destinations; the fixture guide documents the root-relative archive layout and `artifacts/manifest.json`. Missing optional sources are not evidence of a clean run. Consult collection status as well as test results. [6][7]

| Diagnostic question | Configured artifact destination |
| --- | --- |
| Which toolchain/command ran, and how did compilation or execution fail? | `diagnostics/ci/` (version probes, toolchain JSON, and `terminal/` logs/exit metadata); `diagnostics/workspace/.autotest/`. |
| Did the IDE, extension host, or JDT LS fail? | `logs/ide/logs/` and `logs/jdtls/User/workspaceStorage/`, sourced from persistent `.vscode-test/user-data`. |
| What did the CLI or display process report? | `logs/console/console.log`; Linux `logs/display/xvfb.log`. |
| Was there a native macOS failure? | `logs/crashes/`, restricted by configuration to matching Node/Electron/Code/Java reports modified since run start. |

Workspace, IDE, JDT LS, and CI diagnostic sources request `evidence: tail`; full diagnostic archives and bounded analysis evidence serve different purposes. Console, display, and native reports use the collect phase. Product-specific paths live in this repository's configuration; collector internals and package-release guarantees are outside this source verification. The webview-migration plan also enables local logging at `../test-results/java-webview-migration/logs`. [6][7][8]

### Sources for Java 27 validation

References [1]–[8] are in `microsoft/vscode-java-pack` at full source commit `eb203464c082d7aa98d15202236a8bdeb91b3b56`, PR #1767; source identity `microsoft/vscode-java-pack#1767:eb203464c082d7aa98d15202236a8bdeb91b3b56`. The complete 21-file PR inventory was inspected, PR identities rechecked after paging, and final file identities/content verified at this merged revision.

- [1] [`test-plans/`](https://github.com/microsoft/vscode-java-pack/tree/eb203464c082d7aa98d15202236a8bdeb91b3b56/test-plans): the five Java 27 YAML files named above, runtime/importer settings and test steps.
- [2] [`test-fixtures/java27/`](https://github.com/microsoft/vscode-java-pack/tree/eb203464c082d7aa98d15202236a8bdeb91b3b56/test-fixtures/java27): `pom.xml`, `build.gradle`, `gradle.properties`, `.settings/org.eclipse.jdt.core.prefs`, and `src/main/java/example/` fixtures.
- [3] [`test-fixtures/java27/verify.mjs`](https://github.com/microsoft/vscode-java-pack/blob/eb203464c082d7aa98d15202236a8bdeb91b3b56/test-fixtures/java27/verify.mjs): build/runtime verification, Gradle selection, diagnostics and success-marker checks.
- [4] [`test-fixtures/java27-autotest-support/extension.cjs`](https://github.com/microsoft/vscode-java-pack/blob/eb203464c082d7aa98d15202236a8bdeb91b3b56/test-fixtures/java27-autotest-support/extension.cjs): document lifecycle and unresolved-type probe; adjacent `package.json` declares the test extension and `redhat.java` dependency.
- [5] [`.github/workflows/e2e-autotest.yml`](https://github.com/microsoft/vscode-java-pack/blob/eb203464c082d7aa98d15202236a8bdeb91b3b56/.github/workflows/e2e-autotest.yml): discovery, matrix/toolchain setup, run/collect/upload steps and aggregate organization.
- [6] [`test-fixtures/java27/README.md`](https://github.com/microsoft/vscode-java-pack/blob/eb203464c082d7aa98d15202236a8bdeb91b3b56/test-fixtures/java27/README.md): reproduction guide, artifact layout and full-reopen rationale.
- [7] [`test-plans/config/artifacts.yaml`](https://github.com/microsoft/vscode-java-pack/blob/eb203464c082d7aa98d15202236a8bdeb91b3b56/test-plans/config/artifacts.yaml): optional sources, destinations, evidence and collection phases.
- [8] [`test-plans/java-webview-migration.yaml`](https://github.com/microsoft/vscode-java-pack/blob/eb203464c082d7aa98d15202236a8bdeb91b3b56/test-plans/java-webview-migration.yaml): local runner logging configuration.

## Java Pack: runtime unit checks and Gradle Java 21/25 validation

Verified at merged/source-tip commit `a1fd732e13a2cf9b73c9762d3de3cb445acea545`, [PR #1768](https://github.com/microsoft/vscode-java-pack/pull/1768). These are configured checks, not independently observed passes or release claims. For the pack-owned runtime behavior under test, see [Java Runtime Requirements](Java-Runtime-Requirements).

### Node test entry point

`npm test` runs `node --test`. Ordinary CI uses Node 22 on Ubuntu and runs `npm ci`, `npm test`, then `npm run build`. `tests/java-runtime.test.js` uses mocked VS Code/upstream APIs and rendered components to check tooling thresholds, no implicit activation or tooling discovery, explicit JDK validation, retained project inventory on errors, FAQ guidance, and startup scheduling. `tests/gradle-toolchain.test.js` exercises the verifier with mocked filesystem/subprocess behavior across Windows, Linux, and macOS, including paths with spaces, conflicting PATH tools, bindings, version/output/bytecode failures, diagnostics, and plan sequencing. These unit checks do not replace execution inside VS Code. [9]

### Gradle import and build contract

The two plans use the self-contained `test-fixtures/gradle-import` fixture. Maven and wrapper import are disabled; BSP and generated project metadata are enabled. Explicit compatible selections do not test automatic tooling fallback or wrapper precedence. [10][11]

| Plan | Explicit project/importer toolchain | Language-server setting |
| --- | --- | --- |
| `java-gradle.yaml` | JDK 21, Gradle 8.5, `javaRelease=21` | No explicit tooling-home override; separate from the Gradle/project JDK. |
| `java-gradle-java25.yaml` | JDK 25, Gradle 9.8.1, `javaRelease=25` | Explicit `java.jdt.ls.java.home` for JDK 25. |

Both assert Gradle build/run task entries, exact `GRADLE_MODEL:<gradle>:<release>:<actual-java>` output without `Error getting build`, BSP nature, classpath and source level. They insert and reload an incomplete dependency-backed `StringUtils.cap` probe, require `capitalize` completion, then delete and save the probe before terminal build/run and zero-error checks. A final log check requires the task model to remain healthy. [10]

`build.gradle` accepts only release 21 or 25 and rejects mismatched Gradle/JVM pairs during configuration. The verifier runs `clean`, `classes`, and `run`, checks actual Java/Gradle versions, exact application output, and non-preview class-file major versions 65/69 with minor 0 before emitting `GRADLE_JAVA21_BUILD_PASSED` or `GRADLE_JAVA25_BUILD_PASSED`. Locally, run `node verify.mjs 21 8.5` or `node verify.mjs 25 9.8.1` from the fixture with matching `JAVA21_HOME`/`JAVA25_HOME` and Gradle on PATH; the verifier sets child `JAVA_HOME` and PATH to the requested JDK. [11]

### Shared CI toolchain and diagnostics

The E2E workflow provisions Gradle 8.5 for the Java 21 plan and 9.8.1 for Java 25/27, exporting resolved `GRADLE_CI_GRADLE` and `GRADLE_CI_JAVA_HOME`. For Java 21/25 it exports `ORG_GRADLE_PROJECT_javaRelease` before IDE startup so separate task-model requests share the importer's release property. Java 27 retains the version-verified `JAVA27_CI_GRADLE` contract documented above. [12]

At full merged/source-tip commit `735cbc4e4b7e22c9b0378d40e411d0bc85a6a2cd`, [PR #1792](https://github.com/microsoft/vscode-java-pack/pull/1792) updates the E2E workflow's `Setup Gradle for import tests` step from `gradle/actions/setup-gradle` v6.4.0 (`3f5f9adaf7d9fecd50b5935e54106014257a94e6`) to v6.4.1 (`8da46b539cd8fe6ab27ca75128919a18d757604c`). The complete one-file inventory and before/after workflow reads confirm that the action reference is the only source change; plan conditions, Gradle version selection, and subsequent binding remain unchanged. This records configured CI dependency usage, not an observed workflow pass or deployment. Source: `microsoft/vscode-java-pack`, [`.github/workflows/e2e-autotest.yml`](https://github.com/microsoft/vscode-java-pack/blob/735cbc4e4b7e22c9b0378d40e411d0bc85a6a2cd/.github/workflows/e2e-autotest.yml), `jobs.e2e-test.steps`; source identity `microsoft/vscode-java-pack#1792:735cbc4e4b7e22c9b0378d40e411d0bc85a6a2cd`.

For the Java 21/25 verifier, specifically `GITHUB_ACTIONS=true` requires absolute Gradle, staging and project-JDK paths plus a matching shared release property; it does not silently substitute PATH Gradle. Toolchain/version/build diagnostics go under `AUTOTEST_STAGING_DIR/terminal`, or the fixture's local `.autotest` directory when no staging directory is supplied. The workflow retains the existing staged artifact collection and upload path; inspect toolchain identity as well as IDE/task-model logs when diagnosing mismatches. [11][12]

### Sources for runtime and Java 21/25 validation

References [9]–[12] are in `microsoft/vscode-java-pack` at full source commit `a1fd732e13a2cf9b73c9762d3de3cb445acea545`, PR #1768; source identity `microsoft/vscode-java-pack#1768:a1fd732e13a2cf9b73c9762d3de3cb445acea545`. The complete 30-file PR inventory was inspected, PR base/head/merge identities rechecked after paging, and final source content or matching full-file blob identities verified at this revision.

- [9] [`package.json`](https://github.com/microsoft/vscode-java-pack/blob/a1fd732e13a2cf9b73c9762d3de3cb445acea545/package.json), `scripts.test`; [`.github/workflows/ci.yml`](https://github.com/microsoft/vscode-java-pack/blob/a1fd732e13a2cf9b73c9762d3de3cb445acea545/.github/workflows/ci.yml); [`tests/`](https://github.com/microsoft/vscode-java-pack/tree/a1fd732e13a2cf9b73c9762d3de3cb445acea545/tests), `java-runtime.test.js` and `gradle-toolchain.test.js`.
- [10] [`test-plans/java-gradle.yaml`](https://github.com/microsoft/vscode-java-pack/blob/a1fd732e13a2cf9b73c9762d3de3cb445acea545/test-plans/java-gradle.yaml) and [`test-plans/java-gradle-java25.yaml`](https://github.com/microsoft/vscode-java-pack/blob/a1fd732e13a2cf9b73c9762d3de3cb445acea545/test-plans/java-gradle-java25.yaml): settings and ordered assertions.
- [11] [`test-fixtures/gradle-import/build.gradle`](https://github.com/microsoft/vscode-java-pack/blob/a1fd732e13a2cf9b73c9762d3de3cb445acea545/test-fixtures/gradle-import/build.gradle) and [`verify.mjs`](https://github.com/microsoft/vscode-java-pack/blob/a1fd732e13a2cf9b73c9762d3de3cb445acea545/test-fixtures/gradle-import/verify.mjs): release/toolchain guards, child environment, output/bytecode checks and diagnostic paths.
- [12] [`.github/workflows/e2e-autotest.yml`](https://github.com/microsoft/vscode-java-pack/blob/a1fd732e13a2cf9b73c9762d3de3cb445acea545/.github/workflows/e2e-autotest.yml): shared Gradle provisioning, IDE/terminal environment and staged diagnostics.

## Java Pack: JDK 25 Lombok IDE-build regression coverage

At full merged/source-tip commit `99117f0782024eb94a0ad6f42a891c02224b9909`, [PR #1783](https://github.com/microsoft/vscode-java-pack/pull/1783) adds the AutoTest plan `test-plans/java-lombok-java25.yaml` and its Maven fixture under `test-fixtures/lombok-java25/`. This is test configuration and fixture code only, not a production implementation change, independently observed test pass, or release/support claim. Source identity: `microsoft/vscode-java-pack#1783:99117f0782024eb94a0ad6f42a891c02224b9909`.

The fixture targets Maven release 25 with Lombok 1.18.42. Its `LombokSmoke` entry point exercises `@RequiredArgsConstructor`, generated getters, inherited `@SuperBuilder`, and `@Builder.Default` fields. Before writing `target/lombok-java25-passed.txt` and printing `LOMBOK_JAVA25_PASSED`, it requires a JDK 25 runtime, checks the generated values, and verifies class-file major version 69 for the application and generated builder classes. The launch configuration runs `com.example.LombokSmoke` through the Java debugger with `java.debug.settings.forceBuildBeforeLaunch`, so this scenario covers the IDE build/launch path rather than a terminal Maven or `javac` invocation.

The plan enables Lombok support, imports the Maven project with a configured `JavaSE-25` project runtime, and uses deterministic verifiers with `skipLlmVerify: true`. In order, it checks generated JDT source level 25, an active source editor with zero Problems errors, absence of a stale marker, terminal success output after debugger launch, then the exact fresh marker contents and zero Problems errors again. The runtime assertions are important because a diagnostics-only check does not establish that generated constructor bytecode executes correctly. Sources: [`test-plans/java-lombok-java25.yaml`](https://github.com/microsoft/vscode-java-pack/blob/99117f0782024eb94a0ad6f42a891c02224b9909/test-plans/java-lombok-java25.yaml), [`pom.xml`](https://github.com/microsoft/vscode-java-pack/blob/99117f0782024eb94a0ad6f42a891c02224b9909/test-fixtures/lombok-java25/pom.xml), [`LombokSmoke.java`](https://github.com/microsoft/vscode-java-pack/blob/99117f0782024eb94a0ad6f42a891c02224b9909/test-fixtures/lombok-java25/src/main/java/com/example/LombokSmoke.java), and [`.vscode/launch.json`](https://github.com/microsoft/vscode-java-pack/blob/99117f0782024eb94a0ad6f42a891c02224b9909/test-fixtures/lombok-java25/.vscode/launch.json). The complete five-file PR inventory was inspected, PR identity and changed-file count were rechecked after paging, and all final files were verified at the merged revision.

## Gradle Extension: Java 27 compatibility workspace retention

At full merged/source-tip commit `b71d827c26ad24d21a38719c50f050799422f538`, [PR #1971](https://github.com/microsoft/vscode-gradle/pull/1971), the dedicated compatibility runner [`extension/src/test/runCompatibilityTests.ts`](https://github.com/microsoft/vscode-gradle/blob/b71d827c26ad24d21a38719c50f050799422f538/extension/src/test/runCompatibilityTests.ts) no longer removes its top-level temporary workspace after the Java 25-daemon/Java 27-toolchain and Java 27-daemon/toolchain scenarios finish. Each invocation still creates a fresh directory with `fs.mkdtemp`, and each scenario still calls `stopDaemons` from `finally`; test and daemon-shutdown errors remain visible. Local runs therefore retain the printed `extension/.vscode-test/java27-*` directory for diagnosis, while hosted runners dispose of their job environment separately.

This is test-runner housekeeping intended to avoid terminal cleanup racing with JDT LS file activity; it does not change compatibility assertions, production workspace handling, runtime selection, release support, or deployment. The complete one-file PR removed only the final `fs.remove(tempDir)` call. Source identity: `microsoft/vscode-gradle#1971:b71d827c26ad24d21a38719c50f050799422f538`. Maintenance inspected the complete PR patch and final file at that SHA; it did not execute the suite or independently verify CI results.

## Gradle Extension: CI JDK setup action

At full merged/push-after/source-tip commit `6985d4bd62b4ce6443f7102a8aa5d1f79bf0d7b1`, the Gradle Extension's main build and E2E UI workflows pin `actions/setup-java` v6.2.0 at `77dd5b2ce225ea11469928ac317850245a74ae78`. The main workflow retains Temurin JDK 25 for build and cross-platform extension tests plus its separate Temurin Java 27 toolchain/Java 25 service-runtime compatibility setup. The E2E workflow retains Temurin JDK 25 for both VSIX build and Windows/Linux UI tests.

The complete two-file PR inventory matched the PR's changed-file count. Full-file comparisons against parent `16485cf6cffb79711ab3cf685dff39e27b4a2044` show that only the six setup-action references and version comments changed from v6.1.0. This records configured CI dependency usage, not an independently observed workflow pass, release, deployment, or Gradle/Java compatibility change.

Sources: `microsoft/vscode-gradle`, [`.github/workflows/main.yml`](https://github.com/microsoft/vscode-gradle/blob/6985d4bd62b4ce6443f7102a8aa5d1f79bf0d7b1/.github/workflows/main.yml) and [`.github/workflows/e2eUI.yml`](https://github.com/microsoft/vscode-gradle/blob/6985d4bd62b4ce6443f7102a8aa5d1f79bf0d7b1/.github/workflows/e2eUI.yml); [PR #1984](https://github.com/microsoft/vscode-gradle/pull/1984), source identity `microsoft/vscode-gradle#1984:6985d4bd62b4ce6443f7102a8aa5d1f79bf0d7b1`.
