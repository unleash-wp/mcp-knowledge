---
slug: code-review-order-of-rules
title: "Code review of a WordPress change: which rules win when they disagree"
type: guide
status: released
wordpress: {}
source: "https://developer.wordpress.org/coding-standards/wordpress-coding-standards/php/"
summary: "A review follows three layers in a fixed order: safety first, then the rules of the project, then the WordPress Coding Standards where the project says nothing."
fix: "Look up the project's own rules before the first comment, review only the changed lines against them, and never let style outrank a vulnerability."
aliases: ["code review of a WordPress change", "review my pull request", "tabs or spaces", "which style to follow", "project rules or coding standards"]
updated: 2026-12-20
---

## Why

The WordPress Coding Standards are the default for WordPress code, but a project may have its own ruleset, its own `.editorconfig` or its own habits, and the files around the change show them. A review that applies the default everywhere produces noise and reformatted files that hide the real change. The order is: first security, which no project setting switches off; second the rules of the project (`phpcs.xml`, `.editorconfig`, ESLint and Prettier settings, written guides, the style of neighbouring code); third the WordPress Coding Standards, for everything the project does not decide. A style finding that would weaken a security check is dropped, a security finding is never dropped for style.

## Wrong

```bash
vendor/bin/phpcs --standard=WordPress .
```

## Right

```bash
ls phpcs.xml phpcs.xml.dist .phpcs.xml .editorconfig 2>/dev/null
vendor/bin/phpcs $(git diff --name-only --diff-filter=d origin/main -- '*.php')
```

## Test

PHPCS reads `phpcs.xml`, `.phpcs.xml` or their `.dist` versions in the current folder on its own, so the second command needs no `--standard`. 
Open the review comments. Each style comment must point to a line the change touched and to a rule that is written down in the project or in the WordPress standards. No comment asks to reformat untouched code. Every security comment stands even if it breaks a style rule.

## Applies to

PHP, JavaScript and CSS changes in plugins, themes and sites. If the project has no ruleset, say so in the review and use the WordPress Coding Standards. For the checklist itself see `code-review-checklist-wordpress-change`.
