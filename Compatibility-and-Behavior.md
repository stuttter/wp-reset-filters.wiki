# Compatibility and Behavior

## WordPress list tables

The plugin targets the standard filter submit button with the `#post-query-submit` identifier. This covers common post-type list tables and compatible administration screens.

## Other plugins

WP Reset Filters can work beside plugins that add controls to the standard WordPress filter form. It does not need to know what those controls mean; resetting simply returns to the section's base administration URL.

It pairs naturally with [WP Pretty Filters](https://wordpress.org/plugins/wp-pretty-filters/) and [WP Chosen](https://wordpress.org/plugins/wp-chosen/).

## Navigation behavior

The reset destination is read from the current item in WordPress's administration menu. This deliberately removes the filter query string instead of trying to reconstruct it one argument at a time.

## JavaScript requirement

The button is inserted and handled with JavaScript. If administration JavaScript is disabled or another script prevents the plugin asset from running, no Reset button is added.

## Multisite

The plugin has no stored settings and creates no database tables. Its administration behavior is site-local and follows whichever list table is currently open.
