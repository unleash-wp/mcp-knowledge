---
slug: build-logged-in-page
title: "How to make a page for logged-in users only"
type: guide
status: released
wordpress:
  min: "5.0"
source: "https://developer.wordpress.org/reference/functions/auth_redirect/"
summary: "auth_redirect() on template_redirect sends visitors to the login form and back, but it guards the page template only: the text stays readable through REST, feed and search unless the page is private."
fix: "Call auth_redirect() on template_redirect for the page, then current_user_can(); set the page to private when its text must not be readable through REST, feeds or search."
aliases: ["members only", "login required", "only for logged in users", "restrict page", "private page", "redirect to login", "members area", "protected page", "page only for logged-in users", "auth_redirect"]
updated: 2026-12-20
---

## Why

A redirect protects the template, not the content. The same text can still appear in the REST API, search, feeds or a page cache. For content that must stay secret set the post status to private, which hides it from visitors everywhere. For a members area that is shown to everyone who has an account, redirect on `template_redirect`: `auth_redirect()` sends a visitor to the login form and brings them back, and does nothing for people who are logged in. WordPress sends no-cache headers to logged-in users; make sure your page cache plugin does not store the page for visitors.

## Right

```php
<?php
add_action(
	'template_redirect',
	function () {
		// Match one page by its full path or ID: a bare slug matches a page of that name at any level.
		// This guards the template only. REST, feeds and search still show the text unless the page is private.
		if ( ! is_page( 'club/members' ) ) {
			return;
		}
		auth_redirect();
		if ( ! current_user_can( 'read' ) ) {
			wp_die( esc_html__( 'You are not allowed to see this page.', 'acme' ), '', array( 'response' => 403 ) );
		}
	}
);
```

## Test

Open the page logged out: the login form must show and, after login, the page. Open it in a second browser as a user from another site of a network: 403. Open `/wp-json/wp/v2/pages?slug=members` logged out: if the text shows, the page is not protected, make it private. Create a second page with the slug `members` under another parent: it must stay public.

## Applies to

Single pages and archives on the front end. For a whole section build the check around a post type or a template. Gating by role name is wrong, see the guide on roles and capabilities.
