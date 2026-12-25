---
slug: block-markup-build-with-core-functions
title: "Why block markup contains \\u002d\\u002d, and how to build block comments in PHP"
type: guide
status: released
topic: block-markup
wordpress: {}
source: "https://developer.wordpress.org/reference/functions/serialize_block_attributes/"
summary: "WordPress stores block attributes inside an HTML comment and writes -- as \\u002d\\u002d. Markup put together by hand breaks as soon as a value contains the end of a comment."
fix: "Build the markup with get_comment_delimited_block_content() or serialize_block(), and pass it through wp_slash() before wp_insert_post()."
aliases: ["\\u002d\\u002d", "u002d", "u002du002d", "serialize_block_attributes", "get_comment_delimited_block_content", "serialize_block", "var(--wp--preset--spacing--50) in block comment", "block markup in PHP", "wp_json_encode block attributes"]
updated: 2026-12-25
---

## Why

The attributes of a block are JSON inside an HTML comment, and `-->` ends such a comment. `serialize_block_attributes()` therefore replaces `--`, `<`, `>`, `&` and escaped quotes with Unicode escapes. `var(--wp--preset--spacing--50)` is stored as `var(\u002d\u002dwp\u002d\u002dpreset\u002d\u002dspacing\u002d\u002d50)`. This is not damaged text: it is the same JSON value, and `parse_blocks()` returns the original. The HTML next to the comment keeps the readable form.

A `--` alone does no harm when you type it into a pattern file, and the editor writes the escaped form on the next save. A value with `-->` does harm: WordPress 7.2 no longer recognizes the block. Values from users or from an API can contain it.

So do not join the block name and the output of `wp_json_encode()` by hand, and do not copy the replacements either. `get_comment_delimited_block_content()` builds the whole comment from a name, the attributes and the inner HTML, and `serialize_block()` does it for a parsed block. Both exist since 5.3.1.

The escapes contain backslashes, and `wp_insert_post()` removes one level of them. Without `wp_slash()` the text `u002du002d` ends up in the post.

## Right

```php
<?php
function mytest_insert_card( string $title ): int {
	$markup = get_comment_delimited_block_content( 'mytest/card', array( 'title' => $title ), '' );

	return wp_insert_post( array( 'post_title' => 'Card', 'post_content' => wp_slash( $markup ) ) );
}
```

## Test

Log in as an administrator who may save unfiltered HTML and call the function with the title `Before --> after` and pass the `post_content` of the new post to `parse_blocks()`. The `blockName` of the first block is `mytest/card`, and `attrs['title']` is the original title. For comparison, put the output of `wp_json_encode()` into the comment by hand: in WordPress 7.2 the `blockName` is then `null`.

## Applies to

PHP code that writes block markup, such as importers and generated posts or templates. JavaScript in the editor does the same through `serialize()` from `@wordpress/blocks`. For users without the right `unfiltered_html`, WordPress also filters the values while saving, so `>` comes back as `&gt;`. Escaping for the page is a separate step: the render callback still has to escape every value.
