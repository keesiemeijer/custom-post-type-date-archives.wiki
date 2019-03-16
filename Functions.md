**\*\* This page is no longer maintained \*\*** 

Please use the [plugin code reference](https://keesiemeijer.github.io/custom-post-type-date-archives/functions) for up to date information about plugin functions. 

***


Functions for use in your theme's [template files](https://github.com/keesiemeijer/custom-post-type-date-archives/wiki/Theme-Template-Files)

It's recommended you create a `date-{post-type}.php` or `date-cptda-archive.php` [ theme template file](https://github.com/keesiemeijer/custom-post-type-date-archives/wiki/Theme-Template-Files) to use these functions in, as those templates are only loaded if this plugin is activated.

* [cptda_get_post_types()](#function-cptda_get_post_types)
* [cptda_is_date_post_type()](#function-cptda_is_date_post_type)
* [cptda_is_valid_post_type()](#function-cptda_is_valid_post_type)
* [cptda_is_cpt_date()](#function-cptda_is_cpt_date)
* [cptda_get_queried_date_archive_post_type()](#function-cptda_get_queried_date_archive_post_type)
* [cptda_get_cpt_date_archive_stati()](#function-cptda_get_cpt_date_archive_stati)
* [cptda_get_archives()](#function-cptda_get_archives)
* [cptda_get_calendar()](#function-cptda_get_calendar)
* [cptda_get_year_link()](#function-cptda_get_year_link)
* [cptda_get_month_link()](#function-cptda_get_month_link)
* [cptda_get_day_link()](#function-cptda_get_day_link)

***

### Function cptda_get_post_types()

```php
/**
 * Returns custom post types depending on format and context.
 *
 * Use context 'date_archive' to get custom post types that have date archives support (Default).
 * Use context 'admin' to get custom post types that are registered to appear in the admin menu.
 * Use context 'publish_future' to get custom post types that publish future posts.
 *
 * @since 2.4.1
 * @param string $format  Accepts 'names', 'labels' or 'objects' Default 'names'.
 * @param string $context Accepts 'date_archive', 'admin' and 'publish_future'. Default 'date_archive'.
 *
 * @return array|object Array with post types depending on format and context.
 */

cptda_get_post_types( $format = 'names', $context = 'date_archive' )
```
### Function cptda_is_date_post_type()

```php
/**
 * Checks if a custom post type supports date archives.
 *
 * @param string $post_type Custom post type name.
 * @return bool True when the custom post type supports date archives.
 */

cptda_is_date_post_type( $post_type = '' )
```
### Function cptda_is_valid_post_type()

```php
/**
 * Check if a custom post type can support date archives.
 *
 * Does not check if the post type has support for date archives.
 * Use cptda_is_date_post_type() to check if a post type supports date archives.
 *
 * @since 2.3.0
 * @param string $post_type Post type name.
 * @return boolean True if it's a valid post type.
 */
function cptda_is_valid_post_type( $post_type )
```
### function cptda_is_cpt_date()

```php
/**
 * Is the query for a custom post type date archive?
 *
 * @see WP_Query::is_date()
 * @since 1.0
 * @return bool True on custom post type date archives.
 */

cptda_is_cpt_date()
```
### Function cptda_get_queried_date_archive_post_type()

```php
/**
 * Get the queried date archive custom post type name.
 *
 * @since 2.4.1
 * @return string Post type name if the current query is for a custom post type date archive. Else empty string.
 */

function cptda_get_queried_date_archive_post_type()
```
### Function cptda_get_cpt_date_archive_stati()

```php
/**
 * Get custom post type date archive post stati for a specific post type.
 *
 * Used in the query (and widgets) for a custom post type date archive.
 * The post stati can be filtered with the 'cptda_post_stati' filter.
 *
 * @since 1.1
 * @param string $post_type Post type.
 * @return array Array with post stati for the post type. Default array( 'publish' ).
 */

cptda_get_cpt_date_archive_stati( $post_type = '' )
```
### Function cptda_get_archives()

```php
/**
 * Display archive links based on post type, type and format.
 * 
 * Copied WordPress function wp_get_archives().
 * Use the extra `post_type` parameter in `$args` to display archive links for a custom post type.
 *
 * @since 1.0
 *
 * @see get_archives_link()
 * @return string|null String when retrieving, null when displaying.
 */

cptda_get_archives( $args = '' )
```
### Function cptda_get_calendar()

```php
/**
 * Display a calendar with days that have posts as links.
 *
 * Copied from the WordPress function get_calendar().
 * 
 * Use the extra `post_type` parameter to display a calendar for a custom post type.
 * 
 * The calendar is cached, which will be retrieved, if it exists. If there are
 * no posts for the month, then it will not be displayed.
 *
 * @since 1.0.0
 * @see get_calendar()
 * @return string|void String when retrieving.
 */

cptda_get_calendar( $post_type = '', $initial = true, $echo = true )
```
### Function cptda_get_year_link()

```php
/**
 * Retrieve the permalink for custom post type year archives.
 *
 * @since 1.0
 *
 * @param bool|int $year      False for current year. Integer of year.
 * @param string   $post_type Post type.
 * @return string
 */

cptda_get_year_link( $year, $post_type = '' )
```
### Function cptda_get_month_link()

```php
/**
 * Retrieve the permalink for custom post month archives.
 *
 * @since 1.0
 *
 * @param bool|int $year      False for current year. Integer of year.
 * @param bool|int $month     False for current month. Integer of month.
 * @param string   $post_type Post type.
 * @return string
 */

cptda_get_month_link( $year, $month, $post_type = '' )
```
### Function cptda_get_day_link()
```php
/**
 * Retrieve the permalink for custom post type day archives.
 *
 * @since 1.0
 *
 * @param bool|int $year      False for current year. Integer of year.
 * @param bool|int $month     False for current month. Integer of month.
 * @param bool|int $day       False for current day. Integer of day.
 * @param string   $post_type Post type.
 * @return string
 */

cptda_get_day_link( $year, $month, $day, $post_type = '' )
```

***

For more information about functions see the [code reference](https://keesiemeijer.github.io/custom-post-type-date-archives/functions)