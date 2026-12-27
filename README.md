# ci-github

Composite GitHub Actions for setup, check, release, publish and git-flow, one line each.

## Use

```yaml
steps:
  - uses: actions/checkout@v7
  - uses: actionplatform/ci-github/setup@v1
  - uses: actionplatform/ci-github/check@v1
```

## Pinning

Each action runs [ci-scripts](https://github.com/actionplatform/ci-scripts) at a commit SHA recorded in the action itself, so pinning ci-github to a commit SHA pins the scripts too. A newer ci-scripts reaches callers through a new ci-github release.

Every action accepts `scripts-ref` to choose another ref: a commit SHA, a tag or a branch.

```yaml
- uses: actionplatform/ci-github/check@v1
  with:
    scripts-ref: v1
```
