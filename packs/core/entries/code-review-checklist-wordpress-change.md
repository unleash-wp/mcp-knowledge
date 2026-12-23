---
slug: code-review-checklist-wordpress-change
title: "Code review checklist for a WordPress change"
type: guide
status: released
wordpress: {}
source: "https://developer.wordpress.org/plugins/plugin-basics/best-practices/"
summary: "Review a change by first finding what it adds that can be reached from outside, then checking the same few points on every new line."
fix: "List the new hooks and queries in the diff, check each one, then check prefixes, text domain, loading scope and cleanup."
aliases: ["code review checklist", "pull request review", "is this ready to merge", "check my diff", "review before release", "what to check in a change"]
updated: 2026-12-20
---

## Why

Reading a diff line by line hides the new doors it opens. Search the diff for what it adds first, then check each hit. Points for every change:

1. New entry points: capability or `permission_callback`, nonce, sanitize, `prepare()`, late escaping (see `plugin-review-check-each-entry-point`).
2. Names: functions, classes, options, hooks and handles carry the plugin prefix.
3. Texts: every visible string uses a translation function with the plugin's text domain.
4. Loading: scripts and styles load only on the screens that need them, with a version and dependencies.
5. Data: nothing large in autoloaded options, a transient miss is handled, new data is removed in `uninstall.php`.
6. Compatibility: functions that are newer than the minimum WordPress or PHP version are guarded or the minimum is raised.
7. Tests: the checks the project runs pass, and the change has a test for what it fixes.

## Wrong

```bash
git diff origin/main
```

## Right

```bash
git diff origin/main --unified=0 --diff-filter=d -- '*.php' \
  | grep -E '^\+.*(add_action|add_filter|register_rest_route|add_shortcode|\$wpdb|\$_(GET|POST|REQUEST|COOKIE|FILES|SERVER))'
```

## Test

Every line printed by the search has an answer for point 1 in the review. If the output is empty, the review states that the change adds no entry point, and why.

## Applies to

Pull requests and patches for plugins, themes and mu-plugins. When rules disagree, follow `code-review-order-of-rules`. Review comments name the line, the reason and the fix.
