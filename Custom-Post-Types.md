Custom post types can be [registered](https://codex.wordpress.org/Function_Reference/register_post_type) in your theme or plugins. A custom post type needs to have archives and be publicly queryable for date archives to be added. This means that the parameters `public`, `has_archive` and `publicly_queryable` have to be set to `true` when registering a custom post type.

###Example
```php
function register_post_type_events() {

    $args = array(
        'label'              => 'Events',
        'public'             => true, // required for date archives
        'has_archive'        => true, // required for date archives
        'publicly queryable' => true, // required for date archives
    );

    // Registering the events custom post type.
    register_post_type( 'events', $args );
}

add_action( 'init', 'register_post_type_events' );
```

For more information about registering a post type visit the codex about the [register_post_type()](https://codex.wordpress.org/Function_Reference/register_post_type) function.