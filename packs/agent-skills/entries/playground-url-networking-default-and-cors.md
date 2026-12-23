---
slug: playground-url-networking-default-and-cors
title: "Playground share link that assumes networking is off or files are private"
type: guide
status: released
wordpress: {}
source: "https://github.com/WordPress/wordpress-playground/blob/trunk/packages/docs/site/docs/developers/06-apis/query-api/01-index.md"
summary: "Networking is on by default in Playground links, and every hosted Blueprint, ZIP or import must be public and allow cross-origin requests."
aliases: ["Query API", "blueprint-url", "networking=no", "CORS Playground", "Playground Link", "import-site", "storage=temp", "playground.wordpress.net"]
updated: 2026-12-20
---

## Why

A link such as `?plugin=gutenberg` installs from WordPress.org, which needs networking. The `networking` parameter defaults to `yes`, so leaving it out does not give an offline test; `networking=no` does. The same is true of Blueprints, where `features.networking` defaults to true.

Files that Playground fetches from another origin, such as a Blueprint, a plugin ZIP, a site ZIP for `import-site` or a WXR file, must be reachable without a login and answer with an `Access-Control-Allow-Origin` header that allows the Playground origin. A file on a private repository, behind a cookie, or from a host without that header fails with a fetch error in the browser. A browser link cannot read files from your computer; use the CLI for local paths.

Without `storage=temp` a new site may be saved in the browser, so a link meant for a throwaway demo should say so. A complete link combines the parts, for example `php`, `wp`, `plugin`, `networking`, `url` and `storage`, or a single `blueprint-url` for a hosted Blueprint.

## Right

```bash
# query string appended to the Playground address
?php=8.3&wp=6.8&plugin=gutenberg&networking=no&storage=temp
```

## Test

Open the link in a private window with no login. Confirm the versions, the installed plugins and the landing page. If a resource fails, open its URL directly and inspect the response headers for the cross-origin header.

## Applies to

Share links and embeds for playground.wordpress.net. The `mcp-port` parameter makes the site reject the `blueprint-url` parameter. The hosted site is a demo environment, not production hosting.
