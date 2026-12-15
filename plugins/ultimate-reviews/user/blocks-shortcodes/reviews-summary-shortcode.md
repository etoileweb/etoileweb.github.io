---
layout: default
slug: ultimate-reviews
menu: user
title: reviews-summary Shortcode
---
With Premium, display the average score and rating count for matching reviews. This calculation works without an AI provider. For a written overview, see [visitor summaries](../review-intelligence/).

`[reviews-summary]`

## Show ratings for one item

Use the same item type and ID as your [review list](ultimate-reviews-shortcode). For a class on page 4, use the following shortcode.

`[reviews-summary entity_type="wordpress_post" entity_id="4" summary_type="full"]`

For a WooCommerce product, use `entity_type="woocommerce_product"` with the product ID. For older reviews recorded by name, use `product_name` instead.

## Attributes

This shortcode takes the following attributes:

`product_name` Specify the name of the product for which you want to show the summary

`include_category` Specify which categories you want to include. It will only display reviews from these categories. Takes a comma-separated list of category slugs. e.g.: *my-first-category,my-second-category*

`exclude_category` Specify which categories you want to exclude. It will display all reviews except those from these categories. Takes a comma-separated list of category slugs. e.g.: *my-first-category,my-second-category*

`summary_type` Specify the type of summary you would like to show. The two options are *full* and *limited*.

Example:

`[reviews-summary product_name="Bicycle" summary_type="full"]`

