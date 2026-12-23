---
slug: build-core-data-entity-form
title: "How to load, edit and save an entity with useSelect"
type: guide
status: released
wordpress:
  min: "6.7"
source: "https://developer.wordpress.org/block-editor/how-to-guides/data-basics/"
summary: "Read a record with getEntityRecord() and getEditedEntityRecord() through useSelect(), change it with editEntityRecord(), and persist it with saveEditedEntityRecord() from the core-data store; the store does the REST calls."
fix: "Select from coreStore in useSelect(), dispatch editEntityRecord() on every change and saveEditedEntityRecord() on submit, and check canUser() before you show the form."
aliases: ["core-data", "useSelect", "useDispatch", "getEntityRecord", "editEntityRecord", "saveEditedEntityRecord", "useEntityRecord"]
updated: 2026-12-20
---

## Why

The `core` store, imported as `store` from `@wordpress/core-data`, caches the records of WordPress entities and talks to the server for you. A selector call such as `getEntityRecord( 'postType', 'post', 12 )` starts the request the first time, and `useSelect()` re-renders the component when the data arrives. Edits stay in the store until you save: `editEntityRecord()` records them, `getEditedEntityRecord()` returns the record with the edits applied, `hasEditsForEntityRecord()` tells whether there is anything to save, and `saveEditedEntityRecord()` sends only the changed fields. Show the edited record in the form, not a copy in `useState`. Use `isSavingEntityRecord()` to disable the button and `getLastEntitySaveError()` after a failed save. `canUser( 'update', { kind, name, id } )` tells whether the current user may write, and is `undefined` until it has been checked; `canUserEditEntityRecord()` is deprecated since 6.7. Singletons such as `root`, `site` take no id. `( 'root', 'media' )` is deprecated since 6.9: use `( 'postType', 'attachment' )`. `useEntityRecord()` wraps record, edit and save in one hook. Notices go into the `core/notices` store. The editor shows them itself, but an admin screen must render them: `InlineNotices` and `SnackbarNotices` from `@wordpress/notices` do that in 7.2; older versions use `NoticeList` or `SnackbarList` from `@wordpress/components`.

## Right

```js
import { store as coreStore } from '@wordpress/core-data';
import { useSelect, useDispatch, useRegistry } from '@wordpress/data';
import { InlineNotices, SnackbarNotices, store as noticesStore } from '@wordpress/notices';
import { Button, Spinner, TextControl } from '@wordpress/components';
import { __ } from '@wordpress/i18n';

export function SiteTitleForm() {
	const { title, canEdit, isSaving, hasEdits, isLoaded } = useSelect( ( select ) => {
		const core = select( coreStore );
		core.getEntityRecord( 'root', 'site' );
		return {
			title: core.getEditedEntityRecord( 'root', 'site' )?.title ?? '',
			canEdit: core.canUser( 'update', { kind: 'root', name: 'site' } ),
			isSaving: core.isSavingEntityRecord( 'root', 'site' ),
			hasEdits: core.hasEditsForEntityRecord( 'root', 'site' ),
			isLoaded: core.hasFinishedResolution( 'getEntityRecord', [ 'root', 'site' ] ),
		};
	}, [] );
	const { editEntityRecord, saveEditedEntityRecord } = useDispatch( coreStore );
	const { createSuccessNotice, createErrorNotice } = useDispatch( noticesStore );
	const registry = useRegistry();

	if ( ! isLoaded ) {
		return <Spinner />;
	}

	const save = async ( event ) => {
		event.preventDefault();
		const saved = await saveEditedEntityRecord( 'root', 'site' );
		if ( saved ) {
			createSuccessNotice( __( 'Site title saved.', 'acme' ), { type: 'snackbar' } );
		} else {
			const error = registry.select( coreStore ).getLastEntitySaveError( 'root', 'site' );
			createErrorNotice( error?.message ?? __( 'The site title could not be saved.', 'acme' ) );
		}
	};

	return (
		<>
			<InlineNotices />
			<form onSubmit={ save }>
				<TextControl
					label={ __( 'Site title', 'acme' ) }
					value={ title }
					disabled={ ! canEdit }
					onChange={ ( value ) => editEntityRecord( 'root', 'site', undefined, { title: value } ) }
				/>
				<Button variant="primary" type="submit" disabled={ ! canEdit || ! hasEdits || isSaving } accessibleWhenDisabled>
					{ __( 'Save', 'acme' ) }
				</Button>
			</form>
			<SnackbarNotices />
		</>
	);
}
```

## Test

Load the screen: a spinner must give way to the form with the current title. Edit the text: Save becomes enabled. Save and reload: the new title must be there, and Settings, General must show it. Log in as a user without the right to change settings: the field must be disabled. Block the request in the browser tools and save: the error must appear as a notice on the screen.

## Applies to

Editor sidebars and admin screens that use WordPress records: posts, terms, users, site settings. Plugin tables and options that WordPress does not describe as entities need their own route, or `addEntities()` to register one. The script needs the `wp-core-data`, `wp-data` and `wp-notices` handles, which the build lists.
