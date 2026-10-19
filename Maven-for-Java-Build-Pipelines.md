# Maven for Java build pipelines

## Azure Pipelines JDK

The Maven for Java Azure Pipelines use JDK 25 for the affected validation, CI build, nightly, and release-candidate build jobs:

- `.azure-pipelines/ci.yml` downloads and installs the Microsoft JDK 25 Linux archive before the CFS-validation and non-pull-request build-plugin jobs.
- `.azure-pipelines/nightly.yml` and `.azure-pipelines/rc.yml` download and install the Microsoft JDK 25 Windows archive before `npm run build-plugin`.

This is pipeline configuration only; it does not establish a product runtime requirement or a release/deployment state.

## GitHub Actions UI-test workflow

At the cited source revision, `.github/workflows/ci.yml` pins `actions/setup-java` to `de7274f081f381c8f8158605e0321c36c376e2e6` (`v6.0.1`) for the Temurin JDK 25 setup steps in both the build and autotest jobs. This records workflow configuration only; it does not show that a CI run completed.

## IssueLens issue-triage workflow

At full merged/source-tip commit `e365a9f6f9b4e068c69263888be18d5ed9bddc51`, [`.github/workflows/issuelens-run.yml` — `jobs.triage.steps`](https://github.com/microsoft/vscode-maven/blob/e365a9f6f9b4e068c69263888be18d5ed9bddc51/.github/workflows/issuelens-run.yml) uses `microsoft/IssueLens/.github/actions/issuelens@main` with `request-type: issue-loop`. [PR #1228](https://github.com/microsoft/vscode-maven/pull/1228) replaces the previous `a81d2d96167fc0e69ac631c2edc85f858e693289` pin with the moving `main` branch reference; the workflow no longer fixes this action to an immutable commit. The PR changes only this action ref, not the team-memory caller below, workflow triggers, permissions, or job settings. This triage invocation is separate from the dispatch-only team-memory workflow. It supersedes the triage pin recorded by [PR #1227](https://github.com/microsoft/vscode-maven/pull/1227) at `b68f4757cdd533cd64491962b97921a8df7e1a16`.

The complete one-file PR patch and final workflow at `push_after` were inspected, with unchanged PR base/head/merge metadata after paging. The supplied `source_tip_sha` equals this same full source revision. This establishes the configured action reference, not the commit to which external `main` resolves on a future run, external action timeout behavior, successful live triage, or deployment; external action implementation was not inspected and no tests were run here. Source identity: `microsoft/vscode-maven#1228:e365a9f6f9b4e068c69263888be18d5ed9bddc51`.

## Team-memory maintenance workflow

At `d83e339b4a1cbeb7ba3f39fbabce179786909a23` ([PR #1224](https://github.com/microsoft/vscode-maven/pull/1224)), the Maven repository's [`.github/workflows/team-memory-post-merge.yml`](https://github.com/microsoft/vscode-maven/blob/d83e339b4a1cbeb7ba3f39fbabce179786909a23/.github/workflows/team-memory-post-merge.yml), `on`, `permissions`, and `jobs.dispatch`, configures a dispatch-only caller named **Queue IssueLens Team Memory**:

- It triggers only on pushes to `main`. The job requires `ISSUELENS_TEAM_MEMORY_ENABLED == 'true'`, repository `microsoft/vscode-maven`, a ref matching the event repository's default branch, a push event, `github.workflow_sha == github.sha`, and false `created`, `deleted`, and `forced` flags. The explicit `main` trigger does not automatically follow a default-branch rename.
- The `ubuntu-latest` job has a 10-minute timeout and empty workflow-level permissions, with no job permission override. Unlike the former direct caller, it does not grant its `GITHUB_TOKEN` Contents/Pull requests read or OIDC write permissions.
- Its first step uses `actions/create-github-app-token@bcd2ba49218906704ab6c1aa796996da409d3eb1` (`v3.2.0`), requesting an installation token restricted to `microsoft/vscode-java-pack` with Contents read and Actions write. That dispatch token is separate from authorization and App access for wiki publication.
- Its second step invokes `microsoft/IssueLens/.github/actions/queue-team-memory@a81d2d96167fc0e69ac631c2edc85f858e693289`, explicitly targeting `microsoft/vscode-java-pack`, `team-memory-coordinator.yml`, and coordinator ref `main`, independently of the source ref.
- The caller supplies exactly five string fields: `source_repository` from `github.repository`, `source_run_id` from `github.run_id`, `source_run_attempt` from `github.run_attempt`, `push_before` from `github.event.before`, and `push_after` from `github.sha`.
- The source workflow no longer declares `workflow_dispatch` or concurrency, and contains no checkout, direct IssueLens agent invocation, Azure login, or fallback invocation. This supersedes the PR #1220 local manual-PR entry point, per-range/per-PR concurrency, and direct `issuelens` action. For existing coordinator documentation and its separate manual-recovery entry point, see [Java Pack — Central coordinator and manual recovery](Java-Pack#central-coordinator-and-manual-recovery); coordinator implementation was not revalidated as part of this Maven-only change.

The historical [maintenance documentation, “Maintenance and provenance”](https://github.com/microsoft/vscode-maven/blob/c37fc025c09d6bb906158cd706a9ffdb63b78055/.github/issuelens/team-memory.md) records the shared-wiki requirement for paired destination/base checks and conflict reconciliation. Its description of source-local concurrency belongs to the superseded direct-caller configuration, not the dispatch-only workflow above.

The complete PR #1224 inventory contains only this workflow; its full patch and file at the merged/source-tip SHA above were inspected, and PR base/head/merge metadata was rechecked after paging. These findings establish caller configuration, not external action internals, coordinator queue admission, delivery guarantees, installed App permissions, credential availability, or successful hosted execution. An accepted dispatch or merge alone does not establish wiki publication. No tests were run here, and no release or deployment state is implied.

## Evidence

- Source: [`microsoft/vscode-maven` PR #1218](https://github.com/microsoft/vscode-maven/pull/1218), merged commit [`28b44ea9bf2fe5b9cfee172131961db60bf8eff9`](https://github.com/microsoft/vscode-maven/commit/28b44ea9bf2fe5b9cfee172131961db60bf8eff9).
- Configured files at that commit: [CI](https://github.com/microsoft/vscode-maven/blob/28b44ea9bf2fe5b9cfee172131961db60bf8eff9/.azure-pipelines/ci.yml), [nightly](https://github.com/microsoft/vscode-maven/blob/28b44ea9bf2fe5b9cfee172131961db60bf8eff9/.azure-pipelines/nightly.yml), and [RC](https://github.com/microsoft/vscode-maven/blob/28b44ea9bf2fe5b9cfee172131961db60bf8eff9/.azure-pipelines/rc.yml).
- GitHub Actions update: [`microsoft/vscode-maven` PR #1219](https://github.com/microsoft/vscode-maven/pull/1219), merged commit [`280b2b905e53f8361cb52da93d84697b85893e13`](https://github.com/microsoft/vscode-maven/commit/280b2b905e53f8361cb52da93d84697b85893e13), [`.github/workflows/ci.yml`](https://github.com/microsoft/vscode-maven/blob/280b2b905e53f8361cb52da93d84697b85893e13/.github/workflows/ci.yml).
- Historical team-memory caller: [`microsoft/vscode-maven` PR #1220](https://github.com/microsoft/vscode-maven/pull/1220), merged commit [`c37fc025c09d6bb906158cd706a9ffdb63b78055`](https://github.com/microsoft/vscode-maven/commit/c37fc025c09d6bb906158cd706a9ffdb63b78055), [superseded workflow](https://github.com/microsoft/vscode-maven/blob/c37fc025c09d6bb906158cd706a9ffdb63b78055/.github/workflows/team-memory-post-merge.yml); maintenance documentation is linked above.
- Dispatch-only caller: [`microsoft/vscode-maven` PR #1224](https://github.com/microsoft/vscode-maven/pull/1224), full merged/source-tip commit [`d83e339b4a1cbeb7ba3f39fbabce179786909a23`](https://github.com/microsoft/vscode-maven/commit/d83e339b4a1cbeb7ba3f39fbabce179786909a23), workflow linked in the maintenance section above. Source identity: `microsoft/vscode-maven#1224:d83e339b4a1cbeb7ba3f39fbabce179786909a23`.
