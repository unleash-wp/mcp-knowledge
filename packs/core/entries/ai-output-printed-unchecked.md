---
slug: ai-output-printed-unchecked
title: "Text from a language model printed or stored as trusted markup"
type: security
status: released
wordpress:
  min: "7.0"
source: "https://developer.wordpress.org/reference/functions/wp_ai_client_prompt/"
summary: "A model answer is input from outside, shaped by the prompt and by any page or comment the prompt contained. Printing it as markup, or not handling a WP_Error, gives stored script injection or broken pages."
fix: "Check the result for WP_Error and pass it through wp_kses_post() or esc_html() at the place where it is printed."
aliases: ["LLM output", "AI response XSS", "wp_ai_client_prompt", "generate_text", "prompt injection output", "model response escaping", "AI generated HTML", "insecure output handling", "ai model", "llm", "ai plugin"]
contributors: ["WordPress Security Skills by Rizvi (MIT)"]
updated: 2026-12-20
---

## Why

`wp_ai_client_prompt()` returns a builder, and `generate_text()` gives back `string|WP_Error`. The text depends on everything in the prompt. If the prompt holds a comment, a form entry or a fetched page, the writer of that text can steer the answer, so the answer can contain tags, links or script. Echoing it into a page, or saving it in a post and printing it later, turns that into stored cross-site scripting. A `WP_Error` that is joined to a string stops the request with a fatal error. Escape late, as for any other input. Models often answer in Markdown, and converting that to HTML and printing it is the same as printing markup: Markdown allows raw HTML, and a link can carry a `javascript` scheme. `wp_kses_post()` is too wide for this: it keeps images from other hosts and links, so a prompt steered by a comment can make the model write private data into an image address, which the visitor's browser then sends out without any script. After converting, run a narrow list: `wp_kses( $html, array( 'p' => array(), 'strong' => array(), 'em' => array(), 'ul' => array(), 'ol' => array(), 'li' => array(), 'code' => array(), 'a' => array( 'href' => true ) ), array( 'http', 'https' ) )`, with no `img`. Plain text goes through `esc_html()`. The same goes for a script that renders Markdown into `innerHTML`.

## Wrong

```php
<?php
function acme_render_summary( $comment_text ) {
	$text = wp_ai_client_prompt( 'Summarise this comment: ' . $comment_text )->generate_text();
	echo '<div class="summary">' . $text . '</div>';
}
```

## Right

```php
<?php
function acme_render_summary( $comment_text ) {
	$text = wp_ai_client_prompt( 'Summarise this comment: ' . $comment_text )->generate_text();
	if ( is_wp_error( $text ) ) {
		return;
	}
	echo '<div class="summary">' . esc_html( $text ) . '</div>';
}
```

## Test

Make a comment whose text asks the model to answer with an `<img>` tag that has an `onerror` attribute, or stub `generate_text()` to return such a string. The page source of the wrong version holds the attribute; the right version prints it as text. Return Markdown with a link whose scheme is `javascript` and expect the link to lose its address. Return an image tag whose source is on another host and expect no `img` tag in the output. Then force an error, for example with no provider configured, and expect an empty result and no notice.

## Applies to

Any place where model output is shown, saved or put into a URL, a style or a script. Use `esc_html()` unless the answer must carry markup. Do not rely on an instruction in the prompt such as "answer in plain text".
