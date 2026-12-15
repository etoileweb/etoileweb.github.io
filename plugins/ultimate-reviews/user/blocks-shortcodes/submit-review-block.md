---
layout: default
slug: ultimate-reviews
menu: user
title: Submit Review Block
---
Use this block to collect reviews for a particular item or let visitors choose what they reviewed.

1. Add **Submit Review** in the WordPress editor. Select the block and open **Block** settings.
2. Under **Submission target**, choose the same **Review target** as your [Display Reviews block](display-reviews-block). The item stays linked by ID when its title changes.
3. If the item is missing, select **Stable target type** and enter **Stable target ID**. For a published page or post choose **WordPress post**. For a WooCommerce product use its product ID.
4. Optionally set **Redirect page** to a thank-you page on your site. Save the page.

![Submit Review sidebar with the selected class, stable target ID and redirect field](/img/{{ page.slug }}/urp-submit-review.png)

For a name-based form, choose the manual option and enter **Legacy product name**. Leave it blank to let visitors enter or select a name, subject to your product restrictions.

The editor preview cannot accept submissions. Open the published page, submit a test review and check [Reviews](../reviews/) for the expected item. If approval is enabled, [publish the draft](../reviews/approve) before checking the public list.
