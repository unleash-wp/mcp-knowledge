---
slug: directory-readme-header-fields
title: "readme.txt header fields that the plugin directory rejects or ignores"
type: ai-mistake
status: released
wordpress:
  min: "5.8"
source: "https://developer.wordpress.org/plugins/wordpress-org/how-your-readme-txt-works/"
summary: "In readme.txt, Contributors must be wordpress.org usernames, Tested up to a plain version number like 7.2, Tags at most five, and the short description under 150 characters without markup."
fix: "Use real usernames, numbers only for versions, 1 to 5 tags, a GPL compatible License that matches the plugin header, and a short description of 150 characters or less."
aliases: ["readme.txt header", "Tested up to", "Contributors readme", "readme tags", "short description 150 characters", "readme validator", "readme license", "Plugin Check readme", "nonexistent tested up to", "invalid contributors", "readme Requires at least", "readme plugin name"]
updated: 2026-12-20
---

## Why

The directory builds the plugin page from the header of `readme.txt`, and Plugin Check reports fields that are wrong. The handbook rules:

- `Contributors`: a comma separated, case sensitive list of wordpress.org usernames. A display name or a company name shows without profile link or avatar.
- `Tags`: one to five terms. Do not use competitor plugin names, and do not use tags that only your plugin has, because they are not shown.
- `Tested up to`: numbers only, so `7.2` and not `WP 7.2`. Minor versions are ignored; the directory adds them. The value has to follow the current major WordPress version, or Plugin Check reports it as outdated; today that is 7.2.
- `Stable tag`: the plugin version, not a WordPress version; see `directory-stable-tag-matches-plugin-version`.
- `License`: GPL version 2 or later compatible, and the same licence as in the main plugin file; see `directory-gpl-compatible-licence-and-assets`.
- The line after the header is the short description: 150 characters or less, with no markup. A longer text is cut off, and markup is removed without a word.

Since WordPress 5.8 the directory reads `Requires at least` and `Requires PHP` from the header of the main plugin file, not from the readme; see `directory-plugin-header-fields`. Plugin Check also reports a plugin name in the readme that differs from the name in the plugin header. Keep the file at the top of the plugin folder with the name `readme.txt`.

## Wrong

```bash
cat > readme.txt <<'EOF'
=== Acme Forms Pro Deluxe ===
Contributors: Acme Team
Tags: forms, contact, email, spam, ajax, builder
Tested up to: 6.9
Stable tag: 1.0.0
License: Proprietary

The best and most powerful form builder with **every** feature you could ever want for your WordPress site, built for agencies, freelancers and shops of any size, with spam protection, file uploads and a clear dashboard.
EOF
```

## Right

```bash
cat > readme.txt <<'EOF'
=== Acme Forms ===
Contributors: acmeteam
Tags: forms, contact, email
Tested up to: 7.2
Stable tag: 1.0.0
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Simple contact forms with a shortcode and spam protection.
EOF
```

## Test

Paste both files into the official readme validator: it reports the contributor name that is no wordpress.org user, the tag count and the licence. Plugin Check on a plugin with the Wrong file reports the outdated tested version, the licence, the tag count and the short description over 150 characters; it accepts a contributor name with a space, so only the validator catches that one. Neither tool reports markup in the short description, it is just removed. With your own wordpress.org username in place of `acmeteam`, the Right file passes both. The first line of the Right file must equal `Plugin Name` in the main plugin file.

## Applies to

Plugins that are submitted to or updated in the WordPress.org directory. A plugin that is never listed there still uses the same file format for its own site.
