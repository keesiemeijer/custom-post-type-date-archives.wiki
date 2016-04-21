Feeds are created for all custom post types that have date archives. 

To disable all custom post type date archive feeds put this in your (child) theme's functions.php
```php
add_filter( "cptda_date_archives_feed", '__return_false' );
```

To disable feeds for a specific custom post type date archive feed (e.g. events) put this in your (child) theme's functions.php
```php
// remove event feeds
add_filter( "cptda_events_date_archives_feed", '__return_false' );
```