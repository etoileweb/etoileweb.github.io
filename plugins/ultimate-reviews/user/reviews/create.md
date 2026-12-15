---
layout: default
slug: ultimate-reviews
menu: user
title: Create or Edit a Review
---
Open **Reviews > Add New** to write a review, or [find an existing review](./) and click its title. Enter the title and review text. In the block editor, expand **Meta Boxes** at the bottom to find **Review Details**.

![Review Details for a five-star review linked to the Weekend pottery class page with ID 4](/img/{{ page.slug }}/urp-review-details.png)

## Choose what the review is about

1. Enter the display name in **Product Name**.
2. In **Reviewed Entity**, choose **WordPress post** for a post or page, or **WooCommerce product** for a store product.
3. Enter the **Reviewed Entity ID**. Open the item in WordPress and look for the number after `post=` in its edit address. In the example above, the class page has ID `4`. Use that same ID in the [Display Reviews block](../blocks-shortcodes/display-reviews-block).

Keep **Legacy name only** if the review should stay associated by name. **Manual / unresolved** leaves the item without a confirmed link. Older reviews are never linked automatically by matching titles. Check the original item before assigning an ID, especially when two products share a name. Linking a review to a product does not verify a purchase.

## Complete the review

Enter **Post Author** and **Overall Score**, or fill in the individual ratings and [custom fields](../custom-fields/) if you use in-depth reviews. You can also choose review categories, a featured image and the review's URL slug in the editor sidebar.

Choose **Publish** for a new public review or **Save** to update an existing one. Check the [review display](display-reviews) for the chosen item.
