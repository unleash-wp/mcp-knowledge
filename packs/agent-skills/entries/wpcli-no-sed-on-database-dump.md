---
slug: wpcli-no-sed-on-database-dump
title: "Replacing a domain in an SQL dump with sed"
type: ai-mistake
status: released
wordpress: {}
source: "https://developer.wordpress.org/cli/commands/search-replace/"
summary: "A text replacement in a dump breaks PHP serialized values because they store string lengths, so use wp search-replace with --export instead."
fix: "Let wp search-replace rewrite the data, or write a corrected dump with its --export option."
aliases: ["sed dump", "broken serialized data", "edit dump", "unserialize error", "replace domain in dump", "widgets disappeared", "export search-replace"]
updated: 2026-12-20
---

## Why

PHP stores a serialized string together with its byte length, as in `s:11:"old.example"`. A plain text replace changes the text but not the number, so the value no longer unserializes. WordPress then treats the option as empty: widgets, theme settings and plugin settings vanish without an error. Page builders and many plugins store their configuration this way.

`wp search-replace` reads serialized values, replaces inside them and writes correct lengths. Its `--export` option writes the transformed SQL to a file or to standard output and leaves the live database alone, which suits a dump that has to travel to another host. A dump handed over by someone else must first be imported into a scratch database, then exported with `--export`. The option cannot be combined with `--dry-run`.

## Wrong

```bash
sed -i 's#http://old.example#https://new.example#g' dump.sql
```

## Right

```bash
mkdir -p -m 700 ~/backups
wp db export ~/backups/before.sql
wp search-replace 'http://old.example' 'https://new.example' --skip-columns=guid --export=$HOME/backups/migrated.sql
```

## Test

Import the migrated file into a copy of the site and open the widgets screen and the theme settings. Query one serialized option and confirm that it unserializes and that the new domain is inside it.

## Applies to

Any move of a WordPress database between domains or paths, including dumps handed over by a host or client. Write dumps outside the web root and delete them after the check. A replacement is safe in a dump only when the old and new strings have the same length, and even then the replacement can touch values that should not change.
