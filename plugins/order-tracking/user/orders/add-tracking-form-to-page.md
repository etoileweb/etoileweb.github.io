---
layout: default
slug: order-tracking
menu: user
title: Add a Tracking Form to a Page
---
1. In **Pages**, create or edit a page. Insert the [Tracking Form block](../blocks-shortcodes/tracking-form-block), or use a **Shortcode** block containing `[tracking-form]`. One method is enough.
2. Publish or update the page. Copy its public address into **Tracking → Settings → Basic → Status Tracking URL** and save.
3. Open the page in a signed-out window. Enter a [sample order number](create) and choose **Track**. Supply the order email or sign in if [access settings](../settings/access) require it.

[![Public tracking form with the Order Number field and Track button](/img/{{ page.slug }}/otp-tracking-form.png)](/img/{{ page.slug }}/otp-tracking-form.png)

Want a search box elsewhere on your site? Point [Order Number Search](../blocks-shortcodes/order-number-search) at this page. If the form is missing, confirm you used the published page URL and clear cached copies.
