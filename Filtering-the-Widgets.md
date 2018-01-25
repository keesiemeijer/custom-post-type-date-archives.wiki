## Calendar Widget

The calendar widget can be filtered with two filters

* [cptda_get_calendar_calendar_days](#filter-cptda_get_calendar_calendar_days)
* [cptda_get_calendar_calendar_nav](#filter-cptda_get_calendar_calendar_nav)

### Filter: cptda_get_calendar_calendar_days

This filter lets you add custom dates in the calendar.

```php
apply_filters( 'cptda_get_calendar_calendar_days', null, $calendar_data );
```

### Example
Let's say you wanted to exclude posts in the calendar with a specific category term `nocalendar`.
Put this in your (child) theme's functions.php file.

```php
add_filter( 'cptda_get_calendar_calendar_days', 'exclude_calendar_category_posts', 10, 2 );

function exclude_calendar_category_posts( $days, $data ) {

	/*
	 * The parameter $days is null by default.
	 * Return an array of numerical archive days for use in the calendar.
	 * Or return an empty array to not use any archive days.
	 *
	 * The parameter $data holds data for the current calendar.
	 */

	$args = array(
		'posts_per_page' => -1,

		// Get posts from post type and status.
		'post_type'      => $data['post_type'],
		'post_status'    => $data['post_status'],

		// Get posts from current calendar month.
		'year'           => (int) $data['year'],
		'month'          => (int) $data['month'],

		// Exclude posts with `nocalendar` category term from results.
		'tax_query' => array(
			array(
				'taxonomy' => 'category',
				'field'    => 'slug',
				'terms'    => 'nocalendar',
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
This filter lets you add custom previous and next month links in the calendar

```php
apply_filters( 'cptda_get_calendar_calendar_nav', $navigation, $calendar_data );
```