# Maven Extension

## Document and background-execution boundaries

The behavior below is verified in `microsoft/vscode-maven` at **`97b04f6632ad94186ccbe04df4be16a7b1e75f3e`**, merged through [PR #1221](https://github.com/microsoft/vscode-maven/pull/1221). It concerns the extension's document provider and Maven subprocesses, not a change to Java language-server project import. Build/workflow knowledge remains on [Maven for Java Build Pipelines](Maven-for-Java-Build-Pipelines).

### Workspace trust and document paths

- `MavenContentProvider.provideTextDocumentContent` accepts the `vscode-maven` scheme. For `dependencies` and `effective-pom` authorities, the query supplies the POM path. Before project lookup or content generation, it requires a trusted workspace and an absolute path belonging to a current workspace folder. Both POM and folder are resolved through `realpath`; the resolved POM must remain within that resolved folder and be a regular file. Thus symlink/junction escapes are rejected, while contained links and linked workspace roots remain supported. Trust is checked again after asynchronous validation. [1]
- These document checks apply even to warm effective-POM cache hits. In contrast, `local-repository` documents remain read-only file reads without the trust/path guard; unknown authorities return no content and do not launch Maven. The `maven.project.showDependencies` command is also registered through the trust-requiring command wrapper. [1][2]
- `executeInBackground` checks trust before executable resolution and again immediately before spawning, after any asynchronous launch guard. This covers dependency trees, effective-POM generation, profile lists, and plugin descriptions. The document-specific containment guard is optional at the raw utility layer: trusted raw callers without it do not inherit the document provider's workspace-path restrictions. [3]

### Launch revalidation and linked-project compatibility

For dependency documents and both registered-project and fallback effective-POM document routes, the provider passes a `beforeExecute` guard through to background execution. After executable resolution, that guard repeats trust, membership, realpath, containment, and regular-file checks, and compares the POM and workspace folder with their initially resolved locations. A changed location rejects the launch. [1][3][4]

The canonical paths are validation identities, not replacement execution paths. Maven still receives the original POM path through `-f`; project lookup, folder-scoped settings/environment, wrapper selection, working directory, diagnostics, and cache identity continue to use the original path context. This preserves linked projects' relative-path behavior. The recheck narrows filesystem races but does **not** atomically bind Maven's later file opens or protect mutable ancestors, wrappers, settings, or other build inputs. [1][3][4][7][8]

### Effective-POM cache and concurrency contract

- `rawEffectivePom` reads cached content when its recorded POM modification time matches, or when `cacheOnly` is requested. Such reads do not resolve an executable or run a launch guard, and remain possible for raw callers without workspace trust. Missing cached content may return `undefined`. This is distinct from opening an effective-POM document, whose initial provider validation still requires trust. [1][3]
- `EffectivePomProvider.getEffectivePom` shares in-flight work only when the `beforeExecute` function identity and normalized `cacheOnly` flag match. Incompatible requests wait for existing work to settle, then perform their own calculation; they do not inherit that work's result or failure. This prevents a guarded request from reusing differently guarded or unguarded in-flight generation. [5]
- Both effective-POM provider and project APIs can return `undefined`. Refresh errors propagate, calculation state is cleared after completion/failure, and `MavenProject.getEffectivePom` preserves `UserError` rather than replacing it with its generic calculation failure. [5][6]

## Troubleshooting and validation

For a trust rejection, use VS Code's **Manage Workspace Trust** only for projects you trust. For path rejection, check that the document references an existing regular file inside its workspace folder after link resolution. If the POM or workspace location changed, reopen the Maven document as the error directs. Do not interpret these checks as a race-free sandbox. [1][3][8]

Regression sources at the revision above:

- [7] `mavenTrust.test.ts` uses mocked filesystem, VS Code, and process dependencies to exercise restricted-mode rejection, invalid/escaping paths, link retargeting and trust revocation during asynchronous work, registered/fallback routes, multi-root original-path compatibility, read-only cache exceptions, and differently guarded in-flight work.
- [9] `effectivePomProvider.test.ts` checks matching-request sharing, incompatible guard/cache-mode serialization, failure isolation, guard failures, refresh recovery, and `undefined` results.

These are inspected test definitions, not evidence that tests ran here or that the merged change has been released or deployed.

## Immutable sources

All numbered references below belong to [microsoft/vscode-maven PR #1221](https://github.com/microsoft/vscode-maven/pull/1221), source commit [`97b04f6632ad94186ccbe04df4be16a7b1e75f3e`](https://github.com/microsoft/vscode-maven/commit/97b04f6632ad94186ccbe04df4be16a7b1e75f3e).

1. [src/contentProvider.ts — MavenContentProvider](https://github.com/microsoft/vscode-maven/blob/97b04f6632ad94186ccbe04df4be16a7b1e75f3e/src/contentProvider.ts)
2. [src/extension.ts — command registration](https://github.com/microsoft/vscode-maven/blob/97b04f6632ad94186ccbe04df4be16a7b1e75f3e/src/extension.ts)
3. [src/utils/mavenUtils.ts — rawEffectivePom, executeInBackground, MavenExecutionGuard](https://github.com/microsoft/vscode-maven/blob/97b04f6632ad94186ccbe04df4be16a7b1e75f3e/src/utils/mavenUtils.ts)
4. Guard forwarding: [src/handlers/dependency/showDependenciesHandler.ts — getDependencyTree](https://github.com/microsoft/vscode-maven/blob/97b04f6632ad94186ccbe04df4be16a7b1e75f3e/src/handlers/dependency/showDependenciesHandler.ts) and [src/utils/Utils.ts — getEffectivePom](https://github.com/microsoft/vscode-maven/blob/97b04f6632ad94186ccbe04df4be16a7b1e75f3e/src/utils/Utils.ts)
5. [src/explorer/EffectivePomProvider.ts — getEffectivePom, calculateEffectivePom](https://github.com/microsoft/vscode-maven/blob/97b04f6632ad94186ccbe04df4be16a7b1e75f3e/src/explorer/EffectivePomProvider.ts)
6. [src/explorer/model/MavenProject.ts — getEffectivePom](https://github.com/microsoft/vscode-maven/blob/97b04f6632ad94186ccbe04df4be16a7b1e75f3e/src/explorer/model/MavenProject.ts)
7. [test/unit/mavenTrust.test.ts](https://github.com/microsoft/vscode-maven/blob/97b04f6632ad94186ccbe04df4be16a7b1e75f3e/test/unit/mavenTrust.test.ts)
8. [README.md — Workspace Trust and race limitations](https://github.com/microsoft/vscode-maven/blob/97b04f6632ad94186ccbe04df4be16a7b1e75f3e/README.md#workspace-trust)
9. [test/unit/effectivePomProvider.test.ts](https://github.com/microsoft/vscode-maven/blob/97b04f6632ad94186ccbe04df4be16a7b1e75f3e/test/unit/effectivePomProvider.test.ts)
