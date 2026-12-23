---
slug: plugin-review-report-a-finding
title: "Reviewing a plugin or theme for vulnerabilities, step 3: write down a finding so it can be checked"
type: guide
status: released
wordpress: {}
source: "https://developer.wordpress.org/plugins/security/"
summary: "A finding is only useful when it names the entry point, the path from input to the dangerous call, who can trigger it and what it can do, and when the report also says what was not checked."
fix: "Record file, line, entry point, who can trigger it, effect, status confirmed or suspected, and the fix; list what was left unchecked and never write that the code is secure."
aliases: ["vulnerability report", "write a finding", "how bad is this", "false alarm", "audit report", "severity of a finding"]
updated: 2026-12-20
---

## Why

A scanner hit is not yet a finding. Follow the value from the entry point to the call that does harm and note every check on the way. If a capability check, a nonce or `sanitize_*` stands in between, say so and decide whether it is enough for that call. Rank by who can trigger it (visitor, subscriber, admin) and by the effect (reads private data, writes data, runs code), not by the name of the function. A review covers only what was read, so name the files, versions and runtime conditions that were not checked. "No finding" is not "secure". Running the official Plugin Check plugin (wordpress.org/plugins/plugin-check) and the project's PHPCS rules adds findings, it does not replace the steps above.

## Wrong

```json
{ "issue": "SQL injection", "severity": "critical" }
```

## Right

```json
{
  "file": "includes/ajax.php",
  "line": 42,
  "entry": "wp_ajax_nopriv_acme_search",
  "path": "$_GET['term'] goes into $wpdb->get_results() without prepare()",
  "who": "visitor",
  "effect": "reads any table",
  "status": "confirmed",
  "fix": "Use $wpdb->prepare() with %s (and $wpdb->esc_like() for LIKE)",
  "not_checked": ["multisite", "files under vendor/"]
}
```

## Test

Another person reads the record and finds line 42, follows the path and sees the same effect, without asking you. A finding marked "confirmed" must have a request that shows it on a test site. Only confirm on a test site, never against a live site. Everything else is "suspected".

## Applies to

The last step of a review after `plugin-review-list-entry-points` and `plugin-review-check-each-entry-point`. Reports for clients also state the version that was reviewed.
