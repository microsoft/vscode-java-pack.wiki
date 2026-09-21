# Maven for Java build pipelines

## Azure Pipelines JDK

The Maven for Java Azure Pipelines use JDK 25 for the affected validation, CI build, nightly, and release-candidate build jobs:

- `.azure-pipelines/ci.yml` downloads and installs the Microsoft JDK 25 Linux archive before the CFS-validation and non-pull-request build-plugin jobs.
- `.azure-pipelines/nightly.yml` and `.azure-pipelines/rc.yml` download and install the Microsoft JDK 25 Windows archive before `npm run build-plugin`.

This is pipeline configuration only; it does not establish a product runtime requirement or a release/deployment state.

## Evidence

- Source: [`microsoft/vscode-maven` PR #1218](https://github.com/microsoft/vscode-maven/pull/1218), merged commit [`28b44ea9bf2fe5b9cfee172131961db60bf8eff9`](https://github.com/microsoft/vscode-maven/commit/28b44ea9bf2fe5b9cfee172131961db60bf8eff9).
- Configured files at that commit: [CI](https://github.com/microsoft/vscode-maven/blob/28b44ea9bf2fe5b9cfee172131961db60bf8eff9/.azure-pipelines/ci.yml), [nightly](https://github.com/microsoft/vscode-maven/blob/28b44ea9bf2fe5b9cfee172131961db60bf8eff9/.azure-pipelines/nightly.yml), and [RC](https://github.com/microsoft/vscode-maven/blob/28b44ea9bf2fe5b9cfee172131961db60bf8eff9/.azure-pipelines/rc.yml).
