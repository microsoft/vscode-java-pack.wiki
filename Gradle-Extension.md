# Gradle Extension

## Repository maintenance: team memory

The following describes the caller workflow in `microsoft/vscode-gradle`, not Gradle task execution, language services, or the separate Gradle Build Server. Evidence: [`.github/workflows/team-memory-post-merge.yml`](https://github.com/microsoft/vscode-gradle/blob/7dc995fc0fc1d705244e3db738ad423862134159/.github/workflows/team-memory-post-merge.yml), especially `on`, `concurrency`, and `jobs.team-memory`, at source commit `7dc995fc0fc1d705244e3db738ad423862134159` ([PR #1943](https://github.com/microsoft/vscode-gradle/pull/1943)).

- **Automatic entry point:** pushes to `develop`; this replaces the closed-PR `pull_request_target` trigger. The job additionally requires `ISSUELENS_TEAM_MEMORY_ENABLED == 'true'`, the current default-branch ref, and either a push or manual-dispatch event. The push branch filter is literal `develop`, while the job's ref check uses repository default-branch metadata; a default-branch rename therefore requires reviewing the filter.
- **Manual recovery:** dispatch **Update IssueLens Team Memory** on the default branch with the required string input `pull_request_number`, described as a merged PR number. The workflow passes that input to the action as `pull-request-number`; manual dispatch does not bypass the opt-in or branch gate.
- **Concurrency and timeout:** the group is `issuelens-${{ github.repository }}-team-memory-${{ github.event.after || inputs.pull_request_number || github.run_id }}`. Pushes are keyed by their after-SHA, manual requests by PR number, with run ID as fallback. In-progress cancellation is disabled. The job runs on `ubuntu-latest` with a 30-minute timeout.
- **Action boundary and permissions:** the sole step invokes `microsoft/IssueLens/.github/actions/issuelens@2b5317815e15179899014a02c41678620ce2d390` with `request-type: team-memory`, `output-mode: activity`, and `summary-mode: status`. There is no checkout step. Workflow-level permissions are empty; job permissions are `contents: read`, `pull-requests: read`, and `id-token: write`.

### Verification limits

The caller source establishes these triggers, gates, inputs, and permissions, not the external action's internal PR-selection or batching implementation. Source inspection does not establish that opt-in variables, Azure federation, credentials, destination App permissions, or a live workflow run are correctly configured. PR #1943 changes only this workflow; it does not establish a Gradle feature release or deployment.
