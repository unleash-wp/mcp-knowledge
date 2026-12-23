---
slug: build-wpcli-command
title: "How to add a WP-CLI command"
type: guide
status: released
wordpress:
  min: "5.0"
source: "https://make.wordpress.org/cli/handbook/guides/commands-cookbook/"
summary: "Register the command only when WP_CLI is defined, describe the arguments in the docblock under OPTIONS, validate them and ask before you delete."
fix: "Guard with defined( 'WP_CLI' ) && WP_CLI, call WP_CLI::add_command(), document ## OPTIONS in the method docblock and use WP_CLI::confirm() before deleting."
aliases: ["wp cli", "wp-cli", "command line", "custom command", "cli command", "terminal command", "add_command", "wp command", "shell command for plugin", "run from terminal"]
updated: 2026-12-20
---

## Why

WP-CLI runs as the server user with no logged-in WordPress user, so `current_user_can()` does not protect anything: the person at the terminal is trusted, and your job is to validate the input and stop accidents. Register the command only when `WP_CLI` is defined, so the class is not loaded on web requests. The docblock is the command's interface: arguments in angle brackets are required, in square brackets optional, and `## OPTIONS` documents them for `wp help`. Use `WP_CLI::error()` to stop with an exit code, `WP_CLI::success()` at the end and `WP_CLI::confirm()` before anything that deletes, which `--yes` skips.

## Right

```php
<?php
if ( defined( 'WP_CLI' ) && WP_CLI ) {
	WP_CLI::add_command( 'acme prune', 'Acme_Prune_Command' );
}

class Acme_Prune_Command {
	/**
	 * Deletes log rows older than the given number of days.
	 *
	 * ## OPTIONS
	 *
	 * <days>
	 * : Rows older than this many days are deleted.
	 *
	 * [--dry-run]
	 * : Only count the rows.
	 *
	 * @when after_wp_load
	 */
	public function __invoke( $args, $assoc_args ) {
		global $wpdb;
		$days = absint( $args[0] );
		if ( $days < 1 ) {
			WP_CLI::error( 'Days must be a positive number.' );
		}
		$cutoff = gmdate( 'Y-m-d H:i:s', time() - $days * DAY_IN_SECONDS );
		// phpcs:ignore WordPress.DB.DirectDatabaseQuery -- Custom table, no core API.
		$count = (int) $wpdb->get_var( $wpdb->prepare( "SELECT COUNT(*) FROM {$wpdb->prefix}acme_log WHERE created < %s", $cutoff ) );
		if ( empty( $assoc_args['dry-run'] ) ) {
			WP_CLI::confirm( "Delete $count rows?", $assoc_args );
			// phpcs:ignore WordPress.DB.DirectDatabaseQuery -- Custom table, no core API.
			$wpdb->query( $wpdb->prepare( "DELETE FROM {$wpdb->prefix}acme_log WHERE created < %s", $cutoff ) );
		}
		WP_CLI::success( "$count rows." );
	}
}
```

## Test

Run `wp acme prune 0` (error), `wp acme prune 30 --dry-run` (count only, nothing deleted) and `wp acme prune 30` (asks first). Run `wp help acme prune` and check the text from the docblock.

## Applies to

Commands in plugins that ship with a site. `WP_CLI::add_command()` takes a class with `__invoke()` or one method per subcommand, no base class is needed. Commands for many sites in a network need `--url` and are tested on a network.
