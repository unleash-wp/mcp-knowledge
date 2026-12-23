---
slug: theme-json-form-element-styles
title: "Form fields styled with a theme.json element that does not exist"
type: change
status: released
wordpress:
  min: "6.9"
source: "https://developer.wordpress.org/news/2025/11/how-wordpress-6-9-gives-forms-a-theme-json-makeover/"
summary: "Since WordPress 6.9 theme.json styles text fields and dropdowns through styles.elements.textInput and styles.elements.select; there is no input element."
fix: "Use the textInput and select element keys under styles.elements."
aliases: ["textInput", "select Element", "form styles", "theme.json input", "style input fields", "elements textInput"]
updated: 2026-12-20
---

## Why

Before 6.9 theme.json had no way to style form controls, so themes added custom CSS. WordPress 6.9 added two element keys. `textInput` targets `textarea` and `input` elements of the types email, number, password, search, text, tel and url. `select` targets dropdowns. Keys such as `input`, `checkbox` or `radio` do not exist, and an unknown element key is dropped when theme.json is processed, so the styles never appear. `label` exists since WordPress 7.2, and 7.2 adds focus, validation and placeholder states for `textInput` and hover, focus and active states for `select`. On 6.9 to 7.1 those states need CSS. The elements accept border, color, outline, shadow and spacing properties.

## Wrong

```json
{
	"version": 3,
	"styles": {
		"elements": {
			"input": { "border": { "width": "1px", "style": "solid" } }
		}
	}
}
```

## Right

```json
{
	"version": 3,
	"styles": {
		"elements": {
			"textInput": { "border": { "width": "1px", "style": "solid" } },
			"select": { "border": { "width": "1px", "style": "solid" } }
		}
	}
}
```

## Test

Insert a Search block and an Archives block shown as a dropdown, then check the front end: the field and the dropdown must carry the border from theme.json. Plugin forms that set their own styles can override the result.

## Applies to

Block themes that target WordPress 6.9 or later; states and the `label` element need 7.2. Checkboxes and radio buttons still need CSS.
