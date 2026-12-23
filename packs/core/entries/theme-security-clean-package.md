---
slug: theme-security-clean-package
title: "Theme package that ships .env, .git and build leftovers"
type: ai-mistake
status: released
wordpress: {}
source: "https://developer.wordpress.org/themes/advanced-topics/security/"
summary: "A zip made from the working folder can carry .env files, the .git folder, node_modules, source maps and editor settings. Those files are public once the theme is installed, so the package must hold only the files the theme runs."
fix: "Build the zip from an explicit list of files or an ignore file, then list the archive and check that it holds no hidden files or build folders."
aliases: ["theme zip", ".env in theme", ".git in theme", "distignore", "node_modules in theme zip", "source map in theme", "theme release package", "wp dist-archive", "theme build leftovers", "zip theme for release"]
updated: 2026-12-20
---

## Why

Everything in a theme folder can be requested over HTTP unless the server blocks it, and many hosts do not block dotfiles. A `.env` file with an API key, a `.git` folder from which the source and its history can be rebuilt, a `composer.json` with private package names, or a `.map` file that points to unminified source are all reachable by a visitor who guesses the path. `zip -r theme.zip .` takes all of them. A `.distignore` file lists what to leave out, and the `dist-archive` command of WP-CLI reads it. That command is its own WP-CLI package and is installed on top of WP-CLI. List `.distignore` itself in the file too, or the check below finds it. A shell script with an explicit include list is as good. After the build, list the archive and read it once: a package is code that you hand to other people.

## Wrong

```bash
# zips the whole working folder, hidden files included
zip -r acme-theme.zip .
```

## Right

```bash
# dist-archive is a separate WP-CLI package; install it once: wp package install wp-cli/dist-archive-command
# .distignore lists .distignore, .git, .env*, node_modules, src, *.map, tests, composer.json, package.json
wp dist-archive . acme-theme.zip
unzip -l acme-theme.zip | grep -E '(^|/)\.|node_modules|\.map$' && echo "unwanted files in the package"
```

## Test

Run the right version and read the file list: it holds `style.css`, `theme.json`, `templates`, `parts`, `patterns`, `assets` and `functions.php`, and no hidden file, no `node_modules` and no `.map`. The grep line prints nothing.

## Applies to

Every theme or plugin you hand to others, by a zip, a release asset or a download page. For a repository with secrets already in history see the entry on .env files committed to Git.
