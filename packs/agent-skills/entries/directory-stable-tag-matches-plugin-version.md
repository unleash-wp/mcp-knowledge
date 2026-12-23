---
slug: directory-stable-tag-matches-plugin-version
title: "Readme stable tag that differs from the plugin version"
type: guide
status: released
wordpress: {}
source: "https://developer.wordpress.org/plugins/wordpress-org/common-issues/"
summary: "The Stable tag in readme.txt has to equal the Version in the main plugin file, and Stable tag trunk is flagged as an error by Plugin Check."
fix: "Set Stable tag and Version to the same release number and tag that release."
aliases: ["Stable tag", "readme.txt", "Version Header", "stable_tag_mismatch", "trunk_stable_tag", "Plugin Check error", "Release Tag", "Guideline 15"]
updated: 2026-12-20
---

## Why

Users receive the version named by `Stable tag`, not the one in trunk. If the tag and the `Version` header of the main plugin file differ, the directory ships a different package than the one you meant, and users do not get the update. The review team's list of common issues says that using `trunk` as stable tag currently works but is not a supported method and has caused trouble with automatic updates. Plugin Check reports a stable tag that is empty, set to `trunk` or different from the version header as errors with the codes `no_stable_tag`, `trunk_stable_tag` and `stable_tag_mismatch`.

Guideline 15 adds that users hear about updates only when the version number rises, and that the trunk readme must always show the current version.

## Right

```bash
# readme.txt            Stable tag: 2.3.1
# acme-plugin.php       Version:    2.3.1
# SVN tag folder        tags/2.3.1
grep -n '^Stable tag' readme.txt
grep -n '^ \* Version' acme-plugin.php
```

## Test

Compare the two values by script before every release and fail the build when they differ. Run Plugin Check on the release package and confirm that none of the three stable tag errors remains.

## Applies to

Every release of a WordPress.org plugin. Bump both numbers together, and create the tag folder for the same number.
