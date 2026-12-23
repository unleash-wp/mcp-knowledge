---
slug: xml-import-external-entities
title: "Parsing an uploaded XML, feed or WXR file with LIBXML_NOENT, LIBXML_DTDLOAD or substituteEntities"
type: security
status: released
topic: untrusted-input
wordpress: {}
source: "https://www.php.net/manual/en/function.libxml-disable-entity-loader.php"
summary: "With PHP 8 and libxml 2.9 or newer, parsing XML with default flags loads no external entities. The danger comes back when code adds LIBXML_NOENT or LIBXML_DTDLOAD, sets substituteEntities, or runs on an old PHP; then a file from a stranger can make the server read local files or fetch addresses."
fix: "Parse with default flags plus LIBXML_NONET, never pass LIBXML_NOENT, LIBXML_DTDLOAD or LIBXML_PARSEHUGE, and as a second line refuse a parsed document that has a doctype."
aliases: ["XXE", "XML external entity", "simplexml_load_string", "DOMDocument loadXML", "LIBXML_NOENT", "LIBXML_DTDLOAD", "LIBXML_NONET", "libxml_disable_entity_loader", "WXR import", "xml import plugin", "RSS parse", "XMLReader SUBST_ENTITIES", "CWE-611"]
updated: 2026-12-20
---

## Why

An XML file may declare entities, and an external entity points at a file or an address that the parser then reads and puts into the document. If the server parses a file from a stranger this way, the reader of the result can see local files or the server can be sent to internal addresses. Many old snippets switch this on without need: `LIBXML_NOENT` (replace entities by their text), `LIBXML_DTDLOAD` (load the document type definition) or the DOM property `substituteEntities`, and `XMLReader::setParserProperty( XMLReader::SUBST_ENTITIES, true )`.

What PHP does today decides how bad this is. Since libxml 2.9.0 external entities are not loaded by default, and PHP 8.0 deprecated `libxml_disable_entity_loader()` for that reason. Tried on PHP 8.4 with libxml 2.9.13 and an entity naming a harmless local file: the default parse left it empty, and the same parse with `LIBXML_NOENT` returned the file text. So `simplexml_load_string( $xml )` or `DOMDocument::loadXML( $xml )` with default flags is not the problem on current hosts. It stays a problem when the flags above are present, on old PHP 7 hosts with an old libxml, and with `LIBXML_PARSEHUGE`, which removes the parser limits that stop entity-expansion bombs. `DOMDocument::load( $url )` with an address from the request is an outbound request and belongs to `ssrf-request-to-user-supplied-url`.

Core follows this. A search of `wp-includes` and `wp-admin` finds no use of `LIBXML_NOENT` or `LIBXML_DTDLOAD`. The XML-RPC reader (`IXR_Message`) removes a leading DOCTYPE and refuses the message if one is left. SimplePie strips a DOCTYPE without internal subset, declares only its own HTML entities, and parses with `xml_parser` or, as a fallback, `XMLReader`, without entity substitution. The bundled getID3 comments on the same libxml rule. The WordPress Importer is a separate plugin; read its parser before relying on it.

## Wrong

```php
<?php
function acme_read_import( $contents ) {
	return simplexml_load_string( $contents, 'SimpleXMLElement', LIBXML_NOENT | LIBXML_DTDLOAD );
}
```

## Right

```php
<?php
function acme_read_import( $contents ) {
	$previous = libxml_use_internal_errors( true );
	$dom      = new DOMDocument();
	$loaded   = $dom->loadXML( $contents, LIBXML_NONET );
	libxml_clear_errors();
	libxml_use_internal_errors( $previous );
	if ( ! $loaded ) {
		return new WP_Error( 'acme_xml_invalid', __( 'The file is not valid XML.', 'acme' ) );
	}
	if ( null !== $dom->doctype ) {
		return new WP_Error( 'acme_xml_doctype', __( 'This file type declaration is not allowed.', 'acme' ) );
	}
	return simplexml_import_dom( $dom );
}
```

## Test

Call the function with `<a>text</a>`: it returns an object. With a broken file such as `<a>` it returns `acme_xml_invalid`. Call it with `<!DOCTYPE a [<!ENTITY e "hello">]><a>&e;</a>`, which holds only a harmless internal entity: it returns the `acme_xml_doctype` error. Do not test with an entity that points at a real file on a shared server.

## Applies to

Importers, feed readers, sitemap and settings upload, and any code that parses XML from a visitor, an admin upload or a remote server. The main protection is the flags: default plus `LIBXML_NONET`. Checking `$dom->doctype` after parsing is the second line, and unlike a text search it also sees a file in UTF-16 with a byte order mark. It runs after parsing, so it does not stop an old libxml from loading an entity: on PHP below 8, call `$previous = libxml_disable_entity_loader( true );` before parsing and restore it with `libxml_disable_entity_loader( $previous );` afterwards, because the setting holds for the whole process.
