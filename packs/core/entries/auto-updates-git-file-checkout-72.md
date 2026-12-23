---
slug: auto-updates-git-file-checkout-72
title: "A .git file marks a version-control checkout: automatic updates stop in worktrees"
type: change
status: released
topic: debugging-and-review
wordpress:
  min: "7.2"
source: "https://make.wordpress.org/core/2026/11/19/miscellaneous-developer-changes-in-wordpress-7-2/"
summary: "Since WordPress 7.2 the version-control check uses file_exists(), so a .git file, as in a Git worktree or submodule, counts like a .git directory and automatic updates are skipped."
fix: "Use the automatic_updates_is_vcs_checkout filter to decide the result when a deployment keeps a .git file but should still update."
aliases: ["automatic_updates_is_vcs_checkout", "is_vcs_checkout", "test_vcs_abspath", "git worktree wordpress updates", "git submodule auto updates", "auto updates disabled version control"]
updated: 2026-12-20
---

## Why

`WP_Automatic_Updater::is_vcs_checkout()` and the Site Health test `test_vcs_abspath()` looked for `.svn`, `.git`, `.hg` and `.bzr` with `is_dir()`. In a Git worktree or submodule `.git` is a plain file that points to the repository, so such sites were not seen as checkouts and updated themselves. 7.2 uses `file_exists()`: an entry of either type in the checked directory or any directory above it counts, and the content of the file is not read. Sites run from a worktree or submodule therefore stop receiving automatic core, plugin, theme and translation updates, and Site Health and the update screens give the reason. If that is not wanted, for example in a deployment that only copies a `.git` file, the filter `automatic_updates_is_vcs_checkout` has the last word.

## Right

```php
<?php
add_filter( 'automatic_updates_is_vcs_checkout', '__return_false' );
```

## Test

Put a file named `.git` in the site root on 7.2: Site Health reports a version control checkout. Add the filter and the report is gone.

## Applies to

Sites whose root or parent folder has a `.git` file, on WordPress 7.2 and later.
