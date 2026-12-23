---
slug: ai-client-embeddings
title: "Embeddings in WordPress 7.2 with wp_ai_client_embedding()"
type: change
status: released
wordpress:
  min: "7.2"
source: "https://developer.wordpress.org/reference/functions/wp_ai_client_embedding/"
summary: "WordPress 7.2 adds wp_ai_client_embedding(), which needs an explicit model, returns Embedding objects or a WP_Error, and has its own wp_ai_client_prevent_embedding filter."
fix: "Call wp_ai_client_embedding() with using_provider_model(), check is_supported(), and store the provider and model next to every vector."
aliases: ["wp_ai_client_embedding", "generate_embedding", "vector search wordpress", "semantic search", "using_provider_model", "wp_ai_client_prevent_embedding", "7.2 ai"]
updated: 2026-12-22
---

## Why

An embedding is a list of numbers that stands for a text, so that similar texts can be found. Since 7.2 core has its own builder for it. The prompt builder cannot generate embeddings, it can only ask with `is_supported_for_embedding_generation()`, and no vector table and no search come with it: storing and comparing is your job.

You must name the model with `using_model()` or `using_provider_model()`. Core picks none, because vectors from two models cannot be compared. `generate_embedding()` returns one `Embedding`, `generate_embeddings()` a list for several inputs, both or a `WP_Error`. Read the numbers with `getValues()`. Blocking and watching are separate from prompts: the filter is `wp_ai_client_prevent_embedding` and the actions are `wp_ai_client_before_generate_embedding` and `wp_ai_client_after_generate_embedding`.

## Right

```php
<?php
function acme_embed_post( int $post_id ) {
	if ( ! function_exists( 'wp_ai_client_embedding' ) ) {
		return new WP_Error( 'acme_needs_72', __( 'This needs WordPress 7.2.', 'acme' ) );
	}
	$text = trim( wp_strip_all_tags( get_post_field( 'post_content', $post_id ) ) );
	if ( '' === $text ) {
		return new WP_Error( 'acme_no_text', __( 'This post has no text.', 'acme' ) );
	}
	$builder = wp_ai_client_embedding( mb_substr( $text, 0, 8000 ) )
		->using_provider_model( 'openai', 'text-embedding-3-small' );
	if ( ! $builder->is_supported() ) {
		return new WP_Error( 'acme_no_model', __( 'No embedding model is set up.', 'acme' ) );
	}
	$embedding = $builder->generate_embedding();
	if ( is_wp_error( $embedding ) ) {
		return $embedding;
	}
	update_post_meta(
		$post_id,
		'_acme_vector',
		array(
			'model'  => 'openai/text-embedding-3-small',
			'values' => $embedding->getValues(),
		)
	);
	return true;
}
```

## Test

On 7.2 with a provider that offers embeddings, run it for a post and read the meta value. Without a key `is_supported()` is false. On 7.1 the function returns `acme_needs_72` instead of a fatal error.

## Applies to

Related posts, semantic search and grouping of content on WordPress 7.2 and later. The provider and model names are examples; which models exist depends on the provider plugin of the site. Do not send drafts or private posts unless the site owner expects it.
