# ci-github

Composite GitHub Actions for setup, check, release, publish and git-flow, one line each.

## Use

```yaml
steps:
  - uses: actions/checkout@v7
  - uses: actionplatform/ci-github/setup@v1
    with:
      language: python
  - uses: actionplatform/ci-github/check@v1
    with:
      language: python
```

`setup`, `check` and `publish` take `language`: python, go, node, php, java, kotlin, rust, ruby, csharp, elixir, swift or scala. Without it `setup` and `check` do nothing and `publish` fails. `check` also takes `type`: `docs` builds the MkDocs site instead of the checks of the language. The workflows of a generated app carry both values.

## Pinning

Each action runs [ci-scripts](https://github.com/actionplatform/ci-scripts) at a commit SHA recorded in the action itself, so pinning ci-github to a commit SHA pins the scripts too. A newer ci-scripts reaches callers through a new ci-github release.

Every action accepts `scripts-ref` to choose another ref: a commit SHA, a tag or a branch.

```yaml
- uses: actionplatform/ci-github/check@v1
  with:
    scripts-ref: v1
```
