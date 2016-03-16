Functions for use in your theme's [template files](https://github.com/keesiemeijer/custom-post-type-date-archives/wiki/Theme-Template-Files)

It's recommended you create a `date-{post-type}.php` or `date-cptda-archive.php` [ theme template file](https://github.com/keesiemeijer/custom-post-type-date-archives/wiki/Theme-Template-Files) to use these functions in, as those templates are only loaded if this plugin is activated. 

```php
// Is the current page a custom post type date archive?
// Returns boolean. True if called on a on a custom post type date archive.

cptda_is_cpt_date()
```

```php
// Get the posts type for the current custom date archive.
// Returns string. A post type name or empty string if called outside a custom post type date archive

cptda_get_date_archive_cpt()
```

```php
// Checks if a specific post type supports date archives.
// Returns boolean. True when the post type supports date archives, false if not.

cptda_is_date_post_type( $post_type = '' )
```

```php
// Get the post stati for a post type thas support date archives.
// Used in the query (and calendar and archive widgets) for a custom post type date archive
// Returns array. Array with post stati. Default array( 'publish' ).
// The post stati can be filtered with the 'cptda_post_stati' filter.

cptda_get_cpt_date_archive_stati( $post_type = '' )
```

```php
// Display archive links based on post type, type and format.
// Similar to the WordPress function wp_get_archives(). Use 'post_type' in the $args parameter to set the post type.
// Returns string|void String when retrieving, void when displaying. See wp_get_archives()

cptda_get_archives( $args = '' )
```

```php
// Display a calendar for a custom post type with days that have posts as links.
// Similar to the WordPress function get_calendar(). Altered to include a custom post type parameter.
// Returns string|void String when retrieving, void when displaying. See get_calendar()

cptda_get_calendar( $post_type = '', $initial = true, $echo = true )
```

```php
// Retrieve the permalink for custom post type year archives.
// Returns string. Url of year archive.

cptda_get_year_link( $year, $post_type = '' )
```

```php
// Retrieve the permalink for custom post type month archives with year.
// Returns string. Url of month archive.

cptda_get_month_link( $year, $month, $post_type = '' )
```

```php
// Retrieve the permalink for custom post type day archives with year and month.
// Returns string. Url of day archive.

cptda_get_day_link( $year, $month, $day, $post_type = '' )
```