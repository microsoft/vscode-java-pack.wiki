# Java Project Manager

## Purpose and boundaries

`microsoft/vscode-java-dependency` provides the Java Projects tree and project/library-management UI in VS Code. `DependencyExplorer` creates the `javaProjectExplorer` tree with `DependencyDataProvider`; it also reveals selected resources through the project data returned by the language-server command bridge. This is presentation and extension-side orchestration, not JDTLS project import or dependency resolution.

Referenced-library commands update the `java.project.referencedLibraries` configuration through `Settings`; an explicit refresh then invokes the JDTLS-side `java.project.refreshLib` command for the default workspace folder. A configuration change should therefore not be treated as proof that a server refresh or build-tool resolution succeeded.

## Extension–language-server boundary

`LanguageServerApiManager` activates `redhat.java`, observes server readiness and classpath/project-import events, and refreshes or progressively adds tree data as appropriate. The `Jdtls` namespace sends project, package, path, library-refresh, main-class, dependency, and JAR-generation requests through the Java language client's workspace-command bridge.

The bundled JDTLS extension contributes delegate commands including `java.project.list`, `java.project.refreshLib`, `java.getPackageData`, `java.resolvePath`, `java.project.getMainClasses`, and `java.project.generateJar`, plus a `jdt://jarentry/.*` content provider. Those handlers run in JDTLS; they are distinct from the VS Code tree renderer.

## CI build runtime

At source commit [`fadfec5fa6bfd6f84d79ff5e60b6d18561871ea0`](https://github.com/microsoft/vscode-java-dependency/tree/fadfec5fa6bfd6f84d79ff5e60b6d18561871ea0), merged by [PR #1100](https://github.com/microsoft/vscode-java-dependency/pull/1100), GitHub Actions CI and E2E workflows use Temurin JDK 25. Azure CFS validation/CI uses Java 25, while the Windows nightly and RC pipelines download Microsoft JDK 25 and install it as Java 25 before building. This is CI/build-environment configuration, not a statement of an end-user runtime requirement, release status, or deployment.

## Sources

Verified at source commit [`1864fba4d145876808fe557a8dce82e45400e353`](https://github.com/microsoft/vscode-java-dependency/tree/1864fba4d145876808fe557a8dce82e45400e353), merged by [PR #1098](https://github.com/microsoft/vscode-java-dependency/pull/1098):

- [`src/views/dependencyExplorer.ts`](https://github.com/microsoft/vscode-java-dependency/blob/1864fba4d145876808fe557a8dce82e45400e353/src/views/dependencyExplorer.ts) (`DependencyExplorer`)
- [`src/controllers/libraryController.ts`](https://github.com/microsoft/vscode-java-dependency/blob/1864fba4d145876808fe557a8dce82e45400e353/src/controllers/libraryController.ts) (`LibraryController`)
- [`src/languageServerApi/languageServerApiManager.ts`](https://github.com/microsoft/vscode-java-dependency/blob/1864fba4d145876808fe557a8dce82e45400e353/src/languageServerApi/languageServerApiManager.ts) (`LanguageServerApiManager`)
- [`src/java/jdtls.ts`](https://github.com/microsoft/vscode-java-dependency/blob/1864fba4d145876808fe557a8dce82e45400e353/src/java/jdtls.ts) (`Jdtls`)
- [`jdtls.ext/com.microsoft.jdtls.ext.core/plugin.xml`](https://github.com/microsoft/vscode-java-dependency/blob/1864fba4d145876808fe557a8dce82e45400e353/jdtls.ext/com.microsoft.jdtls.ext.core/plugin.xml)

CI runtime verified at source commit [`fadfec5fa6bfd6f84d79ff5e60b6d18561871ea0`](https://github.com/microsoft/vscode-java-dependency/tree/fadfec5fa6bfd6f84d79ff5e60b6d18561871ea0), merged by [PR #1100](https://github.com/microsoft/vscode-java-dependency/pull/1100):

- GitHub Actions: [`.github/workflows/linux.yml`](https://github.com/microsoft/vscode-java-dependency/blob/fadfec5fa6bfd6f84d79ff5e60b6d18561871ea0/.github/workflows/linux.yml), [`.github/workflows/macOS.yml`](https://github.com/microsoft/vscode-java-dependency/blob/fadfec5fa6bfd6f84d79ff5e60b6d18561871ea0/.github/workflows/macOS.yml), [`.github/workflows/windows.yml`](https://github.com/microsoft/vscode-java-dependency/blob/fadfec5fa6bfd6f84d79ff5e60b6d18561871ea0/.github/workflows/windows.yml), and [`.github/workflows/e2eUI.yml`](https://github.com/microsoft/vscode-java-dependency/blob/fadfec5fa6bfd6f84d79ff5e60b6d18561871ea0/.github/workflows/e2eUI.yml)
- Azure Pipelines: [`.azure-pipelines/ci.yml`](https://github.com/microsoft/vscode-java-dependency/blob/fadfec5fa6bfd6f84d79ff5e60b6d18561871ea0/.azure-pipelines/ci.yml), [`.azure-pipelines/nightly.yml`](https://github.com/microsoft/vscode-java-dependency/blob/fadfec5fa6bfd6f84d79ff5e60b6d18561871ea0/.azure-pipelines/nightly.yml), and [`.azure-pipelines/rc.yml`](https://github.com/microsoft/vscode-java-dependency/blob/fadfec5fa6bfd6f84d79ff5e60b6d18561871ea0/.azure-pipelines/rc.yml)
