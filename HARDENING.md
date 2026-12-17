<!-- markdownlint-disable -->

# Hardening Report: taiki-e--setup-cross-toolchain-action/v1.46.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **taiki-e--setup-cross-toolchain-action/v1.46.1** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

The composite step in action.yml runs main.sh, and main.sh writes workflow-controlled values to $GITHUB_ENV without removing newlines first. Examples: `printf 'CARGO_BUILD_TARGET=%s\n' "${target}" >>"${GITHUB_ENV}"` (line 1543), where target comes straight from INPUT_TARGET (inputs.target) and is not checked against the rustup target list on the build-std path. `printf 'LD_LIBRARY_PATH=%s\n' "...${LD_LIBRARY_PATH:+...}"` (line 290) forwards the LD_LIBRARY_PATH inherited from the calling workflow. QEMU_LD_PREFIX (line 1289) and the `cat >>"${GITHUB_ENV}" <<EOF` blocks (e.g. line 301) also interpolate ${target}. If a value contains a newline, the caller can inject extra environment variables such as LD_PRELOAD into later steps. Fix: strip newlines right before each write, e.g. `safe=$(printf '%s' "$target" | tr -d '\n\r')`, or reject a target containing characters outside [A-Za-z0-9._@-].

Locations:

- `main.sh:1543`
- `main.sh:290`
- `main.sh:1289`
- `main.sh:301`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

main.sh now checks inputs.target as soon as it reads it, before any other code touches it. A target containing anything outside [A-Za-z0-9._@/+-] stops the run with an error. That rules out newlines in target and in everything built from it: target_upper/lower, sysroot_dir, qemu_arch, api_level and sys_version. That covers the GITHUB_ENV heredocs and printf writes. Newlines are also stripped at three writes: LD_LIBRARY_PATH (also forwards the value inherited from the calling workflow), QEMU_LD_PREFIX and CARGO_BUILD_TARGET. The heredoc writes themselves were not edited; they rely on the target check. Nothing was run or tested. The allowed set includes '/' and '+' so a target given as a path is not rejected; neither character can add a line to $GITHUB_ENV.

