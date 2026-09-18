# Java Debug Server

`microsoft/java-debug` implements server-side Java debugging. The page distinguishes that server from the VS Code debugger extension: this component exposes JDT Language Server (JDTLS) delegate commands and runs the protocol server; it does not describe VS Code debug UI or `launch.json` editing.

## JDTLS delegate commands

The plugin contributes `JavaDebugDelegateCommandHandler` to JDTLS's `org.eclipse.jdt.ls.core.delegateCommandHandler` extension point. Its registered commands include starting a debug session, resolving classpaths and main classes, validating launch configuration, updating debug settings, and resolving source/class-filter information. The handler starts the singleton `JavaDebugServer` for `vscode.java.startDebugSession` and returns its port; the other commands are handled by the server-side delegate implementations.

## Protocol-server path

`JavaDebugServer` creates a server socket, accepts connections, and creates a `ProtocolServer` for each connection with a JDT-backed provider context. `ProtocolServer` creates a `DebugAdapter` and dispatches protocol requests through it. `DebugAdapter` registers common initialization/launch handlers and debug-mode handlers for attach, breakpoints, stepping, stack/scopes/variables, evaluation, hot-code replace, completions, exception information, data breakpoints, and related requests; its no-debug mode has a narrower handler set.

## Provenance

This component entry was added while onboarding `microsoft/java-debug` after [PR #635](https://github.com/microsoft/java-debug/pull/635). The behavior above was verified against source commit `7a625c6ff35f95e92ce232fcf6f0af64b9ce715b`:

- [`com.microsoft.java.debug.plugin/plugin.xml`](https://github.com/microsoft/java-debug/blob/7a625c6ff35f95e92ce232fcf6f0af64b9ce715b/com.microsoft.java.debug.plugin/plugin.xml) — JDTLS delegate-command contribution and command IDs.
- [`JavaDebugDelegateCommandHandler`](https://github.com/microsoft/java-debug/blob/7a625c6ff35f95e92ce232fcf6f0af64b9ce715b/com.microsoft.java.debug.plugin/src/main/java/com/microsoft/java/debug/plugin/internal/JavaDebugDelegateCommandHandler.java) — command routing and debug-server startup.
- [`JavaDebugServer`](https://github.com/microsoft/java-debug/blob/7a625c6ff35f95e92ce232fcf6f0af64b9ce715b/com.microsoft.java.debug.plugin/src/main/java/com/microsoft/java/debug/plugin/internal/JavaDebugServer.java) — socket listener, per-connection protocol server, and JDT provider context.
- [`ProtocolServer`](https://github.com/microsoft/java-debug/blob/7a625c6ff35f95e92ce232fcf6f0af64b9ce715b/com.microsoft.java.debug.core/src/main/java/com/microsoft/java/debug/core/adapter/ProtocolServer.java) and [`DebugAdapter`](https://github.com/microsoft/java-debug/blob/7a625c6ff35f95e92ce232fcf6f0af64b9ce715b/com.microsoft.java.debug.core/src/main/java/com/microsoft/java/debug/core/adapter/DebugAdapter.java) — protocol dispatch and handler registration.
