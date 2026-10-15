# Gradle Build Server

`microsoft/build-server-for-gradle` implements the Build Server Protocol for Gradle. This page records source-backed operational knowledge for the repository; it does not describe the Gradle extension task UI or configure external identity providers.

## Team-memory maintenance workflow

The repository's `Update IssueLens Team Memory` workflow runs on pushes to `develop` and supports manual dispatch with a required string `pull_request_number`. Its job is gated by the `ISSUELENS_TEAM_MEMORY_ENABLED` variable, the repository's live default-branch ref, and either the `push` or `workflow_dispatch` event. The job uses the pinned IssueLens action `microsoft/IssueLens/.github/actions/issuelens@2b5317815e15179899014a02c41678620ce2d390`, has a 30-minute timeout, and keys concurrency by push SHA, then manual PR number, then run ID without cancelling in-progress runs.

This workflow change is limited to the caller configuration; it does not establish Azure/OIDC federation readiness or publish a wiki update by itself.

**Source:** [`microsoft/build-server-for-gradle/.github/workflows/team-memory-post-merge.yml`](https://github.com/microsoft/build-server-for-gradle/blob/ab37cca97693c60e90d257ce9eb6e9575da7e6f1/.github/workflows/team-memory-post-merge.yml) at commit `ab37cca97693c60e90d257ce9eb6e9575da7e6f1`, merged by [PR #236](https://github.com/microsoft/build-server-for-gradle/pull/236).

## Issue-triage action dependency

The separate `Run IssueLens Agent` workflow's `triage` job invokes `microsoft/IssueLens/.github/actions/issuelens@a81d2d96167fc0e69ac631c2edc85f858e693289` with `request-type: issue-loop`. This pin belongs to `.github/workflows/issuelens-run.yml`, not the team-memory workflow. PR #240 changes only this action reference; it does not change BSP implementation, workflow triggers, permissions, inputs, or the job's 20-minute timeout.

The pinned dependency is verified in the caller source. Its upstream stream-client timeout behavior and hosted-agent deployment state are not established by that caller configuration.

**Source:** [`microsoft/build-server-for-gradle/.github/workflows/issuelens-run.yml`, `jobs.triage.steps`](https://github.com/microsoft/build-server-for-gradle/blob/2121ac2ecad48b14c6f8b6c89feb6ae5d6465cbd/.github/workflows/issuelens-run.yml) at commit `2121ac2ecad48b14c6f8b6c89feb6ae5d6465cbd`, merged by [PR #240](https://github.com/microsoft/build-server-for-gradle/pull/240). Complete PR file inventory and the final source at this revision support the single-pin scope.
