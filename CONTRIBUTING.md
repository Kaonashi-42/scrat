# Contributing

## Commits

- Follow [Conventional Commits](https://www.conventionalcommits.org/): `type(scope): subject`.
- One short line only. No body.
- No `Authored-by`, `Co-Authored-By` or similar trailers.
- Use a type from the table in the [README](README.md#releases) — it decides the release bump.
  An unknown type releases nothing.
- Mark a breaking change with `!` (e.g. `feat!: drop legacy import`).

```
feat: add QIF import
fix(csv): reject amounts above plausibility ceiling
```

## Pull requests

- One logical change per PR. Unrelated work goes in separate PRs, each
  compiling and passing tests on its own.
- One commit per PR. Squash before opening.
- Title follows the same Conventional Commits format.
- Description is concise: what changed and why, a few lines at most.
- No `Authored-by`, `Co-Authored-By` or generated-by lines.
- `make check` passes before opening.
