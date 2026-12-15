---
layout: default
slug: ultimate-reviews
menu: user
title: Merchant Insights and Period Comparisons
---
Use **Reviews > Insights** as an administrator to explore recurring feedback. Insights are for your team. Customers won't receive a message or see this report on the review page.

## Request insights

1. [Set up Review Intelligence](./) and check **Availability**. In the example below the last check fails. Configure a text provider in **Settings > Connectors** and reload the page.
2. Under **Insight scope**, choose all published reviews, one review category or **One reviewed entity**. For a category, enter its numeric ID. For an item, choose the type and enter its ID. Check the name that appears below the fields.
3. Select **Generate insights**. Check the underlying reviews before acting on a theme or suggestion. Return to the same selection to read the saved result. Use **Refresh insights** to request a new analysis.

![Merchant Insights for the pottery class at ID 4. The missing text provider disables generation. Compare periods appears below.](/img/{{ page.slug }}/urp-insights.png)

For the class above, enter the ID of the class page, not the ID of an individual review. If the expected reviews are missing, [check their links to the item](../reviews/create). A matching product name alone does not establish a link.

## Compare two periods for one item

Use this option to check, for example, whether comments about class size have changed. The comparison uses the last two complete 30-day periods in your site's time zone. Today is excluded. Each period needs at least three usable text reviews for the same item.

1. Set **One reviewed entity**, its type and ID in the form above **Compare periods**.
2. Read the separate disclosure under **Compare periods**. Select **Enable this AI feature** if you want to allow comparisons.
3. Choose **Check saved comparison** to look for an existing result. Choose **Compare periods** to request a comparison. Check the dates and sample sizes alongside the result.

For each period the provider can receive up to eight review IDs with excerpts of up to 500 characters each, plus the response language. A comparison can miss feedback outside the sample. Saved comparisons last up to seven days. The site allows three attempts per UTC day.

Choose **Disable this AI feature** in the same panel to turn off comparisons.
