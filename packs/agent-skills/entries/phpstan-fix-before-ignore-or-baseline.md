---
slug: phpstan-fix-before-ignore-or-baseline
title: "Silencing a PHPStan error instead of fixing the type"
type: guide
status: trunk
wordpress: {}
source: "https://github.com/WordPress/wordpress-develop/blob/trunk/tests/phpstan/README.md"
summary: "WordPress core fixes an error first, uses ignoreErrors only for decisions that stay, and keeps baselines for debt that shrinks, never for errors in new code."
fix: "Fix the code or the type, and baseline only legacy errors that are not worth changing now."
aliases: ["phpstan baseline", "@phpstan-ignore", "ignoreErrors", "phpstan-baseline.neon", "reportUnmatchedIgnoredErrors", "baseline debt", "ignore phpstan error", "generate-baseline"]
updated: 2026-12-20
---

## Why

An ignore comment stays in the code and hides the error from every later analysis of that line, including the real bug that may appear there later. The PHPStan guide of WordPress core development on trunk (7.3-alpha) ranks the options, and the order suits plugins too: first fix the error, or correct the types PHPStan reads. Use an `ignoreErrors` entry only for a standing decision, such as a conflict with the coding standards or legacy code that is not worth refactoring. Use a baseline for technical debt that should be addressed eventually. Core keeps one baseline file per error identifier and expects each to shrink until it can be deleted.

Core also sets `reportUnmatchedIgnoredErrors: true`, so an entry that no longer matches an error is itself reported and gets removed. Generate a baseline once for legacy code and review it like code. Do not baseline errors that come from new code.

## Wrong

```php
<?php
function acme_title( int $id ): string {
	$post = get_post( $id );
	// @phpstan-ignore-next-line
	return $post->post_title;
}
```

## Right

```php
<?php
function acme_title( int $id ): string {
	$post = get_post( $id );
	return $post instanceof WP_Post ? $post->post_title : '';
}
```

## Test

Run PHPStan on the file and confirm it reports no error and that the file has no ignore comment. For a baseline, regenerate it after fixes and check that the entry count only goes down in the diff.

## Applies to

PHPStan runs on WordPress plugins, themes and core. Give each ignore comment a reason in parentheses when it cannot be avoided, so a reader knows why it is there.
