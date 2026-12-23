---
slug: theme-security-remote-fonts-and-scripts
title: "Theme that loads fonts and scripts from other servers"
type: ai-mistake
status: released
wordpress:
  min: "6.6"
source: "https://developer.wordpress.org/themes/global-settings-and-styles/settings/typography/"
summary: "A theme that links a font stylesheet or a script on a third party server sends each visitor address to that server and runs code the theme author does not control. Ship fonts as files in the theme and declare them in theme.json."
fix: "Put font files in the theme, declare them with fontFace and a file: path in theme.json, and bundle scripts into the theme instead of linking a CDN."
aliases: ["google fonts theme", "fontFace theme.json", "cdn script theme", "external font", "wp_enqueue_style external url", "gdpr fonts", "remote font stylesheet", "font file local", "file: src theme.json"]
updated: 2026-12-20
---

## Why

A stylesheet or a script on another host is loaded on every page view. The other server learns the visitor's address and the page they are on, which is personal data in many countries, and a script from there runs with full rights in your pages. If that server is hacked or the file changes, so does your site, and a file loaded over a plain `http` address can be replaced on the way. Block themes can declare fonts in `theme.json` under `settings.typography.fontFamilies`, with a `fontFace` entry whose `src` points to a file in the theme using the `file:./` prefix. WordPress serves the file from the site and generates the `@font-face` rule. Scripts that a theme needs can be built into a file in its `assets` folder and enqueued with `get_theme_file_uri()`.

## Wrong

```json
{
	"version": 3,
	"settings": {
		"typography": {
			"fontFamilies": [
				{
					"name": "Inter",
					"slug": "inter",
					"fontFamily": "Inter, sans-serif",
					"fontFace": [
						{
							"fontFamily": "Inter",
							"fontWeight": "400",
							"fontStyle": "normal",
							"src": [ "https://fonts.example.net/inter-regular.woff2" ]
						}
					]
				}
			]
		}
	}
}
```

## Right

```json
{
	"version": 3,
	"settings": {
		"typography": {
			"fontFamilies": [
				{
					"name": "Inter",
					"slug": "inter",
					"fontFamily": "Inter, sans-serif",
					"fontFace": [
						{
							"fontFamily": "Inter",
							"fontWeight": "400",
							"fontStyle": "normal",
							"src": [ "file:./assets/fonts/inter-regular.woff2" ]
						}
					]
				}
			]
		}
	}
}
```

## Test

Open the site with the network tab of the browser and filter by other hosts. The right version makes no request to a font or script host. The font file comes from the theme folder.

## Applies to

Block themes and classic themes. Fonts and libraries whose licence allows redistribution can be shipped in the theme; check the licence of each file.
