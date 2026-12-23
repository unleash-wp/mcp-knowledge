---
slug: mcp-adapter-setup
title: "Connecting an MCP client to WordPress with the MCP Adapter plugin"
type: guide
status: released
wordpress:
  min: "6.9"
source: "https://github.com/WordPress/mcp-adapter/blob/c1eff3f6f039f8ec76b5a20961a1733e8f59a13f/docs/getting-started/site-owners.md"
summary: "MCP is not built into core: the MCP Adapter plugin adds /wp-json/mcp/mcp-adapter-default-server, and only abilities with meta.public or meta.mcp.public are reachable there."
fix: "Activate MCP Adapter, mark the abilities you want as public, and connect with an Application Password of a user with a small role."
aliases: ["mcp adapter", "mcp server wordpress", "connect claude to wordpress", "mcp-adapter-default-server", "meta.mcp.public", "wp mcp-adapter serve"]
updated: 2026-12-22
---

## Why

WordPress 6.9 and later can register abilities, but no version up to 7.2 speaks the Model Context Protocol on its own. The MCP Adapter of the AI team is a plugin that does. It creates a default server with three tools: one lists the public abilities, one describes one and one runs one. So your ability does not appear as a tool of its own, and an empty list usually means that no ability is public. `meta.public` is enough, `meta.mcp.public` overrides it for MCP alone. The AI plugin can also manage this exposure in its settings.

The client signs in as a WordPress user, and each ability runs its `permission_callback` for that user. Use an Application Password of an account that may do no more than the job needs, over HTTPS. Web apps that only offer OAuth sign-in cannot connect to the adapter by itself. On a local site the command `wp mcp-adapter serve --user=name` talks over standard input and output; without `--user` nobody is signed in.

## Right

```json
{
  "mcpServers": {
    "my-site": {
      "command": "npx",
      "args": [ "-y", "@automattic/mcp-wordpress-remote@latest" ],
      "env": {
        "WP_API_URL": "https://example.com/wp-json/mcp/mcp-adapter-default-server",
        "WP_API_USERNAME": "mcp-editor",
        "WP_API_PASSWORD": "application password of that user"
      }
    }
  }
}
```

## Test

Ask the client to list the abilities of the site. An ability with `'meta' => array( 'public' => true )` is in the list, one without the flag is not. Revoke the Application Password and the next request gets status 401.

## Applies to

MCP Adapter 0.7 on WordPress 6.9 and later. The helper in the example runs on the computer of the person, not on the site.
