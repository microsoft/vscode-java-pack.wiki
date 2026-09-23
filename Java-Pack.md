# Java Pack

## Team-memory maintenance workflow

In `microsoft/vscode-java-pack`, `.github/workflows/team-memory-post-merge.yml` configures the `Update IssueLens Team Memory` caller. It runs on pushes to `main`, replacing the previous closed-PR trigger, and retains manual dispatch with a required string `pull_request_number`, passed unchanged to the action's `pull-request-number` input for single-PR recovery. [Source](#source)

The `team-memory` job requires `ISSUELENS_TEAM_MEMORY_ENABLED == 'true'`, a ref matching the repository's current default branch, and either a `push` or `workflow_dispatch` event. The push trigger itself is explicitly filtered to `main`; the job's dynamic default-branch check does not change that filter if the default branch is renamed. Concurrency uses a repository-qualified `issuelens-…-team-memory-…` group, choosing the push's `after` SHA, then the manual PR number, then the run ID. `cancel-in-progress` is `false`. [Source](#source)

The job runs on `ubuntu-latest` with a 30-minute timeout and pins `microsoft/IssueLens/.github/actions/issuelens` to `2b5317815e15179899014a02c41678620ce2d390`. It passes `request-type: team-memory`, `output-mode: activity`, and `summary-mode: status`. Workflow-level permissions are empty; job permissions are `contents: read`, `pull-requests: read`, and `id-token: write`. There is no checkout step. [Source](#source)

These findings describe the repository's caller configuration, not verification of the external action's implementation, Azure/OIDC federation readiness, deployment, or successful execution. The merge alone does not establish that a wiki update was published.

## Source

- [`microsoft/vscode-java-pack/.github/workflows/team-memory-post-merge.yml`](https://github.com/microsoft/vscode-java-pack/blob/0823dbde1947de111c39890fc095f55c0ff0d258/.github/workflows/team-memory-post-merge.yml), especially `on`, `concurrency`, and `jobs.team-memory`, verified at full source commit `0823dbde1947de111c39890fc095f55c0ff0d258` (the supplied push-after and source-tip revision).
- [PR #1763](https://github.com/microsoft/vscode-java-pack/pull/1763), source identity `microsoft/vscode-java-pack#1763:0823dbde1947de111c39890fc095f55c0ff0d258`. The complete PR file inventory contains only this workflow.
