# Developer Reference

WP Reset Filters deliberately exposes a very small implementation surface.

## Enqueued assets

- Style handle: `wp-reset-filters`
- Script handle: `wp-reset-filters`
- JavaScript configuration object: `WP_Reset_Filters`

The configuration object contains:

```js
{
    button_text: 'Reset',
    button_disabled: '' // or 'disabled'
}
```

## PHP helpers

### `wp_reset_filters_get_plugin_url()`

Returns the plugin directory URL used for its assets.

### `wp_reset_filters_get_asset_version()`

Returns the asset version used for browser cache busting.

## DOM contract

The JavaScript expects:

- `#post-query-submit` for the existing Filter button.
- `#adminmenu li.current a.current` for the unfiltered destination.

It inserts a button with the `#wp-reset-filters` identifier.

## Extension policy

There is currently no settings API or plugin-specific PHP filter. Integrations should prefer WordPress's standard list-table and administration-menu contracts rather than modifying the plugin's generated markup.

Behavior changes are developed in the [GitHub repository](https://github.com/stuttter/wp-reset-filters).
