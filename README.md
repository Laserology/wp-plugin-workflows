# WordPress plugin workflows

Reusable GitHub Actions workflows for Laserology WordPress plugin repositories.

This repository is the shared module. Consuming repositories keep thin caller
files in their own `.github/workflows/` directory and can add their own
workflows alongside them.

| File | Purpose |
| --- | --- |
| `wp-watch-shared.yml` | Checks the `Tested up to` values in one or more readmes, reconciles the tracking issue, and dispatches the bump workflow. |
| `opencode-bump-shared.yml` | Runs the OpenCode bump agent for a target WordPress version. |

The shared files only run when another workflow calls them (`on: workflow_call`).

## Why not a git submodule?

GitHub Actions only discovers workflow files directly in `.github/workflows/`, and reusable workflows are referenced as `owner/repo/.github/workflows/file.yml@ref`. A checked-out submodule is not part of that lookup, so a submodule cannot provide triggered workflows.

A submodule *can* hold a composite action (`action.yml`) if you only want to share steps, but for shared workflows with their own triggers, reusable workflows are the correct GitHub-native mechanism.

## Using these workflows from another repository

Add a thin caller to the other repository's `.github/workflows/` directory. The `uses` path points at this repository; `@v1` is the current tag.

### WordPress version watch

```yaml
name: WordPress version watch

on:
  schedule:
    - cron: '0 7 * * *'
  workflow_dispatch:

permissions:
  contents: read
  issues: write
  actions: write

jobs:
  watch:
    uses: Laserology/wp-plugin-workflows/.github/workflows/wp-watch-shared.yml@v1
    with:
      issue-title: 'WordPress compatibility check'
      readme-paths: |
        plugin-one/readme.txt
        plugin-two/readme.txt
      bump-workflow: opencode-bump.yml
```

### OpenCode bump

```yaml
name: OpenCode bump

on:
  workflow_dispatch:
    inputs:
      target:
        description: Target WordPress major.minor
        required: true
  issue_comment:
    types: [created]

permissions:
  contents: write
  issues: write
  pull-requests: write

jobs:
  opencode:
    uses: Laserology/wp-plugin-workflows/.github/workflows/opencode-bump-shared.yml@v1
    with:
      target: ${{ github.event.inputs.target || '' }}
      issue-title: 'WordPress compatibility check'
      trigger-command: '/oc'
      plugin-paths: |
        plugin-one
        plugin-two
      readme-paths: |
        plugin-one/readme.txt
        plugin-two/readme.txt
      model: opencode-go/deepseek-v4.1-flash
      timeout-minutes: '30'
    secrets: inherit
```

The bump caller must exist in the consuming repository because `wp-watch-shared.yml` dispatches it by file name (`opencode-bump.yml` by default). The caller's `workflow_dispatch` input must be named `target`.

## Inputs

### `wp-watch-shared.yml`

| Input | Default | Notes |
| --- | --- | --- |
| `issue-title` | `WordPress compatibility check` | Title used to find/create/close the tracking issue. |
| `readme-paths` | `readme.txt` | Newline-separated readmes. The oldest `Tested up to` value is compared with WordPress. |
| `bump-workflow` | `opencode-bump.yml` | Caller workflow dispatched when a bump is needed. |

### `opencode-bump-shared.yml`

| Input | Default | Notes |
| --- | --- | --- |
| `target` | `''` | Target WordPress major.minor. Empty when triggered by a comment. |
| `issue-title` | `WordPress compatibility check` | Tracking issue title. |
| `trigger-command` | `/oc` | Maintainer comment that starts the bump. |
| `plugin-paths` | `.` | Newline-separated plugin directories to install in the test site. |
| `readme-paths` | `readme.txt` | Newline-separated readmes the agent updates. |
| `test-command` | `''` | Optional project-specific check command. |
| `model` | `opencode-go/deepseek-v4.1-flash` | OpenCode model. |
| `timeout-minutes` | `30` | OpenCode action timeout. |

## Secrets and permissions

- `opencode-bump-shared.yml` requires the `OPENCODE_API_KEY` secret. The caller uses `secrets: inherit`, so each consuming repository (or its organisation) must provide it.
- Callers must grant the permissions shown in the templates above. A called workflow cannot grant more permissions than its caller has.
- Pin `uses:` to a tag or, preferably, a full commit SHA in production. A full SHA protects against a moved tag.

## Versioning

`v1` is the current tag. For breaking changes, create a new tag (for example `v2`) and leave `v1` in place for existing consumers. For the tightest supply-chain protection, pin `uses:` to a full commit SHA instead of a tag.
