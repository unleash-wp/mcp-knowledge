---
slug: rest-content-raw-needs-edit-context
title: "Reading unfiltered post content from REST"
type: guide
status: released
wordpress:
  min: "4.7"
source: "https://developer.wordpress.org/rest-api/reference/posts/"
summary: "content.raw is returned only for authenticated requests with context=edit; content.rendered always contains the output of the_content filters."
fix: "Request ?context=edit with authentication, and add _fields=content.raw to keep the answer small."
aliases: ["content.raw", "content.rendered", "context edit", "unfiltered content", "raw content", "_fields"]
updated: 2026-12-20
---

## Why

`content.rendered` has passed through `the_content`, so plugins such as table-of-contents or sharing tools have already added markup, and shortcodes are expanded. Code that stores or edits that value writes the injected markup back into the post. The raw block markup is available only in the `edit` context, which needs a user who may edit the post; anonymous requests get 401 or 403 with `rest_forbidden_context`.

## Wrong

```bash
curl "https://example.com/wp-json/wp/v2/posts/42?_fields=content"
```

## Right

```bash
curl --user "editor:abcd EFGH 1234 ijkl MNOP 6789" \
  "https://example.com/wp-json/wp/v2/posts/42?context=edit&_fields=content.raw"
```

## Test

Compare the two answers for a post that a plugin extends on output: the raw value must not contain the injected markup. Repeat the second call without credentials and expect a 401 or 403 answer.

## Applies to

Posts, pages and custom post types served by the core posts controller.
