![scheduled post](https://raw.githubusercontent.com/keesiemeijer/custom-post-type-date-archives/screenshots/scheduled-post.png)

Scheduled posts normally don't show up in the front of your site. If you've checked "Publish posts with future dates" in the [Date Archives menu](https://raw.githubusercontent.com/keesiemeijer/custom-post-type-date-archives/screenshots/screenshot-1.png) scheduled posts will be displayed in the date archives for that post type. If you publish a **new** post with a future date the post will be set to published automatically. 

**Notice** Old scheduled posts will still be going to a 404 page for the single post page itself. Make sure you don't link to them in your theme's [date archive templates](https://developer.wordpress.org/themes/basics/template-hierarchy/#date). Or use the method below to publish them also.

### Update Scheduled Posts with Post Status Published.
To update old scheduled posts with the status `published` edit the scheduled posts with the `bulk edit` feature.

1 — Select the scheduled posts

![Selected scheduled posts](https://raw.githubusercontent.com/keesiemeijer/custom-post-type-date-archives/screenshots/scheduled-selected.png) 

2 — Click `Bulk Actions`, select `Edit` and click `Apply`

![Bulk actions with Edit selected](https://raw.githubusercontent.com/keesiemeijer/custom-post-type-date-archives/screenshots/bulk-actions.png)

3 — Set the status to published and click `Update`

![Status with published selected](https://raw.githubusercontent.com/keesiemeijer/custom-post-type-date-archives/screenshots/status-published.png)

4 — The scheduled posts should now be published.

![Published posts with future dates](https://raw.githubusercontent.com/keesiemeijer/custom-post-type-date-archives/screenshots/posts-published.png)

### Reschedule Published Posts with a Future Date.
Let's say you've checked the "Publish posts with future dates" in the [Date Archives menu](https://raw.githubusercontent.com/keesiemeijer/custom-post-type-date-archives/screenshots/screenshot-1.png). By doing this posts with future dates will be set to `publish`. To reschedule these posts uncheck the "Publish posts with future dates" option or deactivate this plugin. Now follow these steps.

1 — Select the published posts with future dates

![Published posts with future dates selected](https://raw.githubusercontent.com/keesiemeijer/custom-post-type-date-archives/screenshots/posts-published-selected.png)

2 — Click `Bulk Actions`, select `Edit` and click `Apply`

![Bulk actions with Edit selected](https://raw.githubusercontent.com/keesiemeijer/custom-post-type-date-archives/screenshots/bulk-actions.png)

3 — Set the status to `published` and click `Update`. (Yes, you read that right, set it to `published`)

![Status with published selected](https://raw.githubusercontent.com/keesiemeijer/custom-post-type-date-archives/screenshots/status-published.png)

4 — The published posts should now be rescheduled.

![Selected scheduled posts](https://raw.githubusercontent.com/keesiemeijer/custom-post-type-date-archives/screenshots/scheduled-selected.png)

### Only Display Scheduled Posts in the Date Archives
If you want to display scheduled posts in the date archives only use one of these filters

* [`cptda_publish_future_posts`](https://github.com/keesiemeijer/custom-post-type-date-archives/wiki/Filters#cptda_publish_future_posts)
* [`cptda_publish_future_{$post_type}`](https://github.com/keesiemeijer/custom-post-type-date-archives/wiki/Filters#cptda_publish_future_post_type) filter. 



 



