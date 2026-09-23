# Maven for Java build pipelines

## Azure Pipelines JDK

The Maven for Java Azure Pipelines use JDK 25 for the affected validation, CI build, nightly, and release-candidate build jobs:

- `.azure-pipelines/ci.yml` downloads and installs the Microsoft JDK 25 Linux archive before the CFS-validation and non-pull-request build-plugin jobs.
- `.azure-pipelines/nightly.yml` and `.azure-pipelines/rc.yml` download and install the Microsoft JDK 25 Windows archive before `npm run build-plugin`.

This is pipeline configuration only; it does not establish a product runtime requirement or a release/deployment state.

## GitHub Actions UI-test workflow

At the cited source revision, `.github/workflows/ci.yml` pins `actions/setup-java` to `de7274f081f381c8f8158605e0321c36c376e2e6` (`v6.0.1`) for the Temurin JDK 25 setup steps in both the build and autotest jobs. This records workflow configuration only; it does not show that a CI run completed.

## Team-memory maintenance workflow

At `c37fc025c09d6bb906158cd706a9ffdb63b78055` ([PR #1220](https://github.com/microsoft/vscode-maven/pull/1220)), the Maven repository's [`.github/workflows/team-memory-post-merge.yml`](https://github.com/microsoft/vscode-maven/blob/c37fc025c09d6bb906158cd706a9ffdb63b78055/.github/workflows/team-memory-post-merge.yml) configures:

- Pushes to `main`, replacing the closed-PR trigger. Manual recovery remains available through `workflow_dispatch` with the required string input `pull_request_number`, passed to the action as `pull-request-number`.
- A job gate requiring `ISSUELENS_TEAM_MEMORY_ENABLED == 'true'`, a ref matching the event repository's default branch, and either a push or manual-dispatch event.
- Concurrency group `issuelens-${{ github.repository }}-team-memory-${{ github.event.after || inputs.pull_request_number || github.run_id }}`: push SHA first, manual PR number second, run ID fallback. Cancellation remains disabled.
- An `ubuntu-latest` job with a 30-minute timeout, empty top-level permissions, and job permissions `contents: read`, `pull-requests: read`, and `id-token: write`.
- The team-memory action pinned to `microsoft/IssueLens/.github/actions/issuelens@2b5317815e15179899014a02c41678620ce2d390`, with `request-type: team-memory`, `output-mode: activity`, and `summary-mode: status`. The caller contains no checkout step.

The accompanying [maintenance documentation, “Maintenance and provenance”](https://github.com/microsoft/vscode-maven/blob/c37fc025c09d6bb906158cd706a9ffdb63b78055/.github/issuelens/team-memory.md) clarifies that source workflow concurrency is per repository and issue/push/PR, not a cross-repository wiki lock; shared-wiki writes still require paired destination/base checks and conflict reconciliation.

These are caller configuration and documented concurrency boundaries, not evidence that Azure federation, the remote action's internal batch processing, tests, or a hosted invocation succeeded. No release or deployment state is implied.

## Evidence

- Source: [`microsoft/vscode-maven` PR #1218](https://github.com/microsoft/vscode-maven/pull/1218), merged commit [`28b44ea9bf2fe5b9cfee172131961db60bf8eff9`](https://github.com/microsoft/vscode-maven/commit/28b44ea9bf2fe5b9cfee172131961db60bf8eff9).
- Configured files at that commit: [CI](https://github.com/microsoft/vscode-maven/blob/28b44ea9bf2fe5b9cfee172131961db60bf8eff9/.azure-pipelines/ci.yml), [nightly](https://github.com/microsoft/vscode-maven/blob/28b44ea9bf2fe5b9cfee172131961db60bf8eff9/.azure-pipelines/nightly.yml), and [RC](https://github.com/microsoft/vscode-maven/blob/28b44ea9bf2fe5b9cfee172131961db60bf8eff9/.azure-pipelines/rc.yml).
- GitHub Actions update: [`microsoft/vscode-maven` PR #1219](https://github.com/microsoft/vscode-maven/pull/1219), merged commit [`280b2b905e53f8361cb52da93d84697b85893e13`](https://github.com/microsoft/vscode-maven/commit/280b2b905e53f8361cb52da93d84697b85893e13), [`.github/workflows/ci.yml`](https://github.com/microsoft/vscode-maven/blob/280b2b905e53f8361cb52da93d84697b85893e13/.github/workflows/ci.yml).
- Team-memory caller update: [`microsoft/vscode-maven` PR #1220](https://github.com/microsoft/vscode-maven/pull/1220), merged commit [`c37fc025c09d6bb906158cd706a9ffdb63b78055`](https://github.com/microsoft/vscode-maven/commit/c37fc025c09d6bb906158cd706a9ffdb63b78055); both changed files are linked in the maintenance section above.
