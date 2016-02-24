Filters can be used to change (override) the default settings or behavior of the plugin.

### cpda_add_admin_pages
Filter whether to add admin pages to custom post type menus. To not create admin pages use this in your (child) theme's functions.php file.
```php
// Don't create admin pages for this plugin
add_filter( 'cpda_add_admin_pages', '__return_false' );
```

### cpda_add_admin_page_{$post_type}
Filter whether to add an admin page to a specific custom post type menu. For example, don't create the admin page for a post type `events`. Use it in your (child) theme's functions.php file.
```php
// Don't create an admin page for the post type events
add_filter( 'cpda_add_admin_page_events', '__return_false' );
```

### cptda_publish_future_posts
This filter allows you to disable the publishing of scheduled posts for all post types that have [support for publishing scheduled posts](https://github.com/keesiemeijer/custom-post-type-date-archives/wiki/Adding-Date-Archives-in-Your-Theme#future-dates). The scheduled posts will still display in the date archives itself. Use it in your (child) theme's functions.php file.
```php
// Disable publishing of scheduled posts
add_filter( 'cptda_publish_future_posts', '__return_false' );
```
**Notice** Single post pages for scheduled posts will be going to a 404. Make sure you don't link to them in your theme's [date archive templates](https://developer.wordpress.org/themes/basics/template-hierarchy/#date) if you use the code above.

### cptda_publish_future_{$post_type}
This filter allows you to disable the publishing of scheduled posts for a **specific** post type that has [support for publishing scheduled posts](https://github.com/keesiemeijer/custom-post-type-date-archives/wiki/Adding-Date-Archives-in-Your-Theme#future-dates). The scheduled posts will still display in the date archives itself. Here is an example for the post type `events`. Use it in your (child) theme's functions.php file. 
```php
// Disable publishing of scheduled posts for the post type events
add_filter( 'cptda_publish_future_events', '__return_false' );
```
**Notice** Single post pages for scheduled posts will be going to a 404. Make sure you don't link to them in your theme's [date archive templates](https://developer.wordpress.org/themes/basics/template-hierarchy/#date) if you use the code above.

### cptda_post_stati
Filter post stati for date archives. For example, add status `draft` to display draft posts in the date archives. Use it in your (child) theme's functions.php file.
```php
add_filter( 'cptda_publish_future_events', 'add_draft_status', 10, 2 );
function add_draft_status( $post_status, $post_type ) {
    // add draft post status
    $post_status[] = 'draft';

    return $post_status;
}
```
### cptda_flush_rewrite_rules
Filter whether to disable the automatic flushing of rewrite rules. Rewrite rules are automatically flushed by this plugin on the front end. They are only flushed when the date rewrite rules for custom post types don't exist yet. If disabled you'll have to update the rewrite rules manually by going to wp-admin > Settings > Permalinks. Example to disable automatic flushing of the rewrite rules. Use it in your (child) theme's functions.php file.

```php
// Disable automatic flushing of rewrite rules
add_filter( 'cptda_flush_rewrite_rules', '__return_false' );
```

### cptda_get_calendar
Filter the HTML calendar output.

### cptda_get_day_link
Filter the day archive permalink.

### cptda_get_month_link
Filter the month archive permalink.

### cptda_get_year_link
Filter the year archive permalink.
