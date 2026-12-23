---
slug: theme-user-customizations-override-theme-json
title: "theme.json edits that seem to be ignored"
type: guide
status: released
wordpress:
  min: "6.0"
source: "https://developer.wordpress.org/themes/global-settings-and-styles/style-variations/"
summary: "Styles chosen in the Site Editor, including a selected style variation, are stored in the database and win over theme.json, so changing the file does not change what a site already shows."
fix: "Check the active theme and the saved user styles first, then reset the customizations for the test."
aliases: ["styles ignored", "theme.json has no effect", "theme.json changes not visible", "reset Global Styles", "Site Editor Styles", "style variation database"]
updated: 2026-12-20
---

## Why

Styles and settings come from several layers: WordPress defaults, theme.json, and the choices of the site owner. The last layer is stored in the database and wins. When a user picks a style variation, its JSON is copied into the database as a user customization, and from then on it overrules theme.json. A later edit to the variation file or to theme.json changes nothing for that site, and users who switch away and back get the new data only then. The usual reaction is to blame a typo in theme.json while the saved user styles are the cause.

## Test

Work through the checks in this order:

1. Confirm that the edited theme is the active theme, or its parent.
2. Validate the theme.json structure against the schema, because invalid keys are dropped.
3. Open the Site Editor styles panel and look for saved customizations and a selected variation.
4. Reset the customizations on a copy of the site, or test on a fresh site, and check again.

If the change shows up after the reset, user styles were the cause. A child theme theme.json overrides the parent file, but never the user layer.

## Applies to

Block themes, theme.json and the files in `styles/`. Plan for existing sites when a theme update changes defaults: users keep what they saved.
