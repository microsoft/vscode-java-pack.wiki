# Java Debugger Extension

`microsoft/vscode-java-debug` owns the VS Code-side Java debugger extension. This page records activation/integration boundaries, model-facing Java launch guidance, and the repository team-memory caller; debug-protocol handling remains documented in [Java Debug Server](Java-Debug-Server).

## Version and compatibility metadata

At source revision `de956124522131d135488abd59e7c6305b544ce8`, [PR #1714](https://github.com/microsoft/vscode-java-debug/pull/1714) prepares extension version **0.60.0**. [`package.json` (`version`, `engines.vscode`, `contributes.javaExtensions`)](https://github.com/microsoft/vscode-java-debug/blob/de956124522131d135488abd59e7c6305b544ce8/package.json) declares version `0.60.0`, VS Code compatibility `^1.95.0`, and the Java Debug plugin path `./server/com.microsoft.java.debug.plugin-0.53.2.jar`. The extension version is not the debug-server plugin version.

The [`CHANGELOG.md` 0.60.0 entry dated 2026-10-14](https://github.com/microsoft/vscode-java-debug/blob/de956124522131d135488abd59e7c6305b544ce8/CHANGELOG.md#0600---2026-10-14) indexes the No-Config Debug opt-out and initialization isolation (#1690), terminal PATH/reload fixes (#1641, #1648), and POSIX `debugjava` executability (#1663). This is verified changelog scope, not independent runtime validation of those earlier fixes. The complete #1714 file inventory contains only `CHANGELOG.md`, `package.json`, and `package-lock.json`; it changes version/release metadata, not runtime implementation or the bundled server. Merge and manifest metadata do not establish Marketplace publication, deployment, or executed build/integration tests.

Source identity: `microsoft/vscode-java-debug#1714:de956124522131d135488abd59e7c6305b544ce8`.

## Passive Java integration during debugger activation

At source revision `bcfde80684ca6c8c626054397dcf0d4b1c1051d4`, [PR #1704](https://github.com/microsoft/vscode-java-debug/pull/1704) separates optional startup integrations from explicit Java activation:

- **No-Config terminal preparation:** `registerNoConfigDebug` sets up endpoint watching and wrapper/PATH contributions without starting or awaiting `redhat.java`. Once Java is naturally active, its exported `javaRequirement.java_home` can supply `VSCODE_JAVA_EXEC`. A cached executable is retained when no tooling home is available; updates still use diff-aware environment helpers. See [`src/noConfigDebugInit.ts`](https://github.com/microsoft/vscode-java-debug/blob/bcfde80684ca6c8c626054397dcf0d4b1c1051d4/src/noConfigDebugInit.ts).
- **Passive observer:** `onDidActivateJavaExtension` checks immediately, then once per second while waiting. It reads exports only after `isActive`, never calls `activate()`, and stops after delivery, an integration error, or disposal. In contrast, `getJavaExtensionAPI` still explicitly activates Java and now propagates activation rejection instead of leaving callers pending. An already-cancelled caller does not activate Java; cancellation during activation resolves that caller with `undefined` without cancelling shared activation, and its listener is disposed when the race settles. See [`src/utility.ts`](https://github.com/microsoft/vscode-java-debug/blob/bcfde80684ca6c8c626054397dcf0d4b1c1051d4/src/utility.ts).
- **Stack-trace links and source invalidation:** `registerLinkProviderWhenReady` observes natural activation; Lightweight/Hybrid mode still waits for Standard mode before registering document links. `subscribeToJavaExtensionEvents` uses the same passive observer instead of a 30-minute polling loop, and owns both the observer and resulting source-invalidation subscription through the extension context. See [`src/stackTraceLinkProvider.ts`](https://github.com/microsoft/vscode-java-debug/blob/bcfde80684ca6c8c626054397dcf0d4b1c1051d4/src/stackTraceLinkProvider.ts) and [`src/extension.ts`](https://github.com/microsoft/vscode-java-debug/blob/bcfde80684ca6c8c626054397dcf0d4b1c1051d4/src/extension.ts).

**Terminal troubleshooting:** recreate terminals created before Java executable discovery to receive the new value. The documented wrapper selection order remains `JAVA_HOME`, then `VSCODE_JAVA_EXEC`, then `java` on `PATH`; passive preparation does not remove Java support requirements from actual launch/attach. See [`bundled/scripts/noConfigScripts/README.md`, How It Works](https://github.com/microsoft/vscode-java-debug/blob/bcfde80684ca6c8c626054397dcf0d4b1c1051d4/bundled/scripts/noConfigScripts/README.md#how-it-works).

**Validation boundary:** [`test/javaDebugActivation.test.ts`](https://github.com/microsoft/vscode-java-debug/blob/bcfde80684ca6c8c626054397dcf0d4b1c1051d4/test/javaDebugActivation.test.ts) asserts core registration and terminal setup without Java activation, then executable discovery, stack-trace registration, and source subscriptions after simulated natural activation. [`test/javaExtensionAPI.test.ts`](https://github.com/microsoft/vscode-java-debug/blob/bcfde80684ca6c8c626054397dcf0d4b1c1051d4/test/javaExtensionAPI.test.ts) covers rejection and caller cancellation/listener cleanup; [`test/noConfigDebugStorage.test.ts`](https://github.com/microsoft/vscode-java-debug/blob/bcfde80684ca6c8c626054397dcf0d4b1c1051d4/test/noConfigDebugStorage.test.ts) covers cached fallback, delayed discovery, disposal, discovery errors, and endpoint dispatch before Java activation. These are inspected test assertions with stubbed Java/registration boundaries, not a reproduction of the reporter's environment, a picker UI test, or a real JVM attach. No test execution, release, or deployment is established by this memory update.

Source identity: `microsoft/vscode-java-debug#1704:bcfde80684ca6c8c626054397dcf0d4b1c1051d4`.

## Windows process discovery

At full merged/source-tip revision `a114556f000e60fa2bf48924829d0b1118f0eac5`, [PR #1722](https://github.com/microsoft/vscode-java-debug/pull/1722) changes the extension-side Windows process enumerator in [`src/processTree.ts` (`getProcesses`)](https://github.com/microsoft/vscode-java-debug/blob/a114556f000e60fa2bf48924829d0b1118f0eac5/src/processTree.ts). On Windows it now starts the system Windows PowerShell executable with `-NoLogo`, `-NoProfile`, and `-NonInteractive`, hides the window, and obtains command line, parent PID, and PID through `Get-CimInstance Win32_Process`; it no longer invokes `WMIC.exe` or requests the unused creation date.

The PowerShell script requests UTF-8 output when the existing console code page is not UTF-8. It changes the encoding only in Full Language mode; under Constrained Language with a legacy code page it fails with guidance to attach using `hostName` and `port` instead. `$ErrorActionPreference = 'Stop'` also makes CIM errors terminate discovery. The line aggregator preserves incomplete data across chunks before parsing, including UTF-8 command lines split between chunks. `getProcessTree` continues to catch process-enumeration failures and return `undefined`, so the script's error text is not guaranteed to be surfaced by every caller.

[`test/processTree.test.ts`](https://github.com/microsoft/vscode-java-debug/blob/a114556f000e60fa2bf48924829d0b1118f0eac5/test/processTree.test.ts) covers the PowerShell path and flags, hidden-window option, split Unicode output, launch/stderr/exit failures, Full versus Constrained Language encoding behavior, and terminating CIM errors. These are inspected test assertions; this maintenance review did not execute them, reproduce a Windows environment, or establish release/deployment. Source identity: `microsoft/vscode-java-debug#1722:a114556f000e60fa2bf48924829d0b1118f0eac5`.

## Model-facing Java launch failure policy

At source revision `63a6b9b5360ef66bdca2f7ebb32f2ff76384f25a`, the extension's Java launch context and `java-launch-troubleshooting` skill direct run/launch requests to the debugger language-model tools. For `debug_java_application`:

- After the first failure or timeout, report and diagnose the result; do not automatically retry the tool or relaunch through terminal commands.
- A timeout means startup is unconfirmed. One `get_debug_session_info` check and inspection of existing terminal output are allowed; do not poll repeatedly or stop the original launch solely because the wait expired.
- A new launch attempt is permitted only after an identified cause is fixed or the user explicitly requests a retry. Check for an existing session first and do not replace an active session without explicit restart intent.

This is extension-side tool and guidance behavior, not a claim about Java Debug Server DAP handling or target-JVM state.

## Validation boundary

`test/languageModelToolLaunchPolicy.test.ts` covers both launch wait modes, confirmed startup, returned failures, exceptions, disabled no-config debugging, timeout telemetry, and consistency between manifest/instruction/skill guidance. The test asserts that timeouts are reported as unconfirmed startup without an automatic relaunch or stop of the original session.

## Repository team-memory caller

At full merged/push-after/source-tip revision `eae34d5ebc6e1a1084ec897bedf7f79f40885c2f`, [`.github/workflows/team-memory-post-merge.yml`](https://github.com/microsoft/vscode-java-debug/blob/eae34d5ebc6e1a1084ec897bedf7f79f40885c2f/.github/workflows/team-memory-post-merge.yml) queues reconciliation through the coordinator repository:

- The only trigger is a push to the static `main` filter. The job additionally requires the opt-in variable, the expected source repository, the live default-branch ref, a push event whose workflow revision equals the pushed SHA, and a non-created, non-deleted, non-forced event.
- Top-level permissions are empty. The job runs on `ubuntu-latest` with a 10-minute timeout.
- The first step creates a GitHub App token scoped to `microsoft/vscode-java-pack`, requesting repository contents read and Actions write permissions. [PR #1734](https://github.com/microsoft/vscode-java-debug/pull/1734) changes only this step's `actions/create-github-app-token` pin from v3.3.0 (`64ab729a6294000f5aa4a4bc0b73d1f32bc45510`) to v3.4.0 (`f418cff399f7aef4c2f0ad47e25ca7a6abbdd6fc`); its inputs and requested permissions remain unchanged.
- The second step calls `microsoft/IssueLens/.github/actions/queue-team-memory@61a9e9a5ff2f9514a3bdd351a0721235cd0a2813`. It supplies the token, coordinator repository `microsoft/vscode-java-pack`, workflow `team-memory-coordinator.yml`, ref `main`, and source repository/run plus push-before/push-after metadata.

These are source-backed caller and token-scope facts, not verification of the external actions, App installation readiness, a successful coordinator run, release, or deployment. PR #1734 also updates the separate CI workflow's `actions/setup-java` pin while retaining JDK 21/Temurin and the existing build/test flow; that dependency refresh does not change debugger behavior or the documented validation entry points. Source identity: `microsoft/vscode-java-debug#1734:eae34d5ebc6e1a1084ec897bedf7f79f40885c2f`.

## Repository issue-loop caller

At full merged/source-tip revision `9e2061a321d8fe97ee5bf785358befbbffd225e7`, [`.github/workflows/issuelens-run.yml`, `jobs.triage.steps`](https://github.com/microsoft/vscode-java-debug/blob/9e2061a321d8fe97ee5bf785358befbbffd225e7/.github/workflows/issuelens-run.yml) pins `microsoft/IssueLens/.github/actions/issuelens` to `c431d42dddf4e6bf20329b0ac96dbd8a4bf04006` with `request-type: issue-loop`. This remains a separate caller from the team-memory workflow above. [PR #1723](https://github.com/microsoft/vscode-java-debug/pull/1723) changes only this action reference from mutable `@main` to the full commit SHA; the workflow's triggers, permissions, inputs, 20-minute timeout, and other step configuration are unchanged. It changes no debugger runtime implementation or team-memory caller configuration and supersedes the older issue-loop pin recorded for PR #1716.

For triage-stream diagnostics, distinguish the external action's transport behavior from this workflow's configured 20-minute job timeout. The pinned caller configuration does not independently verify the external action implementation, a successful triage run, release, or deployment. Source identity: `microsoft/vscode-java-debug#1723:9e2061a321d8fe97ee5bf785358befbbffd225e7`.

### Removed legacy AI-triage workflows

At full merged/source-tip revision `73888ceed24ebc9ea7dbd32d637562eb322f997b`, [PR #1718](https://github.com/microsoft/vscode-java-debug/pull/1718) removes the deprecated [`.github/workflows/triage-agent.yml`](https://github.com/microsoft/vscode-java-debug/blob/427c708ebbb3d5fc228e6ddc46f6810cfe857ccb/.github/workflows/triage-agent.yml) and [`.github/workflows/triage-all-open-issues.yml`](https://github.com/microsoft/vscode-java-debug/blob/427c708ebbb3d5fc228e6ddc46f6810cfe857ccb/.github/workflows/triage-all-open-issues.yml). The first had handled newly opened or manually selected issues through an Azure Function; the second manually enumerated open issues and dispatched the first workflow. Their removal does not remove the separate IssueLens issue-loop caller documented above, which remains in the final `.github/workflows` directory. The complete two-file PR consists only of these deletions; this establishes repository workflow configuration, not removal of stored secrets or external services, and not a successful replacement triage run. Source identity: `microsoft/vscode-java-debug#1718:73888ceed24ebc9ea7dbd32d637562eb322f997b`.

## Sources

Merged in [`microsoft/vscode-java-debug` PR #1701](https://github.com/microsoft/vscode-java-debug/pull/1701), source revision [`63a6b9b5360ef66bdca2f7ebb32f2ff76384f25a`](https://github.com/microsoft/vscode-java-debug/commit/63a6b9b5360ef66bdca2f7ebb32f2ff76384f25a):

- [`src/languageModelTool.ts` (`registerLanguageModelTool`)](https://github.com/microsoft/vscode-java-debug/blob/63a6b9b5360ef66bdca2f7ebb32f2ff76384f25a/src/languageModelTool.ts) — launch result and timeout guidance.
- [`resources/instruments/javaDebugContext.instructions.md`](https://github.com/microsoft/vscode-java-debug/blob/63a6b9b5360ef66bdca2f7ebb32f2ff76384f25a/resources/instruments/javaDebugContext.instructions.md) and [`resources/skills/java-launch-troubleshooting/SKILL.md`](https://github.com/microsoft/vscode-java-debug/blob/63a6b9b5360ef66bdca2f7ebb32f2ff76384f25a/resources/skills/java-launch-troubleshooting/SKILL.md) — model-facing launch and timeout workflow.
- [`test/languageModelToolLaunchPolicy.test.ts`](https://github.com/microsoft/vscode-java-debug/blob/63a6b9b5360ef66bdca2f7ebb32f2ff76384f25a/test/languageModelToolLaunchPolicy.test.ts) — policy coverage.
