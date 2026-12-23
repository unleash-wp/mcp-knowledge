---
slug: ai-suggested-package-names-and-lockfiles
title: "Installing a package an AI named without checking it exists, and installing without a lockfile"
type: security
status: released
topic: debugging-and-review
wordpress: {}
source: "https://docs.npmjs.com/cli/v10/commands/npm-ci"
summary: "An AI can name a package that does not exist or one whose name is a typo of a real one; anyone can register such a name, and npm install or composer update without a lockfile then fetches whatever is current."
fix: "Look up the package (owner, age, repository) before adding it, commit the lockfile, install from it with npm ci and composer install, and run npm audit and composer audit."
aliases: ["slopsquatting", "typosquatting", "hallucinated package", "AI invented package name", "npm install vs npm ci", "composer update in release", "package-lock.json", "composer audit", "npm audit", "dependency confusion", "supply chain", "CWE-1357"]
updated: 2026-12-20
---

## Why

An AI answer may include `npm install some-helper` or `composer require vendor/tools` for a name that never existed, or that differs from the real one by a letter. Package registries let anyone register a free name, so a name that models repeat is worth taking by someone who wants code run on your machine and in your build. OWASP (CICD-SEC-03) lists typosquatting and brandjacking under dependency chain abuse. A name that exists is also not proof: check who owns it and how old it is.

The second half is how packages get installed. `npm install` may change `package-lock.json` and pick newer versions; `npm ci` needs an existing lockfile, stops with an error if it does not match `package.json`, and never writes to either file (npm documentation). `composer install` takes the exact versions from `composer.lock`, while `composer update` takes the newest allowed ones, see `missing-composer-lock-file`. Install scripts run during `npm ci` and `composer install` (for example `postinstall` and Composer plugins), so a bad package acts before any test. Run a package nobody has reviewed first with `npm ci --ignore-scripts` or `composer install --no-scripts --no-plugins`, in a throwaway folder or container. `composer audit` (Composer 2.4 and newer) and `npm audit` only report advisories that are already known: they do not protect against a name that was registered yesterday. Against dependency confusion, publish internal packages under your own scope or vendor name and set the registry for it.

## Wrong

```bash
# Name copied from an AI answer, never looked up
npm install wp-block-utils-pro
composer require acme/wp-helpers-extra

# Release build that may pick new versions
npm install && npm run build
composer update --no-dev
```

## Right

```bash
# Before adding: does it exist, who owns it, how old, where is the code?
npm view wp-block-utils-pro name version time.created maintainers repository.url
composer show --available acme/wp-helpers-extra

# First install of an unreviewed package: no install scripts, in a throwaway folder
npm ci --ignore-scripts
composer install --no-scripts --no-plugins

# After adding: commit package-lock.json and composer.lock, then build from them
npm ci
composer install --no-dev --prefer-dist
npm audit --omit=dev
composer audit
```

## Test

Run `npm view` on a name that does not exist: it ends with exit code 1 and an `E404` message, and `composer show --available` on an unknown name exits with 1 as well. Change a version in `package.json` without updating the lockfile: `npm ci` stops, `npm install` quietly rewrites the lock. Compare the dependency list in a pull request with the lockfile diff, and do not merge a new name nobody has looked up.

## Applies to

Plugin and theme repositories with a build step, and CI jobs that build release ZIPs. A package from an AI answer is a decision by a person, like any other: check the name on the registry page, look at the repository link, and prefer a package the project or WordPress core already uses. Do not use `--force` to get past a lockfile mismatch.
