# PsScriptAnalyzer

A [Dagger](https://dagger.io) module that lints PowerShell scripts with
[PSScriptAnalyzer](https://github.com/PowerShell/PSScriptAnalyzer).

## Functions

| Function | Description                                                        |
| -------- | ------------------------------------------------------------------ |
| `check`  | Run PSScriptAnalyzer on every visible PowerShell script (a `@check`). |
| `base`   | The container with PowerShell and PSScriptAnalyzer installed.      |

## Usage

Install the module in your workspace:

```sh
dagger install github.com/dagger/PsScriptAnalyzer
```

Run the check:

```sh
dagger check                    # run every check in the workspace
dagger check ps-analyzer:check  # just the PSScriptAnalyzer check
```

## Working directory awareness

Script discovery finds `**/*.ps1`, `**/*.psm1`, and `**/*.psd1` at or below
your current working directory, so running from a subdirectory checks only
that subtree.

## Settings

- **`version`** (default `1.22.0`): the PSScriptAnalyzer version to install.
- **`exclude`**: PowerShell script paths to exclude from checking.
- **`includeExtraFiles`** (default `[]`): extra non-PowerShell file paths to
  include for scripts that need project context.
