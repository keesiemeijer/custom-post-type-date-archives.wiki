Filters can be used to change (override) the default settings or behavior of the plugin.

### cptda_publish_future_posts
This filter allows you to disable the publishing of scheduled posts for all post types that have [support for publishing scheduled posts](https://github.com/keesiemeijer/custom-post-type-date-archives/wiki/Adding-Date-Archives-in-Your-Theme#future-dates). The scheduled posts will still display in the date archives itself. Use it in your (child) theme's functions.php file.
```php
// Disable publishing scheduled posts
add_filter( 'cptda_publish_future_posts', '__return_false' );
```
**Notice** Single post pages for scheduled posts will be going to a 404. Make sure you don't link to them in your theme's [date archive templates](https://developer.wordpress.org/themes/basics/template-hierarchy/#date) if you use the code above.

### cptda_publish_future_{$post_type}
This filter allows you to disable the publishing of scheduled posts for a **specific** post type that has [support for publishing scheduled posts](https://github.com/keesiemeijer/custom-post-type-date-archives/wiki/Adding-Date-Archives-in-Your-Theme#future-dates). The scheduled posts will still display in the date archives itself. Use it in your (child) theme's functions.php file. Here is an example for the post type `events` 
```php
// Disable publishing scheduled posts for the post type events
add_filter( 'cptda_publish_future_events', '__return_false' );
```
**Notice** Single post pages for scheduled posts will be going to a 404. Make sure you don't link to them in your theme's [date archive templates](https://developer.wordpress.org/themes/basics/template-hierarchy/#date) if you use the code above.