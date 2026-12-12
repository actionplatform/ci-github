# ci-github

Composite GitHub Actions for setup, check, release, publish and git-flow, one line each.

## Use

```yaml
steps:
  - uses: actions/checkout@v7
  - uses: actionplatform/ci-github/setup@v1
  - uses: actionplatform/ci-github/check@v1
```
