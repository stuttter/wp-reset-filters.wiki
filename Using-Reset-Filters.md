# Using Reset Filters

WP Reset Filters is intentionally small. It improves the existing WordPress list-table workflow instead of introducing a separate interface.

## Apply and clear a filter

1. Select one or more filters supplied by WordPress or another plugin.
2. Select **Filter**.
3. Review the narrowed list.
4. Select **Reset** when you want the complete list again.

Reset navigates to the current administration menu item's base URL. For example, resetting a filtered Posts list returns to `edit.php`.

## Button states

- **Disabled:** the current page was not reached through a standard filter submission.
- **Enabled:** WordPress included `filter_action` in the request after the Filter button was used.

Following a category link or manually adding query arguments may narrow a list without enabling Reset. Submit the screen's **Filter** form to use the intended workflow.

## Where it appears

The script loads throughout WordPress administration, then enhances screens that contain WordPress's standard `#post-query-submit` filter button. Screens with custom markup may not be detected automatically.
