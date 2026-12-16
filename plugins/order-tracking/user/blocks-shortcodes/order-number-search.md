---
layout: default
slug: order-tracking
menu: user
title: Order Number Search
---
**Free.** Put a compact search box on your home page and display results on a separate page.

1. [Publish a page containing Tracking Form](../orders/add-tracking-form-to-page). Copy its URL.
2. Insert **Order Number Search** on the home page. Paste that address into **Tracking Page URL**, or use the following shortcode. Replace `/repairs/` with your own tracking page address.
3. Publish, enter a known number and submit. The destination page handles the lookup. If the page shows another search box without a result, check that the destination has the full tracking form.

`[order-number-search tracking_page_url="/repairs/" search_label="Repair number"]`

Use `search_placeholder` for a hint and `submit_label` for the button. This search sends only a number. The destination still applies [access rules](../settings/access). If visitors must supply an email, give them a direct link to the full form too.
