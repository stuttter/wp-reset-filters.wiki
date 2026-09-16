# Troubleshooting and FAQ

## Why is Reset disabled?

Reset is enabled after the screen's standard **Filter** form is submitted. A list can also become narrowed by following a link or manually changing the URL; those routes may not include WordPress's `filter_action` request value.

## Why do I not see the button?

Confirm that:

1. WP Reset Filters is active.
2. The screen contains WordPress's standard **Filter** button.
3. Administration JavaScript is working without errors.
4. No optimization or security plugin is blocking the `wp-reset-filters` asset handles.

## Does it erase posts or settings?

No. Reset only changes the browser location to the current administration section's unfiltered URL. It does not delete or update content.

## Does it add a settings screen or database tables?

No. The plugin has no settings and creates no tables.

## Does it reset search results?

The plugin is attached to the list table's Filter control. Its reset destination removes the page's query string, which also clears other URL-based list state when the button is available.

## Where should I report a problem?

- General support: [WordPress.org support forum](https://wordpress.org/support/plugin/wp-reset-filters/)
- Reproducible bugs and development: [GitHub issues](https://github.com/stuttter/wp-reset-filters/issues)

Include the WordPress version, PHP version, affected administration URL, and any browser-console error.
