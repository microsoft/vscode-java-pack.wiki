# Gradle Extension

## BSP importer: project JDK selection

This section describes the JDTLS importer in `microsoft/vscode-gradle/extension/jdtls.ext/com.microsoft.gradle.bs.importer`, not the task server or the separate [Gradle Build Server](Gradle-Build-Server). Evidence is pinned to source commit `d2fad8a1d5b1096ea89ce7971e1b567482c6071f`, merged by [PR #1951](https://github.com/microsoft/vscode-gradle/pull/1951) for [issue #1949](https://github.com/microsoft/vscode-gradle/issues/1949). The PR does not change the legacy task-server compatibility check, and its [changelog entry](https://github.com/microsoft/vscode-gradle/blob/d2fad8a1d5b1096ea89ce7971e1b567482c6071f/CHANGELOG.md) is under **Unreleased**, not evidence of deployment.

### Compatibility bounds and preserved project settings

[`GradleBuildServerBuildSupport.getHighestCompatibleJavaVersion`](https://github.com/microsoft/vscode-gradle/blob/d2fad8a1d5b1096ea89ce7971e1b567482c6071f/extension/jdtls.ext/com.microsoft.gradle.bs.importer/src/com/microsoft/gradle/bs/importer/GradleBuildServerBuildSupport.java) supplies these new fallback upper bounds, choosing the highest matching Gradle threshold:

| Gradle threshold | Java upper bound |
| --- | --- |
| 8.10 | 23 |
| 8.14 | 24 |
| 9.1.0 | 25 |
| 9.4.0 | 26 |
| 9.8.0 | 27 |

At this revision, 9.8.1 maps to 27; older mappings remain, including 8.8 to 22. These are importer selection bounds at the cited revision, not a guarantee about future Gradle releases or a cap on project source levels.

`setProjectJdk` reads the BSP JVM target's source/target compatibility, writes the JDT compiler source, target, and compliance options, and passes target compatibility as the expected VM version and source compatibility as the fallback lower bound. [`EclipseVmUtil.getCompatibleVMWithHighestVersion`](https://github.com/microsoft/vscode-gradle/blob/d2fad8a1d5b1096ea89ce7971e1b567482c6071f/extension/jdtls.ext/com.microsoft.gradle.bs.importer/src/com/microsoft/gradle/bs/importer/EclipseVmUtil.java) prefers a valid exact target-version match before applying fallback bounds, even when that match exceeds the upper bound. Otherwise it selects the highest valid VM within the bounds from the execution environment's compatible VMs. Missing installations, embedded Java-extension JREs, and unknown Java versions are excluded. If no registered VM is found, `findOrRegisterStandardVM` registers the supplied Gradle daemon Java home. The compatibility matrix does not rewrite project source/target levels. These behaviors are verified in the linked source at the section's full commit SHA and retained by PR #1951.

### Importer regression validation

[`GradleBuildServerBuildSupportTest`](https://github.com/microsoft/vscode-gradle/blob/d2fad8a1d5b1096ea89ce7971e1b567482c6071f/extension/jdtls.ext/com.microsoft.gradle.bs.importer/test/com/microsoft/gradle/bs/importer/GradleBuildServerBuildSupportTest.java) contains 11 tests covering release/prerelease/patch boundaries, older mappings, exact-version preference, fallback bounds, invalid runtimes, and source/target preservation. Modeled Java 27 cases include a Java 25 service runtime with a Java 27 target, a Java 27 daemon, and an exact Java 27 match above the Gradle 9.1.0 fallback bound. These use mocked BSP targets and VM registrations; they are not live JDK 27 end-to-end imports. This maintenance review inspected tests but did not execute them.

The [importer `pom.xml`](https://github.com/microsoft/vscode-gradle/blob/d2fad8a1d5b1096ea89ce7971e1b567482c6071f/extension/jdtls.ext/com.microsoft.gradle.bs.importer/pom.xml) configures `test` as the test source directory and Surefire 3.5.2, with explicit test-scoped BSP4J 2.1.0-M4, JUnit 4.13.2, and Mockito 5.20.0 dependencies. The explicit BSP4J test dependency is separate from the existing dependency-plugin artifact configuration.

[CONTRIBUTING.md](https://github.com/microsoft/vscode-gradle/blob/d2fad8a1d5b1096ea89ce7971e1b567482c6071f/CONTRIBUTING.md) documents this PowerShell test entry point from the repository root (its development prerequisites list Java >= 21):

```powershell
$env:MAVEN_OPTS = '-Djdk.xml.totalEntitySizeLimit=0 -Djdk.xml.maxGeneralEntitySizeLimit=0'
.\extension\jdtls.ext\mvnw.cmd -B -ntp -f .\extension\jdtls.ext\pom.xml -Declipse.p2.mirrors=false verify
```

All validation sources above are from `microsoft/vscode-gradle` at `d2fad8a1d5b1096ea89ce7971e1b567482c6071f` ([PR #1951](https://github.com/microsoft/vscode-gradle/pull/1951)); the development runtime prerequisite is distinct from imported project source/target compatibility.

## Repository maintenance: team memory

The following describes the caller workflow in `microsoft/vscode-gradle`, not Gradle task execution, language services, or the separate Gradle Build Server. Evidence: [`.github/workflows/team-memory-post-merge.yml`](https://github.com/microsoft/vscode-gradle/blob/7dc995fc0fc1d705244e3db738ad423862134159/.github/workflows/team-memory-post-merge.yml), especially `on`, `concurrency`, and `jobs.team-memory`, at source commit `7dc995fc0fc1d705244e3db738ad423862134159` ([PR #1943](https://github.com/microsoft/vscode-gradle/pull/1943)).

- **Automatic entry point:** pushes to `develop`; this replaces the closed-PR `pull_request_target` trigger. The job additionally requires `ISSUELENS_TEAM_MEMORY_ENABLED == 'true'`, the current default-branch ref, and either a push or manual-dispatch event. The push branch filter is literal `develop`, while the job's ref check uses repository default-branch metadata; a default-branch rename therefore requires reviewing the filter.
- **Manual recovery:** dispatch **Update IssueLens Team Memory** on the default branch with the required string input `pull_request_number`, described as a merged PR number. The workflow passes that input to the action as `pull-request-number`; manual dispatch does not bypass the opt-in or branch gate.
- **Concurrency and timeout:** the group is `issuelens-${{ github.repository }}-team-memory-${{ github.event.after || inputs.pull_request_number || github.run_id }}`. Pushes are keyed by their after-SHA, manual requests by PR number, with run ID as fallback. In-progress cancellation is disabled. The job runs on `ubuntu-latest` with a 30-minute timeout.
- **Action boundary and permissions:** the sole step invokes `microsoft/IssueLens/.github/actions/issuelens@2b5317815e15179899014a02c41678620ce2d390` with `request-type: team-memory`, `output-mode: activity`, and `summary-mode: status`. There is no checkout step. Workflow-level permissions are empty; job permissions are `contents: read`, `pull-requests: read`, and `id-token: write`.

### Verification limits

The caller source establishes these triggers, gates, inputs, and permissions, not the external action's internal PR-selection or batching implementation. Source inspection does not establish that opt-in variables, Azure federation, credentials, destination App permissions, or a live workflow run are correctly configured. PR #1943 changes only this workflow; it does not establish a Gradle feature release or deployment.
