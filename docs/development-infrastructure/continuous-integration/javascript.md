---
id: javascript
title: Javascript
description: "JavaScript and Node continuous integration for FINOS: npm, yarn, GitHub Actions, and testing for front-end and back-end open source in the foundation."
---

In the last decade, Javascript (JS) has been increasingly used for backend software development, especially since the first appearance of Node.js.  Listed below are some of the most common processes that are involved in a Javascript project lifecycle in several JS ecosystems/platforms, and how they interact with the project infrastructure provided by the Foundation.

## Node.js
Node.js is a Javascript runtime for running JS code; the `node` command line is [easy to install](https://nodejs.org/en/download/) and provides a rich [set of options](https://nodejs.org/api/cli.html) to manage the entire project lifecycle.

## Publishing on npm
[npm](https://docs.npmjs.com/) is the Node.js package manager, enabling developers to fetch and publish Node.js packages. FINOS packages are published only through the FINOS npm account, not from personal accounts: ask [help@finos.org](mailto:help@finos.org) to set up the release process, using [trusted publishing](#trusted-publishing) from GitHub Actions.

The [FINOS npm organisation](https://www.npmjs.com/org/finos) is the directory of all npm packages released from a FINOS hosted project or working group.

### Using package scoping
All npm packages released under the FINOS npm organisation should define the @finos scope, in order to point to the npm organisation; if you're not familiar, [read more about scoped packages](https://docs.npmjs.com/cli/v12/using-npm/scope).

There are some situations where it is not possible to specify the scope of a package, since scoping maybe used for behaviour-related aspects of the application; for example when [defining typescript typings](https://www.npmjs.com/org/types).

### Trusted publishing
npm supports [trusted publishing](https://docs.npmjs.com/trusted-publishers/) from GitHub Actions: npm accepts a short-lived OpenID Connect (OIDC) token from the workflow, so no long-lived `NPM_TOKEN` needs to be stored as a secret. For packages published this way from a public repository, npm also generates [provenance](https://docs.npmjs.com/generating-provenance-statements) automatically.

To set it up:
1. Email [help@finos.org](mailto:help@finos.org) to add the trusted publisher. FINOS owns the npm accounts for FINOS packages, so FINOS sets it up. Include the package name, the GitHub repository (for example `finos/<repository>`), the workflow file name (for example `publish.yml`) and, if you use one, the GitHub environment name.
2. Grant `id-token: write` to the job that runs `npm publish`.
3. Use npm CLI 11.5.1 or later and Node.js 22.14.0 or later, as npm's trusted publishing documentation requires. If the npm bundled with your Node.js version is older, upgrade npm in the workflow before publishing, as cucumber-testing-steps does.

For example, [calm-schema](https://github.com/finos/calm-schema/blob/main/.github/workflows/publish.yml) and [cucumber-testing-steps](https://github.com/finos/cucumber-testing-steps/blob/main/.github/workflows/release-typescript.yml) publish to npm this way, with no `NPM_TOKEN`:

```yml
permissions:
  contents: read

jobs:
  publish:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write # npm trusted publishing (OIDC)
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - uses: actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1 # v7.1.0
        with:
          node-version: 24
          registry-url: https://registry.npmjs.org
      - run: npm ci
      - run: npm test
      - run: npm publish --access public
```

## Semantic release
[Semantic release](https://semantic-release.gitbook.io/semantic-release/) is a Node.js library that automates the software release process by parsing commit messages; on every push to the default branch, semantic release runs in your CI workflow (for example GitHub Actions) and - based on the commit messages - decides whether to trigger a release; release managers can use [commitizen](https://commitizen.github.io/cz-cli/) (see image below) to simplify their commit process; simply type `npm install -g commitizen` and use `git cz` (instead of `git commit`) to commit your changes.

![Commitizen](https://github.com/commitizen/cz-cli/raw/master/meta/screenshots/add-commit.png)

It is worth noting that release managers have the opportunity [squash and merge](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/about-pull-request-merges#squash-and-merge-your-commits) using GitHub merge UI, in order to choose the right commit messages and keep commit log clean.

When a release is performed, semantic release will do the following, with its default plugins:

- Work out the next version number from the commit messages added since the last release
- Create a Git tag and a GitHub release with release notes for those commits
- Publish (on [npmjs.com/org/finos](https://www.npmjs.com/org/finos)) the new version of the npm package defined by `package.json`

Semantic release does not commit the new version back to `package.json`, or write a `CHANGELOG.md` file, unless you add the `@semantic-release/git` and `@semantic-release/changelog` plugins; see the [semantic release FAQ](https://semantic-release.gitbook.io/semantic-release/support/faq).

### Release setup
The [semantic release GitHub Actions recipe](https://semantic-release.gitbook.io/semantic-release/recipes/ci-configurations/github-actions) runs the release on every push to the default branch. It uses the workflow's built-in `GITHUB_TOKEN` to create tags and GitHub releases, and npm trusted publishing instead of an `NPM_TOKEN`:

```yml
name: Release

on:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  release:
    runs-on: ubuntu-latest
    permissions:
      contents: write # to publish a GitHub release
      issues: write # to comment on released issues
      pull-requests: write # to comment on released pull requests
      id-token: write # npm trusted publishing (OIDC) and provenance
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          fetch-depth: 0
      - uses: actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1 # v7.1.0
        with:
          node-version: lts/*
      - run: npm clean-install
      - run: npm audit signatures
      - name: Release
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: npx semantic-release
```

The recipe advises against setting `registry-url` in `actions/setup-node` when semantic release publishes to npm, because the `.npmrc` file it creates can conflict with semantic release's npm authentication.

Release configurations can also be [shared across npm projects](https://semantic-release.gitbook.io/semantic-release/usage/shareable-configurations).

### Advanced configurations
Semantic release allows [additional configurations](https://semantic-release.gitbook.io/semantic-release/usage/plugins) to customise the release flow.

## VS Code extensions
VS Code extensions are packaged and published with [`@vscode/vsce`](https://code.visualstudio.com/api/working-with-extensions/publishing-extension). FINOS extensions are published to the Visual Studio Marketplace only through the FINOS publisher account, not personal publishers. Publishing needs an access token for that publisher: ask [help@finos.org](mailto:help@finos.org) to set it up, and store the token as a repository secret.

For example, the [architecture-as-code](https://github.com/finos/architecture-as-code/blob/main/.github/workflows/automated-release-vscode.yml) VS Code extension workflow packages the extension with `npx @vscode/vsce package` and publishes it with `npx @vscode/vsce publish`, using a `VSCE_PAT` secret that is passed only to the publish step.
