---
layout: default
slug: ultimate-reviews
menu: user
title: ultimate-reviews Shortcode
---
You can add your reviews to a page using the following shortcode:

`[ultimate-reviews]`

To use this shortcode on the page edit screen, just click the + button and add a new shortcode block to the page. Then write or paste in the above shortcode.

![Gif of adding the shortcode](/img/{{ page.slug }}/urp-add-ultimate-reviews-shortcode.gif)

## Link the list to an item

Use the same pair of attributes on the [submission form](submit-review-shortcode). Replace 42 with the published post or page ID. Use `woocommerce_product` and the product ID for a WooCommerce product.

`[ultimate-reviews entity_type="wordpress_post" entity_id="42" reviews_per_page="5"]`

The link follows the item if its title changes. For name-based reviews, use `product_name` instead. To exclude this list from [Premium AI summaries](../review-intelligence/), add `ai_summary="no"`.

## Attributes

Free and Premium support item IDs, categories, individual review IDs and page size. The author and score filters, grouping and custom sort order require Premium.

`post_count` The number of reviews to display. Don't use this attribute if you want to display them all.

`product_name` Specify the name of the product for which you want to show reviews. Omit the name and both item attributes for a list across products.

`review_author` Specify which author's reviews you would like to show.

`reviews_per_page` Set the page size, up to 100. Use `post_count` to cap the total across all pages.

`min_score` Specify the minimum score/rating of review to show.

`max_score` Specify the maximum score/rating of review to show.

`group_by_product` Set to "Yes" if you would like to group the reviews by product.

`include_category` Specify which categories you want to include. It will only display reviews from these categories. Takes a comma-separated list of category slugs. e.g.: *my-first-category,my-second-category*

`exclude_category` Specify which categories you want to exclude. It will display all reviews except those from these categories. Takes a comma-separated list of category slugs. e.g.: *my-first-category,my-second-category*

`include_category_ids` Specify which categories you want to include by ID. It will only display reviews from these categories. Takes a comma-separated list of category IDs.

`exclude_category_ids` Specify which categories you want to exclude by ID. It will display all reviews except those from these categories. Takes a comma-separated list of category IDs.

`include_ids` Choose specific reviews to show. It will only display these reviews. Takes a comma-separated list of review IDs. e.g.: *123,223,323*

`exclude_ids` Choose specific reviews to not show. It will display all reviews except these. Takes a comma-separated list of review ID. e.g.: *123,223,323*

`orderby` With Premium, use `date`, `title` or `rating` to order reviews.

`order` This attribute is used to set whether you want the sort order (for the option chosen using the **orderby** attribute) to be ascending or descending. Accepted values are: *ASC* or *DESC*

With Premium, show up to 20 reviews, five at a time, highest scores first.

`[ultimate-reviews post_count="20" reviews_per_page="5" orderby="rating" order="DESC"]`
