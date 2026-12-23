---
slug: mcp-official-wordpress-servers
title: "Which official WordPress MCP server is for what"
type: guide
status: released
wordpress: {}
source: "https://developer.wordpress.org/plugins/wordpress-org/using-the-mcp-server/"
summary: "WordPress has three official ways to use MCP: the MCP Adapter plugin for your own site, @wporg/mcp for the Plugin Directory and @wp-playground/mcp for a Playground in the browser."
fix: "Pick the server by what you want to reach, and do not mix up their packages, addresses or tools."
aliases: ["wporg mcp", "@wporg/mcp", "plugin directory mcp", "@wp-playground/mcp", "playground mcp", "wordpress.org mcp server", "official wordpress mcp", "submit plugin with ai"]
updated: 2026-12-22
---

## Why

The names are close and the three do different jobs. A server for one of them cannot do the work of another.

The MCP Adapter is a plugin that you activate on your own site. It offers the abilities of that site at `/wp-json/mcp/mcp-adapter-default-server`. It is not part of core.

The Plugin Directory server belongs to WordPress.org. It reads the plugin guidelines, checks a readme, shows the review status and submits a plugin for review. It needs a WordPress.org account and Node 18 or later. The package `@wporg/mcp`, started with `npx`, sets up the connection: you approve it in the browser, which creates an application password for that account. Its address is the route `/wp-json/mcp/wporg` on wordpress.org. It does not publish updates of an approved plugin; those still go through Subversion. It does not replace the review either.

The Playground server is the package `@wp-playground/mcp`. It runs on your computer, talks to the client over standard input and output, and connects to a Playground that is open in your browser. There it reads and writes files, runs PHP and opens pages. It works on that Playground, not on your live site, and Playground uses SQLite instead of MySQL.

## Right

```json
{
  "mcpServers": {
    "wordpress-playground": {
      "command": "npx",
      "args": [ "-y", "@wp-playground/mcp" ]
    },
    "wporg-mcp-server": {
      "command": "npx",
      "args": [ "-y", "@automattic/mcp-wordpress-remote@^0.2" ],
      "env": {
        "WP_API_URL": "https://wordpress.org/wp-json/mcp/wporg",
        "WP_API_USERNAME": "your-username",
        "WP_API_PASSWORD": "application password"
      }
    }
  }
}
```

## Test

Ask the client which tools it sees. The Playground server lists tools that start with `playground_`. The Plugin Directory server offers readme validation, plugin status and plugin submission. The adapter offers the public abilities of your site.

## Applies to

AI clients that speak MCP. The Plugin Directory server and the Playground server were announced in March 2026 and can gain tools. Whoever submits code through a server is responsible for it, also when an AI wrote it.
