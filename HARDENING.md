<!-- markdownlint-disable -->

# Hardening Report: python-semantic-release--python-semantic-release/v10.6.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **python-semantic-release--python-semantic-release/v10.6.1** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

The Docker action's entrypoint script (src/gh_action/action.sh, which the Dockerfile's exec-form ENTRYPOINT runs) passes workflow-controlled inputs through eval. explicit_run_cmd() runs `eval "$cmd"` (line 11). It is called at line 189 as `explicit_run_cmd "$PSR_VENV_BIN/semantic-release $CMD_ARGS"`. CMD_ARGS (line 182) is built from ARGS, which holds raw input values: `ARGS+=("--build-metadata $INPUT_BUILD_METADATA")` and `ARGS+=("--prerelease-token $INPUT_PRERELEASE_TOKEN")`. These values are never sanitized, so shell metacharacters in the build_metadata or prerelease_token inputs (`;`, `$(...)`, backticks, `|`) run inside the container, which also holds GH_TOKEN. Fix: build the command as a bash array and run it directly ("$PSR_VENV_BIN/semantic-release" "${ROOT_OPTIONS[@]}" version "${ARGS[@]}") with each option and value as separate array elements, instead of eval on a flattened string.

Locations:

- `src/gh_action/action.sh:11`
- `src/gh_action/action.sh:189`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection

**Notes:**

src/gh_action/action.sh: removed eval from explicit_run_cmd (now prints the command and runs "$@"). The semantic-release command is built as a bash array: ROOT_OPTIONS, then 'version', then ARGS, with empty entries dropped. --build-metadata, --prerelease-token and --config are each added as a flag followed by its value as separate elements. As upstream did, spaces are still stripped from config_file. The shebang stays #!/bin/bash, as upstream had it.

