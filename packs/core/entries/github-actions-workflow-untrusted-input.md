---
slug: github-actions-workflow-untrusted-input
title: "GitHub Actions in a plugin repo: PR text in run steps, pull_request_target with fork code, unpinned actions"
type: security
status: released
topic: secrets
wordpress: {}
source: "https://docs.github.com/en/actions/reference/security/secure-use"
summary: "A workflow that puts a PR title or branch name into a run step, or checks out fork code under pull_request_target, runs the sender's input with the repository's token and secrets; actions referenced by tag can change under you."
fix: "Pass context values through env and quote them, use pull_request for fork code, keep permissions read-only, and pin actions to a full commit SHA."
aliases: ["script injection", "pull_request_target checkout", "pwn request", "github.event.pull_request.title", "github.head_ref", "workflow permissions", "pin action sha", "secrets in forks", "GITHUB_TOKEN permissions", "CI poisoning", "CWE-94", "workflow_run"]
updated: 2026-12-20
---

## Why

A plugin repository takes pull requests from strangers. Everything in a PR is text that they chose: the title, the body, the branch name, the commit message. The expression `${{ ... }}` is replaced by the text before the shell starts, so a title can become part of the script. GitHub's guide on secure use names the safe pattern: set the value in `env` and use it as a quoted shell variable.

More points from the same documentation. `pull_request_target` and `workflow_run` are privileged: they may have write access and secrets, and they share the cache of the main branch. Checking out pull request code there and running it hands that to the sender, so such workflows must not check out untrusted code. Artifacts from a `workflow_run` trigger can come from a fork: treat them as data, read them through `env`, never run them. Do not write that text into `$GITHUB_ENV` or `$GITHUB_OUTPUT` with a delimiter that can occur in it: a line break in the value can add more variables (`NODE_OPTIONS` is blocked, others are not); write arbitrary values to a file. Save caches only from trusted triggers such as `push`. With plain `pull_request`, secrets are not passed to the runner when the PR comes from a fork (except `GITHUB_TOKEN`, which typically cannot get write access there), so do not move a job to `pull_request_target` to get a secret. A tag such as `@v4` can be moved; only a full-length commit SHA is fixed. Set `permissions` to read for contents and raise it per job. `persist-credentials: false` keeps the token out of the checkout. For the secrets themselves see `hardcoded-api-keys-secrets`.

## Wrong

```yaml
# .github/workflows/check.yml
on: pull_request_target
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          ref: ${{ github.event.pull_request.head.sha }}
      - run: echo "Checking ${{ github.event.pull_request.title }}"
      - run: npm ci && npm test
        env:
          DEPLOY_KEY: ${{ secrets.DEPLOY_KEY }}
```

## Right

```yaml
# .github/workflows/check.yml
on: pull_request
permissions:
  contents: read
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683 # v4.2.2
        with:
          persist-credentials: false
      - name: Show title
        env:
          TITLE: ${{ github.event.pull_request.title }}
        run: echo "Checking $TITLE"
      - run: npm ci && npm test
```

## Test

Open a test PR from a fork whose title is `a"; echo injected #`. With the wrong file the log shows the injected command ran; with the right file the title is printed as plain text. Run `actionlint` on the workflow files, and check that no workflow with `pull_request_target` or `workflow_run` contains a checkout of the PR head.

## Applies to

Every `.github/workflows` file in a plugin or theme repository, in particular those that deploy to the plugin directory, build release ZIPs or comment on PRs. If a job really needs write access after a PR (labels, comments), put it in a separate `workflow_run` workflow that does not run the PR code. Values to treat as untrusted: artifacts of other workflow runs, PR and issue titles and bodies, branch names (`github.head_ref`), commit messages and author names.
