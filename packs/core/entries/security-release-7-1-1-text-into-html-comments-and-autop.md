---
slug: security-release-7-1-1-text-into-html-comments-and-autop
title: "Untrusted text set into an HTML comment, or turned into HTML without a last clean"
type: ai-mistake
status: released
wordpress: {}
source: "https://wordpress.org/news/2026/09/wordpress-7-1-1-maintenance-and-security-release/"
summary: "Release 7.1.1 fixed stored XSS in wpautop() and a way to break out of a comment with set_modifiable_text() in the HTML API; 6.9.2 fixed a regex denial of service in character references. Text placed in a comment can end it, and a text to HTML converter needs a clean at its output."
fix: "Put untrusted text in an element with esc_html(), not in a comment; run wp_kses_post() on the output of your own text to HTML conversion."
aliases: ["html comment injection", "set_modifiable_text", "wpautop xss", "comment breakout", "comment node text", "markdown to html wordpress", "text to html filter", "WP_HTML_Tag_Processor comment", "abrupt closing comment", "regex denial of service html"]
updated: 2026-12-20
---

## Why

An HTML comment ends at two hyphens followed by a greater than sign, and the HTML parser also ends it at two hyphens, an exclamation mark and a greater than sign. Two short forms, an opening that is followed at once by that ending, are complete comments by themselves. Text that a user controls and that is set as the content of a comment can end the comment early and go on as markup. The fix in 7.1.1 concerned `set_modifiable_text()` of the HTML API on comment nodes, and the same applies to a string join in your own code. The second lesson is about converters. `wpautop()` turns line breaks into paragraphs, and stored script got through it. A filter of your own that converts text or Markdown into HTML must not trust its output: run `wp_kses_post()` on the converter output, not on the whole post, because that would also remove forms, embeds and iframes that the author may have; or let the converter escape its input. Patterns written as regular expressions for character references can also run for a very long time on crafted text; the HTML API decodes them without that risk.

## Wrong

```php
<?php
function acme_note( $html, $note ) {
	$tags = new WP_HTML_Tag_Processor( $html );
	while ( $tags->next_token() ) {
		if ( '#comment' === $tags->get_token_name() ) {
			$tags->set_modifiable_text( $note );
		}
	}
	return $tags->get_updated_html();
}
add_shortcode( 'acme_notes', function ( $atts, $content = '' ) {
	return acme_markdown_to_html( $content );
} );
```

## Right

```php
<?php
function acme_note( $html, $note ) {
	return $html . '<span class="acme-note">' . esc_html( $note ) . '</span>';
}
add_shortcode( 'acme_notes', function ( $atts, $content = '' ) {
	// Clean only the converter output, not the whole post.
	return wp_kses_post( acme_markdown_to_html( $content ) );
} );
```

## Test

Pass a note that holds two hyphens, a greater than sign and a bold element. The wrong version can leave the comment and print the element. The right version shows the text with the brackets encoded.

## Applies to

Code that sets the text of comment nodes, converts text to HTML, or decodes character references by hand. Core fixed its own functions in the releases named above.
