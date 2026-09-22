# Maven for Java build pipelines

## Azure Pipelines JDK

The Maven for Java Azure Pipelines use JDK 25 for the affected validation, CI build, nightly, and release-candidate build jobs:

- `.azure-pipelines/ci.yml` downloads and installs the Microsoft JDK 25 Linux archive before the CFS-validation and non-pull-request build-plugin jobs.
- `.azure-pipelines/nightly.yml` and `.azure-pipelines/rc.yml` download and install the Microsoft JDK 25 Windows archive before `npm run build-plugin`.

This is pipeline configuration only; it does not establish a product runtime requirement or a release/deployment state.

## GitHub Actions UI-test workflow

At the cited source revision, `.github/workflows/ci.yml` pins `actions/setup-java` to `de7274f081f381c8f8158605e0321c36c376e2e6` (`v6.0.1`) for the Temurin JDK 25 setup steps in both the build and autotest jobs. This records workflow configuration only; it does not show that a CI run completed.

## Evidence

- Source: [`microsoft/vscode-maven` PR #1218](https://github.com/microsoft/vscode-maven/pull/1218), merged commit [`28b44ea9bf2fe5b9cfee172131961db60bf8eff9`](https://github.com/microsoft/vscode-maven/commit/28b44ea9bf2fe5b9cfee172131961db60bf8eff9).
- Configured files at that commit: [CI](https://github.com/microsoft/vscode-maven/blob/28b44ea9bf2fe5b9cfee172131961db60bf8eff9/.azure-pipelines/ci.yml), [nightly](https://github.com/microsoft/vscode-maven/blob/28b44ea9bf2fe5b9cfee172131961db60bf8eff9/.azure-pipelines/nightly.yml), and [RC](https://github.com/microsoft/vscode-maven/blob/28b44ea9bf2fe5b9cfee172131961db60bf8eff9/.azure-pipelines/rc.yml).
- GitHub Actions update: [`microsoft/vscode-maven` PR #1219](https://github.com/microsoft/vscode-maven/pull/1219), merged commit [`280b2b905e53f8361cb52da93d84697b85893e13`](https://github.com/microsoft/vscode-maven/commit/280b2b905e53f8361cb52da93d84697b85893e13), [`.github/workflows/ci.yml`](https://github.com/microsoft/vscode-maven/blob/280b2b905e53f8361cb52da93d84697b85893e13/.github/workflows/ci.yml).
