# workflows

GitHub Actions workflows shared by my repos, so an action is updated once here instead of once in every repo.

Each repo keeps a short workflow of its own that says when to run and calls one of these:

| Workflow                                               | What it does                                                                 |
| ------------------------------------------------------ | ---------------------------------------------------------------------------- |
| [release-please](.github/workflows/release-please.yml) | Opens the release pull request, and makes the release once it's merged       |
| [deploy-please](.github/workflows/deploy-please.yml)   | Builds a release, or main, and puts it on GitHub Pages                       |
| [update-please](.github/workflows/update-please.yml)   | Updates npm dependencies, fixes what npm audit can, and opens a pull request |

## Using them

Point at a version tag, not `main`, so a change here only reaches a repo when it's ready:

```yaml
uses: druewilding/workflows/.github/workflows/release-please.yml@v1
```

The calling workflow has to grant the permissions the shared one needs. It can't get more than its caller has. Secrets are passed on by name.

### Release please

Run it by hand when you're ready. Merging its pull request runs it again, which makes the release.

```yaml
name: Release please

on:
  workflow_dispatch:
  pull_request:
    types: [closed]
    branches: [main]

permissions:
  contents: write
  pull-requests: write

jobs:
  release-please:
    uses: druewilding/workflows/.github/workflows/release-please.yml@v1
    secrets:
      RELEASE_PLEASE_TOKEN: ${{ secrets.RELEASE_PLEASE_TOKEN }}
```

It only acts on a pull request event when that pull request is a merged release please one, so closing other pull requests does nothing.

For settings kept at the root rather than in `.github`, as in the portfolio:

```yaml
with:
  config-file: release-please-config.json
  manifest-file: .release-please-manifest.json
```

### Deploy please

A new release deploys itself. Run it by hand to deploy the latest release again, name an older one to roll back, or name `main` to deploy it without a release.

```yaml
name: Deploy please

on:
  release:
    types: [created]
  workflow_dispatch:
    inputs:
      version:
        type: string
        description: Release to deploy, or main (leave empty for the latest release)
        required: false

permissions:
  contents: read
  pages: write
  id-token: write

jobs:
  deploy-please:
    uses: druewilding/workflows/.github/workflows/deploy-please.yml@v1
    with:
      version: ${{ inputs.version }}
```

By default it runs `npm ci` and `npm run build`, and deploys `dist`. Change that with `build` and `path`:

```yaml
with:
  version: ${{ inputs.version }}
  build: |
    npm ci
    npm run lint:check
    npm test
    npm run build
```

For a Jekyll site, set `jekyll`. It builds with the gems in the repo's `Gemfile.lock`, so the live site uses the same Jekyll as you do locally:

```yaml
with:
  version: ${{ inputs.version }}
  jekyll: true
```

It uses the latest Ruby 3.3, or the version given by `ruby-version`.

The shared workflow already keeps to one deployment at a time (the `pages` concurrency group). Don't add the same group to the calling workflow, or the two wait for each other forever.

Before the first deploy, in the repo's settings:

- **Pages → Source:** GitHub Actions.
- **Environments → github-pages → Deployment branches and tags:** add a **tag** rule for `v*`, so releases can deploy.

### Update please

Once a month, or by hand to choose how far to go.

```yaml
name: Update please

on:
  workflow_dispatch:
    inputs:
      target:
        type: choice
        description: Target versions to upgrade to
        required: true
        options:
          - latest
          - minor
          - patch
      package-filter:
        type: string
        description: Which packages to upgrade
        default: "*"
  schedule:
    - cron: "0 0 20 * *"

permissions:
  contents: read

jobs:
  update-please:
    uses: druewilding/workflows/.github/workflows/update-please.yml@v1
    with:
      target: ${{ inputs.target }}
      package-filter: ${{ inputs.package-filter }}
    secrets:
      UPDATE_PLEASE_TOKEN: ${{ secrets.UPDATE_PLEASE_TOKEN }}
```

It uses Node.js 24, or the version in a file named by `node-version-file`, e.g. `.node-version`.

## Making a new version

Changes that don't break any caller move the `v1` tag forward:

```sh
git tag -f v1
git push -f origin v1
```

A change that needs callers to change too gets a new tag, `v2`, and each repo moves to it when it's ready.
