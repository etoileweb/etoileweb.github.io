---
layout: default
slug: ultimate-faq
menu: user
title: Order of FAQs
---
Go to **FAQs > Settings > Ordering**. Free and Premium let you choose **Created Date**, **Title** or **Modified Date** under **FAQ Ordering**. Set the direction under **Sort FAQs Ordering**.

Turn on **Group FAQs by Category** to use **Sort Categories**. Choose **Name**, **FAQ Count** or **Slug** and set the direction. Save your changes.

## Set a manual order with Premium

1. Choose **Selected Order (Premium option)** for **FAQ Ordering**, **Sort Categories**, or both. Save the settings.
2. Open **FAQs > Ordering Table**. The plugin's top navigation calls this **FAQ Order**.
3. Set **Records** to **FAQs** or **Categories**. Filter by title or category name. For questions you can also filter by FAQ category ID. Select **Apply filters**.
4. Enter an **Order value** and select **Save** on that row. For example, use 10, 20 and 30 in ascending order. To put another entry between the first two, give it 15.
5. Check a page that follows the site order. An explicit list in a block or an `orderby` shortcode attribute can change what appears there.

![FAQ Ordering Table with filters, editable order values and a Save button on each row](/img/{{ page.slug }}/ufaq-order-table.png)

## Drag a row or edit its value?

Editing a number changes just that record. Smaller values come first in ascending order. Descending order reverses the direction. Ties use the record ID to decide the sequence.

Dragging a row saves automatically. Dropping between consecutive numbers shifts occupied values up to the next gap, even outside the current filter or page. To move across pages or between tied values, enter a number instead. If another editor has changed the list, choose **Reload current values** before trying again.
