---
slug: wpcli-target-site-path-and-url
title: "WP-CLI command that runs against the wrong site"
type: guide
status: released
wordpress: {}
source: "https://make.wordpress.org/cli/handbook/references/config/"
summary: "WP-CLI acts on the WordPress it finds from the current folder, so pass --path and, on multisite, --url, and print the target before writing."
fix: "Pass --path and --url explicitly and read siteurl before any command that writes."
aliases: ["wp --info", "--path", "--url", "Multisite WP-CLI", "--network", "wrong site", "does not seem to be a WordPress installation", "wp-cli.yml path"]
updated: 2026-12-20
---

## Why

WP-CLI searches upward from the working directory for a WordPress install and loads it. Inside a container, a deployment folder or a second checkout, that may be a different site than the one in mind. On multisite the `--url` argument selects the site, so a command without it may act on a different site than the one meant. The error "This does not seem to be a WordPress installation" usually means the path is wrong or `wp-config.php` is missing at the root.

Arguments follow an order of precedence: command line first, then `wp-cli.local.yml`, `wp-cli.yml` and `~/.wp-cli/config.yml`. A project file with `path` and `url` keeps every team member on the same target, but a command line argument still wins, so check the printed values.

## Right

```bash
wp config path
wp config get DB_NAME
wp --path=/var/www/html --url=https://shop.example.test option get siteurl
wp --path=/var/www/html --url=https://shop.example.test plugin list
wp --path=/var/www/html site list
```

## Test

Print the config path and `DB_NAME`, then run a read command such as `option get siteurl` with the same arguments as the planned write and compare the answer with the site that should change. On multisite, run `site list` and confirm the URL exists. Add `--network` only when the command should apply to every site, and note that not every command supports it.

## Applies to

Any WP-CLI run on a server with more than one site, in containers and in scripts. A `wp-cli.yml` with the project path and URL removes most mistakes, but commands that write should still print their target first.
