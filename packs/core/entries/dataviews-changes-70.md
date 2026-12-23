---
slug: dataviews-changes-70
title: "DataViews 7.0: groupBy replaces groupByField; field format, isValid rules, new layouts"
type: change
status: released
topic: admin-screens
wordpress:
  min: "7.0"
source: "https://make.wordpress.org/core/2026/03/04/dataviews-dataform-et-al-in-wordpress-7-0/"
summary: "In the 7.0 cycle the view setting groupByField became a groupBy object, fields gained format, getValueFormatted and more isValid rules, and new layouts appeared: activity, details and pickerTable."
fix: "Replace groupByField: 'x' with groupBy: { field: 'x', direction: 'asc', showLabel: true }, and describe validation with isValid instead of custom checks."
aliases: ["groupByField", "DataViews groupBy", "DataViews activity layout", "DataForm details layout", "pickerTable", "adaptiveSelect", "DataViews onReset", "wp-dataviews-color-background", "isValid minLength pattern", "field format separatorThousand"]
updated: 2026-12-20
---

## Why

The one change that breaks existing code is in the view object. The string `groupByField` of 6.9 is gone; use `groupBy` with `field`, `direction` and `showLabel`. Everything else is additive.

Fields can set `format` for display: numbers take `separatorThousand`, `separatorDecimal` and `decimals`, dates take a PHP style `date` string and `weekStartsOn`. A `getValueFormatted` function replaces the built-in formatting. `isValid` accepts `pattern`, `minLength` and `maxLength` for text, email, telephone and url fields, and `min` and `max` for integer and number fields, next to `required`. DataForm shows the errors in every bundled layout. Edit controls can report `(optional)` instead of `(required)` with `markWhenOptional`. For long option lists use `Edit: 'combobox'`, or `'adaptiveSelect'`, which switches between select and combobox by the number of elements.

New layouts: `activity` for DataViews, `details` (a native details element, with a `summary` field) for DataForm, and `pickerTable` for DataViewsPicker. The list layout accepts `layout.density`. Panel layouts take `editVisibility` (`on-hover` or `always`), card layouts `isCollapsible`. The `onReset` prop controls the Reset view button: undefined hides it, `false` shows it disabled, and a function enables it. The custom property `--wp-dataviews-color-background` sets the background so DataViews follows its container.

## Right

```js
const view = {
	type: 'table',
	groupBy: { field: 'status', direction: 'asc', showLabel: true },
};

const fields = [
	{
		id: 'stock',
		label: 'Items available',
		type: 'integer',
		isValid: { required: true, min: 0, max: 10000 },
	},
];
```

## Test

Load a DataViews table with the view above: rows are grouped by `status` with a label. Open the editor for a record, enter `-1` in the stock field and check that the form reports an error. With the old `groupByField` key nothing is grouped.

## Applies to

Plugins that bundle `@wordpress/dataviews` and use it on WordPress 7.0 and later. The package is not a script that core exposes to plugins, see the entry on building an admin page with DataViews.
