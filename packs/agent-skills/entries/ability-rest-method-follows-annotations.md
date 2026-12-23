---
slug: ability-rest-method-follows-annotations
title: "Ability run through REST with the wrong HTTP method"
type: guide
status: released
wordpress:
  min: "6.9"
source: "https://github.com/WordPress/wordpress-develop/blob/6a222c3a55efc98072b6acfed96ddabc0eb531d1/src/wp-includes/rest-api/endpoints/class-wp-rest-abilities-v1-run-controller.php"
summary: "The REST run route picks the allowed HTTP method from the annotations: GET for readonly, DELETE for destructive and idempotent, POST for the rest; any other method answers 405."
fix: "Call read-only abilities with GET and input in the query string, and writes with POST and input in the JSON body."
aliases: ["wp-abilities/v1 run", "rest_ability_invalid_method", "405 ability", "ability GET POST", "input query", "ability REST method"]
updated: 2026-12-20
---

## Why

The run route accepts all methods because abilities are not known when routes are registered. `validate_request_method()` then compares the request with the annotations and returns 405 with `rest_ability_invalid_method`. A wrong annotation therefore changes the public API: marking a writing ability `readonly` makes it callable by GET, and a forgotten `readonly` forces clients to POST for a plain read. Input travels in the `input` query argument for GET and DELETE and in the body key `input` for POST, and up to WordPress 7.2 input sent in the other place arrives as null; the development version for 7.3 answers 400 with `rest_ability_invalid_input_location`.

## Wrong

```bash
curl --user "admin:abcd EFGH 1234 ijkl MNOP 6789" -X POST \
  -H "Content-Type: application/json" -d '{"input":{"per_page":5}}' \
  "https://example.com/wp-json/wp-abilities/v1/abilities/acme/list-books/run"
```

## Right

```bash
curl --user "admin:abcd EFGH 1234 ijkl MNOP 6789" \
  "https://example.com/wp-json/wp-abilities/v1/abilities/acme/list-books/run?input%5Bper_page%5D=5"
```

## Test

For a read-only ability the GET call above must answer 200 and the POST call 405. For a writing ability the results are reversed. The ability must have `meta.show_in_rest` set, or both answer 404.

## Applies to

Abilities exposed through the `wp-abilities/v1` namespace on WordPress 6.9 and later. The development version for 7.3 also lets idempotent destructive abilities use PUT.
