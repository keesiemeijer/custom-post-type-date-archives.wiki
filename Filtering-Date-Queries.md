If you want to change the query for custom post type date archives you'll have to change the query for the calendar, archives and recent posts as well. To change the query for archives you can use the [pre_get_posts](https://developer.wordpress.org/reference/hooks/pre_get_posts/) action.

### Filters and actions
* [Custom Date Archive Query](https://github.com/keesiemeijer/custom-post-type-date-archives/wiki/Filtering-Date-Queries#custom-date-archive-query)
* [Calendar Query](https://github.com/keesiemeijer/custom-post-type-date-archives/wiki/Filtering-Date-Queries#calendar-query)
* [Archives Query](https://github.com/keesiemeijer/custom-post-type-date-archives/wiki/Filtering-Date-Queries#archives-query)
* [Recent Posts Query](https://github.com/keesiemeijer/custom-post-type-date-archives/wiki/Filtering-Date-Queries#recent-posts-query)

## Custom Date Archive Query
You can change the custom post type date archive query with the  [pre_get_posts](https://developer.wordpress.org/reference/hooks/pre_get_posts/) action.

In the next example we exclude posts in the custom post type date archives with a specific category term `noarchive`. Put this in your (child) theme's functions.php
```php
add_action( 'pre_get_posts', 'exclude_cpt_date_archive_category' );

function exclude_cpt_date_archive_category( $query ) {
	// Check if the plugin is activated
	if ( ! function_exists( 'cptda_is_cpt_date' ) ) {
		return;
	}

	// not an admin page and is the main query for a cpt date archive
	if ( ! is_admin() && $query->is_main_query() && cptda_is_cpt_date() ) {
		$tax_query = array(
			array(
				'taxonomy' => 'category',
				'field'    => 'slug',
				'terms'    => 'nocalendar',
				'operator' => 'NOT IN',
			),
		);

		$query->set( 'tax_query', $tax_query );
	}
}
```

## Calendar Query

The calendar can be filtered with the `cptda_calendar_data` filter.

### Filter: cptda_get_calendar_calendar_days

With this filter you can add custom days in the calendar. The next month and previous month dates can also be set with this filter. It's run just before the calendar queries for the current calendar days from the database. 

```php
apply_filters( 'cptda_calendar_data', $date, $post_type );
```

#### Example
In the next example we exclude posts (days) in the calendar with a specific category term `noarchive` and update the next and previous calendar dates. Put this in your (child) theme's functions.php

```php
add_filter( 'cptda_calendar_data', 'exclude_calendar_category_posts', 10, 2 );

/**
 * Test example in documentation
 */
function exclude_calendar_category_posts( $date, $post_type ) {

	/*
	 * The parameter $date is an array with current calendar date attributes.
	 *
	 * By default the $date['calendar_days'] is an empty array.
	 * If you provide an array with days it will be used by the calendar.
	 */
	$date['calendar_days'] = array();

	$current_date = array(
		'year'  => (int) $date['year'],
		'month' => (int) $date['month'],
	);

	// Get the post stati for the current post type
	$post_status = cptda_get_cpt_date_archive_stati( $post_type );

	// Query arguments to get posts (dates) for the current month with
	// posts with the 'noarchive' term excluded.
	$args = array(
		// Get all the posts for the current month
		'posts_per_page' => -1,

		// Get posts from post type and status.
		'post_type'   => $post_type,
		'post_status' => $post_status,

		// Get posts from current calendar month.
		'date_query' => array( $current_date ),

		// Exclude posts with `noarchive` category term from results.
		'tax_query' => array(
			array(
				'taxonomy' => 'category',
				'field'    => 'slug',
				'terms'    => array( 'noarchive' ),
				'operator' => 'NOT IN',
			),
		),
	);

	// Get the posts for the current calendar (with noarchive term excluded).
	$calendar_posts = get_posts( $args );

	if ( ! $calendar_posts ) {
		// Return false for 'calendar_days' if no posts were found.
		// This prevents the calendar querying for posts
		$date['calendar_days'] = false;
	} else {
		// Get the dates from the posts.
		$dates = wp_list_pluck( $calendar_posts, 'post_date' );

		foreach ( $dates as $day ) {
			// Get the day number from the post date.
			$date['calendar_days'][] = (int) date( 'j', strtotime( $day ) );
		}
	}

	/*
	 * The 'prev_year', 'prev_month', 'next_year' and 'next_month' values are
	 * by default an empty string.
	 *
	 * If you provide your own values it will be used by the calendar.
	 */

	// Query for the next archive month.
	$args['posts_per_page']       = 1;
	$args['date_query']           = array();
	$args['date_query']['before'] = $current_date;

	// Get post before the current calendar date (with 'noarchive term excluded').
	$post_before = get_posts( $args );

	if ( isset( $post_before[0]->post_date ) ) {
		// Get the date values from the post.
		$date['prev_year']  = (int) date( 'Y', strtotime( $post_before[0]->post_date ) );
		$date['prev_month'] = (int) date( 'n', strtotime( $post_before[0]->post_date ) );
	} else {
		// Return false for 'prev_year' or 'prev_month' if no posts are found.
		// This prevents the calendar querying for next and previous archive dates.
		$date['prev_year'] = false;
	}

	// Query for previous archive month.
	$args['date_query']          = array();
	$args['date_query']['after'] = $current_date;
	$args['order']               = 'ASC';

	// Get a post after the current calendar date (with 'noarchive term excluded').
	$post_after = get_posts( $args );

	if ( isset( $post_after[0]->post_date ) ) {
		// Get the date values from the post.
		$date['next_year']  = (int) date( 'Y', strtotime( $post_after[0]->post_date ) );
		$date['next_month'] = (int) date( 'n', strtotime( $post_after[0]->post_date ) );
	} else {
		// Return false for 'next_year' or 'next_month' if no posts are found.
		// This prevents the calendar querying for next and previous archive dates.
		$date['next_year'] = false;
	}

	return $date;
}
```

## Archives Query
You can filter the dates used in the archive widget with the `cptda_getarchives_where` and `cptda_getarchives_join` filters.
They are similar to the WordPress [getarchives_where](https://developer.wordpress.org/reference/hooks/getarchives_where/) and [getarchives_join](https://developer.wordpress.org/reference/hooks/getarchives_join/) filters.

These filters are changing the sql for the database. WordPress provides the functions [get_meta_sql](https://developer.wordpress.org/reference/functions/get_meta_sql/) or [get_tax_sql](https://developer.wordpress.org/reference/functions/get_tax_sql/) to get the sql needed for a meta or taxonomy query.

In the next example we exclude posts in the archives widget with a specific category term `noarchive` (as in the examples above). For this we use the WP function `get_tax_sql()` Put this in your (child) theme's functions.php file.

```php
add_filter( 'cptda_getarchives_join', 'exclude_archive_category_posts', 10, 2 );
add_filter( 'cptda_getarchives_where', 'exclude_archive_category_posts', 10, 2 );

function exclude_archive_category_posts( $sql, $args ) {
	global $wpdb;

	$tax_query = array(
		array(
			'taxonomy' => 'category',
			'field'    => 'slug',
			'terms'    => 'noarchive',
			'operator' => 'NOT IN',
		),
	);

	$tax_sql  = get_tax_sql( $tax_query, $wpdb->posts, 'ID' );
	$is_join  = isset( $tax_sql['join'] ) && $tax_sql['join'];
	$is_where = isset( $tax_sql['where'] ) && $tax_sql['where'];
	$action   = current_action();

	if ( $is_join && ( 'cptda_getarchives_join' === $action ) ) {
		$sql .= $tax_sql['join'];
	}

	if ( $is_where && ( 'cptda_getarchives_where' === $action ) ) {
		$sql .= $tax_sql['where'];
	}

	return $sql;
}
```

## Recent Posts Query
You can filter the posts used for the recent posts widget with the [widget_posts_args](https://developer.wordpress.org/reference/hooks/widget_posts_args/) filter.

In the next example we exclude posts with a specific category term `noarchive` in the recent posts widget (as in the examples above). Put this in your (child) theme's functions.php file.

```php
add_filter( 'widget_posts_args', 'exclude_recent_posts_category_posts' );

function exclude_recent_posts_category_posts( $args ) {
	// Not a custom post type date archive widget
	if ( ! isset( $args['cptda_recent_posts'] ) ) {
		return $args;
	}

	$tax_query = array(
		array(
			'taxonomy' => 'category',
			'field'    => 'slug',
			'terms'    => 'nocalendar',
			'operator' => 'NOT IN',
		),
	);

	$args['tax_query'] = $tax_query;

	return $args;
}
```