<p align="center">
  <img src="https://raw.githubusercontent.com/actionplatform/action-platform/master/docs/assets/icon.svg" alt="Action Platform" width="120">
</p>

<h1 align="center">ci-github</h1>

<p align="center">
  <strong>Composite GitHub Actions for setup, check, release, publish and git-flow — one line each.</strong>
</p>

<p align="center">
  <a href="https://github.com/actionplatform/ci-github/releases"><img alt="release" src="https://img.shields.io/github/v/release/actionplatform/ci-github?style=flat-square&logo=github&label=release&color=2ea44f"></a>
  <a href="https://github.com/actionplatform/ci-github/actions/workflows/test.yml"><img alt="test" src="https://img.shields.io/github/actions/workflow/status/actionplatform/ci-github/test.yml?branch=main&style=flat-square&logo=githubactions&logoColor=white&label=test"></a>
</p>

---

Every repository ends up with its own copy of the same workflow: install the toolchain, restore dependencies, lint, test, check the PR title and branch, bump the version on a tag. **ci-github** turns that copy into six one-line steps. Each action is a thin wrapper; the logic lives in [ci-scripts](https://github.com/actionplatform/ci-scripts), which the action fetches at `v1` as one archive, so every script comes from the same release. Fix it once, move `v1`, and every project picks it up.

## What you get

| Action | Does |
|--------|------|
| `actionplatform/ci-github/setup@v1` | toolchain (`setup-python`, `setup-go`, …) + dependencies, language from `platform.toml` (python, go, node, php, java, rust, ruby, csharp, elixir, swift, scala) |
| `actionplatform/ci-github/check@v1` | lint, format, tests |
| `actionplatform/ci-github/release@v1` | `LAST_VERSION` + version constants from the tag, commit back |
| `actionplatform/ci-github/publish@v1` | build + publish a library for `registry` (the scope the platform deploys to) — the platform dispatches the workflow with `version` and `registry` |
| `actionplatform/ci-github/conventional-commit@v1` | Conventional Commits 1.0.0 on the PR range |
| `actionplatform/ci-github/gitflow@v1` | PR branch name and target follow git-flow |

## Quickstart

```yaml
steps:
  - uses: actions/checkout@v7
  - uses: actionplatform/ci-github/setup@v1
  - uses: actionplatform/ci-github/check@v1
```

The language is read from `platform.toml`; every action takes `language` to override it.

### Inputs

| Action | Input | Default | Meaning |
|--------|-------|---------|---------|
| `setup` | `language` | from `platform.toml` | python, go, node, php, java, kotlin, rust, ruby, csharp, elixir, swift, scala |
| | `install` | `true` | install dependencies |
| `check` | `language` | from `platform.toml` | override the language |
| `release` | `tag` | `github.ref_name` | tag being released |
| | `files` | — | extra files where version constants are rewritten (space separated) |
| | `token` | `github.token` | token with `contents: write` |
| `publish` | `version` | required | the release to publish, without the `v` prefix |
| | `registry` | required | the scope's name (`pypi`, `testpypi`, `npm`, `npm-next`, …) |
| | `language` | from `platform.toml` | override the language |
| | `pypi-token` | — | PyPI API token; empty means trusted publishing |
| | `npm-token` | — | npm token; empty means npm trusted publishing |
| `conventional-commit` | `base` | the PR base | base ref to diff against |
| | `types` | `feat\|fix\|docs\|style\|refactor\|perf\|test\|build\|ci\|chore\|revert` | allowed types, pipe separated |
| `gitflow` | `head` | the PR head | source branch |
| | `base` | the PR base | target branch |
| | `default_branch` | the repository default | repository default branch |

`setup` outputs `language`; `release` outputs `version` (without the `v`).

## Publish

`publish` runs ci-scripts `publish.sh` for the project language. PyPI and npm use trusted publishing unless `pypi-token` / `npm-token` is given: grant the job `id-token: write`. Other registries read their usual variable from the job's `env`: `CARGO_REGISTRY_TOKEN`, `GEM_HOST_API_KEY`, `NUGET_API_KEY`, `HEX_API_KEY`, the sbt-ci-release `SONATYPE_*` / `PGP_*`, or the build's own Maven / Gradle credentials. Swift has no registry; go and php need no upload.

```yaml
name: Publish
on:
  workflow_dispatch:
    inputs:
      version:
        required: true
      registry:
        required: true
jobs:
  publish:
    runs-on: ubuntu-latest
    environment: pypi
    permissions:
      contents: read
      id-token: write
    steps:
      - uses: actions/checkout@v7
      - uses: actionplatform/ci-github/setup@v1
      - uses: actionplatform/ci-github/publish@v1
        with:
          version: ${{ inputs.version }}
          registry: ${{ inputs.registry }}
```

A composite action cannot declare a GitHub Environment; the calling job does. With `environment: pypi` on the job, the OIDC token used by the PyPI step carries the environment, so the PyPI trusted publisher can be pinned to Environment name `pypi`. Once the publisher requires it, a job without the environment cannot publish.

## Toolchains

| Language | Installed with | Version from |
|----------|----------------|--------------|
| `python` | `actions/setup-python` | `.python-version`, `.tool-versions`, `pyproject.toml` (`requires-python`), else 3.14 |
| `go` | `actions/setup-go` | `go.mod` (`go`, `toolchain`), else the latest stable |
| `node` | `actions/setup-node` | `.nvmrc`, `.node-version`, `.tool-versions`, `package.json` (`volta`, `engines`, `devEngines`), else the latest LTS |
| `php` | `shivammathur/setup-php` + Composer | `.php-version`, else `composer.json` (`config.platform.php`, then the lower bound of `require.php`), else PHP 8.6 |
| `java`, `kotlin` | `actions/setup-java` (Temurin), `gradle/actions/setup-gradle` for Gradle builds | `.java-version`, `.tool-versions`, `.sdkmanrc`, else Java 25; Gradle from `gradlew`, else the current release |
| `scala` | `actions/setup-java` (Temurin) + `sbt/setup-sbt` | Java as above; sbt from `project/build.properties` |
| `rust` | `dtolnay/rust-toolchain` (rustfmt, clippy) | `rust-toolchain.toml` / `rust-toolchain` channel, else stable |
| `ruby` | `ruby/setup-ruby` (bundler cache) | `.ruby-version`, `.tool-versions`, `mise.toml`, else the latest stable |
| `csharp` | `actions/setup-dotnet` | `global.json`, else .NET 10 |
| `elixir` | `erlef/setup-beam` | `.tool-versions`, else Elixir 1.20 on OTP 28 |
| `swift` | `vapor/swiftly-action` | `.swift-version`, else 6.4 |

Swift has no toolchain for `ubuntu-latest` (Ubuntu 26.04) yet: run swift jobs on `ubuntu-24.04`.

## Check names the platform requires

The platform requires the checks `gitflow` and `conventional-commit` on pull requests into `main`, `master` and `develop`. A composite action cannot name the job that calls it, so the caller's job id and `name:` must be exactly these:

```yaml
name: Git-flow
on:
  pull_request:
    branches: ["main", "master", "develop"]
jobs:
  gitflow:
    name: gitflow
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actionplatform/ci-github/gitflow@v1
```

```yaml
name: Conventional commit
on:
  pull_request:
    branches: ["main", "master", "develop"]
jobs:
  conventional-commit:
    name: conventional-commit
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          fetch-depth: 0
      - uses: actionplatform/ci-github/conventional-commit@v1
```

## How it fits in Action Platform

[Action Platform](https://github.com/actionplatform/action-platform) generates projects from [templates](https://github.com/actionplatform/templates); with `ci = "github"` their workflows are these actions. The platform dispatches the publish workflow with `version` and `registry` when a release is deployed to a scope, and requires the two checks above on pull requests. Siblings for other CI systems share the same [ci-scripts](https://github.com/actionplatform/ci-scripts): [ci-gitlab](https://github.com/actionplatform/ci-gitlab), [ci-bitbucket](https://github.com/actionplatform/ci-bitbucket), [ci-jenkins](https://github.com/actionplatform/ci-jenkins).

Tag `vX.Y.Z`; `v1` floats to the latest.

## Contributing

Read [CONTRIBUTING.md](https://github.com/actionplatform/action-platform/blob/master/CONTRIBUTING.md) in the main repository first — git-flow branches, Conventional Commits, one pull request per change. Vulnerabilities go through [SECURITY.md](https://github.com/actionplatform/action-platform/blob/master/SECURITY.md), never through a public issue.
