---
layout: default
slug: ultimate-reviews
menu: user
title: Display Reviews Block
---
Use **Display Reviews** to show all public reviews or just those for one item. You can put the list on the same page as the [submission form](submit-review-block) or on a separate page.

## Choose the reviews

1. In the WordPress editor, add **Display Reviews**. Select the block and open its **Block** settings.
2. Under **Review source**, choose the **Review target**. For example, choose the page for your weekend class to keep its reviews together if you rename the class.
3. If the item is missing from the list, choose **Stable target type** and enter its **Stable target ID**. Use **WordPress post** for a published post or page, or **WooCommerce product** for a product. Use the item's ID, not the ID of an individual review.

![Display Reviews settings showing the review target, its type and ID, and pagination controls](/img/{{ page.slug }}/urp-display-reviews.png)

For a site-wide list, leave the target on the manual option and the legacy name blank. To show reviews collected under an older name, enter it in **Legacy product name**. Linking a new display does not convert old reviews. Check the results if multiple items share a name.

## Set the list size and order

- **Reviews per page** controls the size of each page, up to 100. **Maximum reviews (legacy)** caps the entire list. A maximum of 20 and a page size of 5 give you up to four pages.
- With Premium, use **Order by** and **Direction** to sort by date, title or score. Choose **Group by product** to group reviews and **Filtering controls** to show or hide visitor filters.
- Under **Advanced filters**, include or exclude categories by slug or individual reviews by review ID. Separate multiple values with commas.
- If [Review Intelligence](../review-intelligence/) is available, turn off **AI visitor summary** to exclude this display.

Save the page and check it as a visitor. Try changing pages and clearing filters. See [reviews with photos](../reviews/photos) for the Premium photo filter.
