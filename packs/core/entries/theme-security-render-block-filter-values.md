---
slug: theme-security-render-block-filter-values
title: "render_block filter that writes attribute values into the markup as text"
type: ai-mistake
status: released
wordpress:
  min: "6.2"
source: "https://developer.wordpress.org/reference/hooks/render_block/"
summary: "A render_block callback that joins a block attribute into the HTML with str_replace() or sprintf() writes unescaped text into the markup. WP_HTML_Tag_Processor sets the attribute and escapes the value."
fix: "Find the tag with WP_HTML_Tag_Processor and call set_attribute() or add_class(); never splice an attribute value into the string."
aliases: ["render_block", "render_block filter", "str_replace block html", "sprintf block markup", "block attribute in html", "anchor attribute", "set_attribute", "add_class", "modify block output", "block html injection"]
updated: 2026-12-20
---

## Why

The `render_block` filter hands your callback the finished HTML of a block and the parsed block, including `$block['attrs']`. Those attributes come from the post content: a contributor can type any text into the JSON of a block comment, and attributes that the block does not declare in its schema reach you unchecked. Declared ones are only checked against their type, so a string stays a string with its quotes. Building markup with `str_replace()` or `sprintf()` puts that text next to the tags. `WP_HTML_Tag_Processor` finds the first tag of the block, and `set_attribute()` escapes the value for you (and runs `esc_url()` on attributes that hold a URL), so the text stays a value. It also copes with `>` inside attribute values, which a regular expression does not.

## Wrong

```php
<?php
add_filter( 'render_block_core/group', 'acme_group_marker', 10, 2 );

function acme_group_marker( $html, $block ) {
	$marker = $block['attrs']['marker'] ?? '';
	return str_replace( '<div ', '<div data-marker="' . $marker . '" ', $html );
}
```

## Right

```php
<?php
add_filter( 'render_block_core/group', 'acme_group_marker', 10, 2 );

function acme_group_marker( $html, $block ) {
	$marker = $block['attrs']['marker'] ?? '';
	if ( ! is_string( $marker ) || '' === $marker ) {
		return $html;
	}
	$tags = new WP_HTML_Tag_Processor( $html );
	if ( $tags->next_tag() ) {
		$tags->set_attribute( 'data-marker', $marker );
	}
	return $tags->get_updated_html();
}
```

## Test

Save a Group block whose comment JSON has `"marker":"a\"b"` and read the page source. In the wrong version the attribute ends after `a`. In the right version the quote is encoded and the attribute holds the whole text.

## Applies to

Callbacks on `render_block` and `render_block_{name}` in themes and plugins. The same holds for `render_callback`: see the entry on shortcode and block attributes printed unescaped.
