---
slug: ai-safety-personal-data
title: "Sending personal data to an AI provider without need or notice"
type: security
status: released
wordpress:
  min: "7.0"
source: "https://developer.wordpress.org/reference/functions/wp_add_privacy_policy_content/"
summary: "Everything in a prompt leaves the site for the provider, so sending whole comments, orders or user records shares names and addresses that the job does not need."
fix: "Send only the fields the job needs, leave out names, mail addresses and IP addresses, and suggest a privacy policy text on admin_init."
aliases: ["ai privacy", "gdpr ai", "personal data in prompt", "privacy policy ai", "wp_add_privacy_policy_content", "send comments to openai"]
updated: 2026-12-22
---

## Why

A prompt is a request to an outside company. An object passed through `wp_json_encode()` takes every public field with it: for a comment that includes the mail address and the IP address of the writer, although a summary needs only the text. Removing those fields is not a full protection, because people write names into the text itself, so think about whether the feature should run on such data at all.

The site owner has to tell visitors where their data goes. `wp_add_privacy_policy_content()` puts your suggested wording into the privacy policy guide. Call it on `admin_init`; earlier it only raises a notice. Name the fact that a provider receives the text, not a legal promise you cannot keep. Which provider it is depends on the site.

## Wrong

```php
<?php
function acme_summarize_comment( WP_Comment $comment ) {
	return wp_ai_client_prompt( 'Summarize: ' . wp_json_encode( $comment->to_array() ) )->generate_text();
}
```

## Right

```php
<?php
function acme_summarize_comment( WP_Comment $comment ) {
	$text = wp_strip_all_tags( $comment->comment_content );
	return wp_ai_client_prompt( 'Summarize: ' . mb_substr( $text, 0, 2000 ) )->generate_text();
}

add_action(
	'admin_init',
	function () {
		wp_add_privacy_policy_content(
			'Acme',
			wp_kses_post( __( 'Comment texts are sent to the AI provider of this site to write summaries.', 'acme' ) )
		);
	}
);
```

## Test

Watch the outgoing request with the filter `pre_http_request`. With the Wrong code the body holds the mail address of the writer, with the Right code it does not. The wording shows up in the policy guide under Settings, Privacy.

## Applies to

Features that put comments, form entries, orders or profiles into a prompt on WordPress 7.0 and later. A personal data export or erasure has to cover what you store from the answers.
