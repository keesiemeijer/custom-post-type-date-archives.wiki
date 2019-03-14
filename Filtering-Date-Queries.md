If you want to change the query for custom post type date archives you'll have to change the query for the widgets as well. To change the query for archives you can use the [pre_get_posts](https://developer.wordpress.org/reference/hooks/pre_get_posts/) action.

### Filters and actions
* [Archive Query](https://github.com/keesiemeijer/custom-post-type-date-archives/wiki/Filtering-the-Widgets#archive-query)
* [Calendar Widget](https://github.com/keesiemeijer/custom-post-type-date-archives/wiki/Filtering-the-Widgets#calendar-widget)
* [Archive Widget](https://github.com/keesiemeijer/custom-post-type-date-archives/wiki/Filtering-the-Widgets#archive-widget)
* [Recent Posts widget](https://github.com/keesiemeijer/custom-post-type-date-archives/wiki/Filtering-the-Widgets#recent-posts-widget)

## Archive Query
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

## Calendar Widget

The calendar widget can be filtered with two filters

* [cptda_get_calendar_calendar_days](#filter-cptda_get_calendar_calendar_days)
* [cptda_get_calendar_calendar_nav](#filter-cptda_get_calendar_calendar_nav)

### Filter: cptda_get_calendar_calendar_days

This filter lets you add custom dates in the calendar. It's run just before the calendar queries the current month post days from the database. 

```php
apply_filters( 'cptda_get_calendar_calendar_days', null, $calendar_data );
```

#### Example
In the next example we exclude posts (days) in the calendar with a specific category term `noarchive`. Put this in your (child) theme's functions.php

```php
add_filter( 'cptda_get_calendar_calendar_days', 'exclude_calendar_category_posts', 10, 2 );

function exclude_calendar_category_posts( $days, $data ) {

	/*
	 * The parameter $days is null by default.
	 * Return an array of numerical month archive days for use in the calendar.
	 * Return an empty array to not display any (posts) days in the calendar.
	 * Return null to let the calendar query for the current month archive days
	 * 
	 * The parameter $data holds data for the current calendar.
	 */
	
	// Query arguments to get posts (dates) for the current month
	$args = array(
		// Get all the posts for the current month
		'posts_per_page' => -1,

		// Get posts from post type and status.
		'post_type'      => $data['post_type'],
		'post_status'    => $data['post_status'],

		// Get posts from current calendar month.
		'year'           => (int) $data['year'],
		'month'          => (int) $data['month'],

		// Exclude posts with `noarchive` category term from results.
		'tax_query' => array(
			array(
				'taxonomy' => 'category',
				'field'    => 'slug',
				'terms'    => 'noarchive',
				'operator' => 'NOT IN',
			),
		),
	);


	// Get the posts for the current calendar.
	$calendar_posts = get_posts( $args );

	if ( ! $calendar_posts ) {
		// Return empty array if no posts were found for your query.
		return array();
	}

	// Get the dates from the posts.
	$dates = wp_list_pluck( $calendar_posts, 'post_date' );

	$days  = array();
	foreach ( $dates as $day ) {
		// Get the day number from the post date.
		$days[] = (int) date( 'j', strtotime( $day ) );
	}

	return $days;
}
```

### Filter: cptda_get_calendar_calendar_nav
This filter lets you add custom previous and next month navigation links in the calendar. It's run just before the calendar queries for the previous and next date from the database.

```php
apply_filters( 'cptda_get_calendar_calendar_nav', $navigation, $calendar_data );
```

#### Example
Let's say you have excluded posts in the calendar with a specific category term `noarchive` (as in the example above). You'll have to update the previous and next month navigation links as well. Do this by querying the first posts before and after the current calendar month that doesn't have the `noarchive` term.

Put this in your (child) theme's functions.php file.

```php
add_filter( 'cptda_get_calendar_calendar_nav', 'exclude_calendar_nav_category_posts', 10, 2 );

function exclude_calendar_nav_category_posts( $nav, $data ) {

	/*
	 * The $nav parameter holds an array with next and previous month data.
	 *
	 *     $nav = array(
	 *         'previous' => array( 'year' => '', 'month' => '' ),
	 *         'next'     => array( 'year' => '', 'month' => '' ),
	 *     );
	 * 
	 *     By default the year and month numbers are not set.
	 *     If not set the calendar retrieves the next and previous dates from the calendar.
	 *     Set the value for the 'next' or 'previous' key to false to not display the navigation link. 
	 *
	 * The parameter $data holds data for the current calendar navigation.
	 */

	// Current calendar date.
	$calendar_date = array(
		'year'  => $data['year'],
		'month' => $data['month'],
	);
	
	// Query arguments for next post after current month
	$args = array(
		// Get only one post to get the date from.
		'posts_per_page' => 1,

		// Get posts from post type and status.
		'post_type'      => $data['post_type'],
		'post_status'    => $data['post_status'],

		// Get posts after current month
		'date_query'     => array(
			'after' => $calendar_date
		),

		// Exclude posts with `noarchive` category term from results.
		'tax_query' => array(
			array(
				'taxonomy' => 'category',
				'field'    => 'slug',
				'terms'    => 'noarchive',
				'operator' => 'NOT IN',
			),
		),
	);

	// Get post after current calendar date.
	$post_after = get_posts( $args );

	// Set next calendar month if found.
	if ( ! isset( $post_after[0]->post_date ) ) {
		// Next month post date is not found.
		$nav['next'] = false;
	} else {
		$nav['next'] = array(
			'year'  => (int) date( 'Y', strtotime( $post_after[0]->post_date ) ),
			'month' => (int) date( 'n', strtotime( $post_after[0]->post_date ) ),
		);
	}

	// Update the query arguments to get the first post before the current calendar month
	unset( $args['date_query']['after'] );
	$args['date_query']['before'] = $calendar_date;

	// Get post before current calendar date.
	$post_before = get_posts( $args );

	// Set previous calendar month if found.
	if ( ! isset( $post_before[0]->post_date ) ) {
		// Previous month post date is not found.
		$nav['previous'] = false;
	} else {
		$nav['previous'] = array(
			'year'  => (int) date( 'Y', strtotime( $post_before[0]->post_date ) ),
			'month' => (int) date( 'n', strtotime( $post_before[0]->post_date ) ),
		);
	}

	return $nav;
}
```

## Archive Widget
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

## Recent Posts Widget
You can filter the posts used in the recent posts widget with the [widget_posts_args](https://developer.wordpress.org/reference/hooks/widget_posts_args/) filter.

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