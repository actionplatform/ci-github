# ci-github

Composite GitHub Actions for setup, check, release, publish and git-flow, one line each.

## Use

```yaml
steps:
  - uses: actions/checkout@v7
  - uses: actionplatform/ci-github/setup@v1
  - uses: actionplatform/ci-github/check@v1
```

The language is read from `platform.toml`. The logic lives in [ci-scripts](https://github.com/actionplatform/ci-scripts).

## Contributing

Read [CONTRIBUTING.md](https://github.com/actionplatform/action-platform/blob/master/CONTRIBUTING.md) first.
