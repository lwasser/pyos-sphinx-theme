# GitHub Action Updates

Our workflows live in `.github/workflows/`. We use GitHub's
[workflow dependency lockfile](https://gh.io/actions-lockfile)
(`.github/workflows/actions.lock`) so every action, including its
transitive dependencies, resolves to a known commit.

Don't edit `actions.lock` by hand. Generate and update it with the
[`gh actions-lock`](https://github.com/github/gh-actions-lock) CLI
extension.

## Install the extension

```bash
gh extension install github/gh-actions-lock
```

## After you change a workflow

1. Use precise version tags (for example `actions/checkout@v7.0.1`)
   instead of floating refs like `@main` or `@master`.
2. Refresh the lockfile:

   ```bash
   gh actions-lock
   ```

3. Confirm the lockfile still matches the workflows:

   ```bash
   gh actions-lock --verify
   ```

CI runs the same verify step on every pull request. See the
**GitHub Actions Security** job in `.github/workflows/build.yml`.

## Dependabot updates

Dependabot checks our actions daily and opens a pull request when a new
version is available. In those pull requests, run `gh actions-lock` so
`actions.lock` stays in sync, then commit the workflow and lockfile
changes together.
