Todo: add documentation

Three WP Rest API endpoints are added by this plugin.

* [Calendar](#calendar)
* [Archives](#archives)
* [Recent Posts](#recent-posts)

## Calendar

This is the endpoint for the calendar

```
/wp-json/custom_post_type_date_archives/v1/<post_type>/calendar
```

To get a calendar for a specific month use the `year` and `month` parameters. Example:

```
/wp-json/custom_post_type_date_archives/v1/<post_type>/calendar?year=2019&month=3
```

**Rest Response**

The WordPress REST API will return a json object with the following properties.

* `post_type` — The post type used
* `year` — The year used
* `month` — The month used
* `date` - Date object
* `rendered` — Calendar HTML

## Archives

This is the endpoint for the archives

```
/wp-json/custom_post_type_date_archives/v1/<post_type>/archives
```

You can use the same parameters as the [wp_get_archives()](https://developer.wordpress.org/reference/functions/wp_get_archives/#parameters) function. The only difference to `wp_get_archives()` function is that the results are paged. The `page` parameter is available to get the results for the next pages. The maximum results you can get (with the `limit` parameter) is 100.

```
/wp-json/custom_post_type_date_archives/v1/<post_type>/archives?type=daily&page=2
```

**Rest Response**

The WordPress REST API will return a json object with the following properties.

* `archives` — Date archive objects
* `rendered` — The rendered archives HTML

## Recent Posts

This is the endpoint for the recent posts.

```
/wp-json/custom_post_type_date_archives/v1/<post_type>/recent-posts
```
The parameters you can use are

* `number` — Number of posts to return (default 5)(maximum 100)
* `show_date` — Show a date after the post title
* `include` — What posts to include. Accepts these values
    * `all` — All published posts (default)
    * `future` — Posts with future dates  
    * `year` — Posts from the current year
    * `month` — Posts from the current month
    * `day` — Posts from today

The `page` parameter is available to get the results for the next pages. Exampe:

```
/wp-json/custom_post_type_date_archives/v1/<post_type>/recent-posts?include=year&page=2
```

**Rest Response**

The WordPress REST API will return a json object with the following properties.

* `posts` — Array with posts IDs
* `rendered` — The rendered recent posts HTML
