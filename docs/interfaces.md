# Amen Console Interfaces

This document defines the architectural boundaries for `@dashkite/amen-console`.
For complete usage guides and configuration details, read [Reference](reference.md) and [Technical Notes](technical-notes.md).

## Public Interface

The public interface contains the programmatic entry points exported via `@dashkite/amen-console` (`package.json` `exports["."]`), the `amen` CLI supervisor executable (`package.json` `bin.amen`), and the parent-child IPC event protocol connecting supervised child runs to the interactive TUI.
Callers, CLI arguments, environment variables, and incoming async event iterators or IPC messages at this boundary are untrusted.
Public entry points MUST validate preconditions and handle untrusted error payloads safely.

- **Programmatic Reporter Exports (`src/index.coffee`)**:
  - `default` (`print`): Executes and reports an `@dashkite/amen` async-iterable test tree (or legacy `[description, result]` tuple) using `options.mode` (`"tui"` or `"stream"`), automatic environment detection (`CI`, `process.stdout.isTTY`, `npm_lifecycle_event === "test"`), or `AMEN_IPC === "true"` child forwarding. Sets `process.exitCode = 1` when failures occur in streaming or legacy mode.
  - `renderBlessedTUI`: Renders an interactive `neo-blessed` terminal tree, progress bar, failure stack trace inspector, and keyboard shortcut bar (`renderBlessedTUI(iterator, target, options = {})`), invoking optional external controller callbacks (`options.onRerun`, `options.onToggleWatch`, `options.isWatchActive`, `options.onExit`) and tearing down the Blessed screen cleanly if `iterator` throws.
- **CLI Supervisor Executable (`bin/amen.js` -> `src/cli.coffee`)**:
  - `amen [--watch | -w] <test-file>`: Validates that `<test-file>` is provided and exists on disk (exiting with status `1` on invalid arguments), forks `<test-file>` with `AMEN_IPC="true"` and `--enable-source-maps`, optionally watches `src/`, `test/`, and the test directory via `chokidar`, and drives `renderBlessedTUI` over a `@dashkite/river` `ReactorQueue`.
- **Parent-Child IPC Event Protocol (`AMEN_IPC="true"`)**:
  - Child `print` invocations serialize and send `{ type: "suite:start", tree, total }` followed by `{ type, testPath, error }` messages (`error` normalized to `{ message, stack }` or `null`) over Node.js `process.send`, which the parent `amen` CLI reconstructs and enqueues into `renderBlessedTUI`.

*(Note: `src/cli.coffee` consumes `renderBlessedTUI` from the public `src/index.coffee` surface and `@dashkite/amen-console` defines no separate internal-only cross-module exports, so `## Internal Interfaces` is intentionally omitted.)*

## Boundary Evolution

Boundaries are fluid during active development.
Authors MAY adjust boundaries provided they update the Contract Triad in lockstep:
1. Code: Add boundary precondition checks (or callback/message validation for external protocols) when promoting to public, or remove defensive guards when demoting to internal.
2. Tests: Update boundary rejection tests and postcondition assertions in the corresponding test module.
3. Documentation: Update both `docs/interfaces.md` and `docs/reference.md`.
