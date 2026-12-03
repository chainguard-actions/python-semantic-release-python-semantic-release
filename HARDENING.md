<!-- markdownlint-disable -->

# Hardening Report: python-semantic-release--python-semantic-release/v10.6.2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **python-semantic-release--python-semantic-release/v10.6.2** was hardened automatically. 0 finding(s) were identified and resolved across 1 iteration(s).

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection

**Notes:**

src/gh_action/action.sh no longer runs semantic-release through `eval`. The script now builds an argument array and calls `"$PSR_VENV_BIN/semantic-release" "${ROOT_OPTIONS[@]}" version "${ARGS[@]}"` directly. Nothing has been run or tested; the changes were checked by reading the script.

- **No more eval:** `explicit_run_cmd` drops the empty entries that unset true/false inputs leave behind (upstream's re-parse dropped those too). It prints the command with `printf %q` and then runs the array as-is.
- **Flags and values are separate words:** `--build-metadata`, `--prerelease-token` and `--config` are each passed as their own argument, followed by the value. A value like `x;curl ...|sh` or `$(cmd)` now reaches semantic-release as plain text and is never run by the shell.
- **config_file behaves as before:** spaces are still removed from it before use, as upstream did.
- **Removed:** the `CMD_ARGS` string-joining step.

One small behaviour change: under upstream's eval, a `build_metadata` or `prerelease_token` value containing spaces or quotes was split or unquoted by the shell. Each is now always passed as exactly one argument. Both inputs are meant to hold a single value, so this shouldn't affect normal use.

The image is `python:3.14-slim-trixie`, which includes bash, so the `#!/bin/bash` shebang and bash arrays work there. The `eval "$(ssh-agent -s)"` line is unchanged because it only evaluates ssh-agent's own output, not any input.

