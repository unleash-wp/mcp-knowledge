---
slug: html-api-instead-of-regex
title: "Changing HTML with preg_replace or DOMDocument instead of the HTML API"
type: ai-mistake
status: released
wordpress:
  min: "6.2"
source: "https://developer.wordpress.org/reference/classes/wp_html_tag_processor/"
summary: "A regular expression on markup misreads attribute values that contain > or quotes and text inside script and style; WP_HTML_Tag_Processor finds the tag, edits attributes and returns the changed HTML."
fix: "Create a WP_HTML_Tag_Processor from the markup, call next_tag(), change it with set_attribute() or add_class(), and return get_updated_html()."
aliases: ["add class to block output", "modify block html", "preg_replace on html", "DOMDocument loadHTML", "set attribute on rendered block", "WP_HTML_Tag_Processor", "render_block filter edit markup", "regex html"]
signals:
  - match: '\bpreg_(?:replace|replace_callback|match|match_all)\s*\(\s*[''"][~/#|%]?<[a-z]'
    class: context
    language: php
    condition: "the pattern edits HTML markup of a block, template or post content, not plain text"
updated: 2026-12-20
---

## Why

Block output, `render_block` results and the_content are HTML, and HTML is not regular. A pattern such as `/<img/` also matches the text `<img` inside an attribute value, a comment or a `script` element, and a pattern for `class="..."` misses single quotes, unquoted values, repeated attributes and attribute names in another letter case. `DOMDocument::loadHTML()` rewrites the whole fragment: it adds a document wrapper, changes entities and fails on HTML5 elements. `WP_HTML_Tag_Processor` (WordPress 6.2) reads the markup the way a browser tokenizes it and changes only what you ask for: it moves to a tag with `next_tag()`, reads and writes attributes with `get_attribute()`, `set_attribute()` and `remove_attribute()`, edits classes with `add_class()` and `remove_class()`, and `get_updated_html()` returns the result. `set_attribute()` escapes the value for you. Walking nested structure with breadcrumbs needs `WP_HTML_Processor::create_fragment()` (6.4); for a single tag the tag processor is enough. The processor is a cursor over one string, so an edit made to the tag it points at is not a new string until you call `get_updated_html()`.

## Wrong

```php
<?php
function acme_lazy_images( $content ) {
	return preg_replace( '/<img /', '<img loading="lazy" ', $content );
}
add_filter( 'the_content', 'acme_lazy_images' );
```

## Right

```php
<?php
function acme_lazy_images( $content ) {
	$processor = new WP_HTML_Tag_Processor( $content );
	while ( $processor->next_tag( 'img' ) ) {
		if ( null === $processor->get_attribute( 'loading' ) ) {
			$processor->set_attribute( 'loading', 'lazy' );
		}
	}
	return $processor->get_updated_html();
}
add_filter( 'the_content', 'acme_lazy_images' );
```

## Test

Run the filter on `<p data-note="a <img b"><img src="a.jpg"></p><script>var s = "<img ";</script>`. The wrong version also changes the text inside the attribute and the script; the right one changes only the real `img` tag.

## Applies to

Code that adds, removes or reads attributes and classes of tags in post content, block output or template markup, in plugins and themes on WordPress 6.2 and later. For the list of allowed tags after the change, escape output with `wp_kses()` as before.
