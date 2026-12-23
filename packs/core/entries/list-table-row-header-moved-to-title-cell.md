---
slug: list-table-row-header-moved-to-title-cell
title: "List tables: th.check-column is gone, the primary cell is now the th row header"
type: change
status: released
topic: admin-screens
wordpress:
  min: "7.1"
source: "https://make.wordpress.org/core/2026/08/03/post-list-tables-row-headers-changed/"
summary: "In WordPress 7.1 list tables the checkbox sits in a td.check-column and the primary cell, such as the post title with its row actions, sits in a th scope=row, so selectors that expect th.check-column or td.title break."
fix: "Target the checkbox with .check-column input[type=checkbox] and the title with .column-title or .column-primary without a tag name, so both markups match."
aliases: ["th.check-column", "td.column-title", "td.title", "check-column", "row-title", "row-actions", "scope row list table", "wp-list-table selectors", "bulk checkbox selector", "WP_Posts_List_Table markup"]
updated: 2026-12-20
---

## Why

Until 7.0 the first cell of each row was `<th scope="row" class="check-column">` with the checkbox, and the title cell was a `td`. For screen readers the row header should be the title, so 7.1 swaps the tags: the first cell is `<td class="check-column">`, and the title cell becomes `<th scope="row" class="title column-title column-primary page-title" aria-label="...">`. The `aria-label` carries the post title. The responsive layout of collapsed cells now uses flex.

Plugins that add columns, bulk-action scripts, quick-edit helpers and admin CSS often write `th.check-column`, `td.column-title` or `td .row-actions`. These no longer match in post and page tables. A selector without the tag, `.check-column input` or `.column-title .row-actions`, matches both versions. Where the tag is needed, list both: `td.column-title, th.column-title`. The base class `WP_List_Table::single_row_columns()` now writes the checkbox cell as a `td` and the primary cell as a `th scope="row"`, with an `aria-label` from `get_primary_column_aria_label()` (empty by default), so custom tables built on it change too. Tables that override `single_row_columns()` keep their own markup.

## Wrong

```css
th.check-column input[type="checkbox"] { margin-left: 0.5rem; }
td.column-title .row-actions { left: 0; }
```

## Right

```css
.check-column input[type="checkbox"] { margin-left: 0.5rem; }
.column-title .row-actions { left: 0; }
```

## Test

Open Posts on 7.1 and inspect the first row in the browser: the checkbox is in a `td`, the title in a `th`. Run the wrong CSS: no rule applies. Run the right CSS on 7.0 and 7.1: both apply.

## Applies to

CSS and JavaScript that touch rows of `WP_List_Table` screens, such as posts, pages and custom post types, on WordPress 7.1 and later.
