# Java Debug Server

`microsoft/java-debug` implements server-side Java debugging. The page distinguishes that server from the VS Code debugger extension: this component exposes JDT Language Server (JDTLS) delegate commands and runs the protocol server; it does not describe VS Code debug UI or `launch.json` editing.

## JDTLS delegate commands

The plugin contributes `JavaDebugDelegateCommandHandler` to JDTLS's `org.eclipse.jdt.ls.core.delegateCommandHandler` extension point. Its registered commands include starting a debug session, resolving classpaths and main classes, validating launch configuration, updating debug settings, and resolving source/class-filter information. The handler starts the singleton `JavaDebugServer` for `vscode.java.startDebugSession` and returns its port; the other commands are handled by the server-side delegate implementations.

## Protocol-server path

`JavaDebugServer` creates a server socket, accepts connections, and creates a `ProtocolServer` for each connection with a JDT-backed provider context. `ProtocolServer` creates a `DebugAdapter` and dispatches protocol requests through it. `DebugAdapter` registers common initialization/launch handlers and debug-mode handlers for attach, breakpoints, stepping, stack/scopes/variables, evaluation, hot-code replace, completions, exception information, data breakpoints, and related requests; its no-debug mode has a narrower handler set.

## Repository team-memory workflow

The repository's `Update IssueLens Team Memory` workflow uses pushes to `main`, replacing the former closed-PR trigger. Manual recovery remains available through `workflow_dispatch` with a required string input, `pull_request_number`, passed to the action as `pull-request-number`.

The `team-memory` job requires `ISSUELENS_TEAM_MEMORY_ENABLED` to equal `'true'`, the run ref to match the repository's current default branch, and the event to be either `push` or `workflow_dispatch`. The push trigger itself names `main`; it does not automatically track a future default-branch rename.

Concurrency uses `issuelens-${{ github.repository }}-team-memory-${{ github.event.after || inputs.pull_request_number || github.run_id }}`: push SHA first, then manual PR number, then run ID. `cancel-in-progress` is `false`. The job runs on `ubuntu-latest` with a 30-minute timeout and invokes `microsoft/IssueLens/.github/actions/issuelens@2b5317815e15179899014a02c41678620ce2d390` with `request-type: team-memory`. Top-level permissions remain empty; job permissions are `contents: read`, `pull-requests: read`, and `id-token: write`. Output settings remain `output-mode: activity` and `summary-mode: status`.

Evidence: [`microsoft/java-debug/.github/workflows/team-memory-post-merge.yml`](https://github.com/microsoft/java-debug/blob/1ed7ca84d30808adb5510dbdb406d88a8a99c858/.github/workflows/team-memory-post-merge.yml), including `on`, `concurrency`, and `jobs.team-memory`, verified at source commit `1ed7ca84d30808adb5510dbdb406d88a8a99c858` ([PR #637](https://github.com/microsoft/java-debug/pull/637); source identity `microsoft/java-debug#637:1ed7ca84d30808adb5510dbdb406d88a8a99c858`). This describes the checked-in caller configuration, not proof of enablement, Azure federation readiness, action-internal behavior, or successful runtime execution.

## Provenance

This component entry was added while onboarding `microsoft/java-debug` after [PR #635](https://github.com/microsoft/java-debug/pull/635). The behavior above was verified against source commit `7a625c6ff35f95e92ce232fcf6f0af64b9ce715b`:

- [`com.microsoft.java.debug.plugin/plugin.xml`](https://github.com/microsoft/java-debug/blob/7a625c6ff35f95e92ce232fcf6f0af64b9ce715b/com.microsoft.java.debug.plugin/plugin.xml) — JDTLS delegate-command contribution and command IDs.
- [`JavaDebugDelegateCommandHandler`](https://github.com/microsoft/java-debug/blob/7a625c6ff35f95e92ce232fcf6f0af64b9ce715b/com.microsoft.java.debug.plugin/src/main/java/com/microsoft/java/debug/plugin/internal/JavaDebugDelegateCommandHandler.java) — command routing and debug-server startup.
- [`JavaDebugServer`](https://github.com/microsoft/java-debug/blob/7a625c6ff35f95e92ce232fcf6f0af64b9ce715b/com.microsoft.java.debug.plugin/src/main/java/com/microsoft/java/debug/plugin/internal/JavaDebugServer.java) — socket listener, per-connection protocol server, and JDT provider context.
- [`ProtocolServer`](https://github.com/microsoft/java-debug/blob/7a625c6ff35f95e92ce232fcf6f0af64b9ce715b/com.microsoft.java.debug.core/src/main/java/com/microsoft/java/debug/core/adapter/ProtocolServer.java) and [`DebugAdapter`](https://github.com/microsoft/java-debug/blob/7a625c6ff35f95e92ce232fcf6f0af64b9ce715b/com.microsoft.java.debug.core/src/main/java/com/microsoft/java/debug/core/adapter/DebugAdapter.java) — protocol dispatch and handler registration.

## Folder-scoped main-class resolution with linked sources

`ResolveMainClassHandler.resolveMainClassUnderPaths` includes Java projects whose descriptions live outside the requested folder when their linked sources are inside it. For a nonempty folder filter, projects must still have a non-null project location and an existing Java project. Scope selection accepts containment of the project location, the invisible project's workspace-link folder, or a source-folder location. `hasSourceFolderContainedIn` examines raw-classpath `CPE_SOURCE` entries, resolves each workspace path with `ResourcesPlugin.getWorkspace().getRoot().findMember`, and checks the resource's non-null filesystem location. The search remains source-only.

Scope inclusion does not automatically accept every main class from a project with linked source roots in several workspace folders. In `acceptSearchMatch`, the existing project-location and invisible-project checks remain; otherwise `isMatchContainedIn` requires the match resource's location to be inside the requested paths. Thus matches admitted only through the new source-folder route are filtered by their own location, while asking with a project's own location retains the existing project-wide acceptance behavior. An empty path filter remains unrestricted across Java projects.

For diagnosis of missing folder-scoped main classes, distinguish the project location from linked source locations and the individual match location. If reading the raw classpath throws `JavaModelException`, the source-folder helper logs a warning beginning `Failed to read the classpath of project` and returns false. This is server-side resolution behavior, not a change to VS Code UI or project import ownership.

Evidence: [`microsoft/java-debug/com.microsoft.java.debug.plugin/src/main/java/com/microsoft/java/debug/plugin/internal/ResolveMainClassHandler.java`](https://github.com/microsoft/java-debug/blob/bcae605a6240f11b447163a614e215721c11b107/com.microsoft.java.debug.plugin/src/main/java/com/microsoft/java/debug/plugin/internal/ResolveMainClassHandler.java), symbols `resolveMainClassUnderPaths`, `acceptSearchMatch`, `hasSourceFolderContainedIn`, `isMatchContainedIn`, and `isContainedInInvisibleProject`; verified at merged source commit `bcae605a6240f11b447163a614e215721c11b107` ([PR #633](https://github.com/microsoft/java-debug/pull/633); source identity `microsoft/java-debug#633:bcae605a6240f11b447163a614e215721c11b107`). This revision is also the batch's `push_after` and supplied `source_tip_sha`. The complete PR changes only this implementation file, with no test changes. These findings are source-inspected, not a claim of executed tests, release availability, or deployment.
