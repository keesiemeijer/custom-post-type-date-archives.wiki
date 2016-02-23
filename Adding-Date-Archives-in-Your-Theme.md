Besides [adding date archives in the dashboard](https://github.com/keesiemeijer/custom-post-type-date-archives/wiki/Adding-Date-Archives) you can add support for date archives in your (child) theme's functions.php file by using the [add_post_type_support()](http://codex.wordpress.org/Function_Reference/add_post_type_support) function.

Add `date-archives` to the `$supports` parameter and this plugin will add the rewrite rules needed.
Registered custom post types need to have the `has_archive` parameter set to `true` for it to have date archives added. See the example below.

For example, add date archives to a `events` custom post type. Put this in your (child) theme's functions.php file. 

```php
function post_type_events_init() {

	$args = array(
		'label'       => 'Events',
		'public'      => true, // required for date archives
		'has_archive' => true, // required for date archives
	);

	// Registering the events custom post type.
	register_post_type( 'events', $args );

	// Adding date archives support to the events custom post type.
	add_post_type_support( 'events', array( 'date-archives' ) );
}

add_action( 'init', 'post_type_events_init' );
```

**Note** The functions [register_post_type()](https://codex.wordpress.org/Function_Reference/register_post_type) and [add_post_type_support()](https://codex.wordpress.org/Function_Reference/add_post_type_support) should be called using the `init` action hook, like in the example above.

### Future Dates ###
Besides [adding support for posts with future dates in the dashboard](https://github.com/keesiemeijer/custom-post-type-date-archives/wiki/Adding-Date-Archives) you can add it in your (child) theme's functions.php file by using the [add_post_type_support()](http://codex.wordpress.org/Function_Reference/add_post_type_support) function.

Add `publish-future-posts` to the `$supports` parameter and this plugin will display future posts in the date archives for that post type.

```php
function post_type_events_init() {

	$args = array(
		'label'       => 'Events',
		'public'      => true, // required for date archives
		'has_archive' => true, // required for date archives
	);

	// Registering the events custom post type.
	register_post_type( 'events', $args );

	// Adding date archives support and future posts support to the events custom post type.
	add_post_type_support( 'events', array( 'date-archives', 'publish-future-posts' ) );
}

add_action( 'init', 'post_type_events_init' );
```

The scheduled posts will now be displayed in the date archives for that post type. **New** published posts with a scheduled future date will automatically be published instead of scheduled. To also update old scheduled posts with the post status `publish` see the Wiki about [scheduled posts](https://github.com/keesiemeijer/custom-post-type-date-archives/wiki/Scheduled-Posts)

**Note** The functions [register_post_type()](https://codex.wordpress.org/Function_Reference/register_post_type) and [add_post_type_support()](https://codex.wordpress.org/Function_Reference/add_post_type_support) should be called using the `init` action hook, like in the example above.