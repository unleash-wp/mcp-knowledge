---
slug: build-dataviews-admin-page
title: "How to build an admin page with DataViews and DataForm"
type: guide
status: released
wordpress:
  min: "7.2"
source: "https://developer.wordpress.org/block-editor/reference-guides/packages/packages-dataviews/"
summary: "WordPress does not ship @wordpress/dataviews as a script for plugins: add the npm package, import it from @wordpress/dataviews/wp, keep the view in state, fetch a batch of records with core-data and pass paginationInfo, and edit one record with DataForm."
fix: "Install @wordpress/dataviews, import DataViews and DataForm from @wordpress/dataviews/wp, load records with useEntityRecords() for the current view, and load wp-components as a style dependency."
aliases: ["DataViews", "DataForm", "dataviews admin page", "filterSortAndPaginate", "useEntityRecords"]
updated: 2026-12-20
---

## Why

WordPress 7.2 does not register `@wordpress/dataviews` as a script or script module, so a plugin bundles the package: `npm install @wordpress/dataviews` and build with `@wordpress/scripts`. Import from `@wordpress/dataviews/wp`, the build for WordPress, which leaves out only the packages that WordPress shares at runtime. Copy `@wordpress/dataviews/build-style/style.css` into the build and load it with `wp-components` as a style dependency. `DataViews` shows data and reports changes. It needs `data`, `fields`, a `view` (layout, page, `perPage`, search, sort, filters), `onChangeView`, `paginationInfo` and `defaultLayouts`. It fetches nothing: derive the request from the view and take the totals from `useEntityRecords()`. For small local data, `filterSortAndPaginate( data, view, fields )` does it in the browser. Set `enableSorting: false` on fields the server cannot order by. A primary action needs an `icon`. `DataForm` edits one item: `data`, `fields`, a `form` listing field ids, and an `onChange` that gets only the changed values. The PHP side is the menu page with its capability and the enqueue calls, as in the first comment lines of the code.

## Right

```js
// PHP: add_menu_page( 'Posts', 'Posts', 'edit_posts', 'acme-posts', function () { echo '<div id="acme-root"></div>'; } );
// On admin_enqueue_scripts for that page: wp_enqueue_script() with the asset file's dependencies and version,
// and wp_enqueue_style() for the copied style.css with array( 'wp-components' ) as dependency.
import { createRoot, useState } from '@wordpress/element';
import { useEntityRecord, useEntityRecords } from '@wordpress/core-data';
import { DataViews, DataForm } from '@wordpress/dataviews/wp';
import { Button } from '@wordpress/components';
import { __ } from '@wordpress/i18n';

const fields = [
	{ id: 'title', label: __( 'Title', 'acme' ), type: 'text', getValue: ( { item } ) => item.title?.raw ?? item.title },
	{ id: 'date', label: __( 'Date', 'acme' ), type: 'datetime', readOnly: true },
	{ id: 'status', label: __( 'Status', 'acme' ), enableSorting: false, readOnly: true },
];

function Posts() {
	const [ view, setView ] = useState( { type: 'table', page: 1, perPage: 10, search: '', titleField: 'title', fields: [ 'date', 'status' ], sort: { field: 'date', direction: 'desc' } } );
	const [ id, setId ] = useState();
	const { records, totalItems, totalPages, isResolving } = useEntityRecords( 'postType', 'post', {
		context: 'edit', page: view.page, per_page: view.perPage, search: view.search, orderby: view.sort?.field, order: view.sort?.direction,
	} );
	const { editedRecord, edit, save, hasEdits, hasResolved } = useEntityRecord( 'postType', 'post', id, { enabled: !! id } );
	const actions = [ { id: 'edit', label: __( 'Edit', 'acme' ), callback: ( [ item ] ) => setId( item.id ) } ];

	return (
		<>
			<DataViews data={ records ?? [] } fields={ fields } view={ view } onChangeView={ setView } actions={ actions }
				paginationInfo={ { totalItems: totalItems ?? 0, totalPages: totalPages ?? 1 } } isLoading={ isResolving } defaultLayouts={ { table: {} } } />
			{ id && hasResolved && (
				<form onSubmit={ ( event ) => { event.preventDefault(); save(); } }>
					<DataForm data={ editedRecord } fields={ fields } form={ { fields: [ 'title' ] } } onChange={ edit } />
					<Button variant="primary" type="submit" disabled={ ! hasEdits }>{ __( 'Save', 'acme' ) }</Button>
				</form>
			) }
		</>
	);
}

createRoot( document.getElementById( 'acme-root' ) ).render( <Posts /> );
```

## Test

Open the page: the table must list the records with title, date and status. Sort, search and go to the next batch: each step must send a new request. Choose Edit on a row, change the title and save: the row must show the new title. As a user without `edit_posts`, the screen must be blocked.

## Applies to

Admin screens that list and edit records from the server. Only 7.2 was tested; the lowest WordPress depends on the bundled package, which uses the shared `wp-data`, `wp-hooks`, `wp-i18n` and `wp-date`.
