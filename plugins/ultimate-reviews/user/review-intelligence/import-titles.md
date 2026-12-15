---
layout: default
slug: ultimate-reviews
menu: user
title: Generate Titles for WooCommerce Imports
---
WooCommerce reviews can arrive without a title. With Premium, you can ask your WordPress AI provider to suggest a title during an import. This setting starts off and works independently of visitor summaries.

1. Check that WooCommerce is active, its Action Scheduler is running and a [supported text provider](./) is configured in WordPress.
2. Go to **Reviews > Import**. Under **Optional AI import titles**, read the disclosure, select **Generate titles with AI for newly imported WooCommerce reviews** and choose **Save AI title preference**.
3. [Preview and confirm the WooCommerce import](../reviews/import). Previewing alone does not request titles.
4. Allow time for background processing. Check the generated titles in **Reviews > All Reviews** and [edit](../reviews/create) any that misrepresent the review.

![Optional AI import titles turned off with a notice that the site lacks an available AI provider](/img/{{ page.slug }}/urp-import-titles.png)

The notice above appears when a requirement is missing. You can still import normally. Check **Recent import-title runs** for progress if you enabled titles.

Only newly imported, approved public reviews qualify. Replies, drafts, previously imported reviews and spreadsheet rows are excluded. If generation is unavailable or fails, the review keeps a standard title such as *Review of Studio gift card*.

The provider receives the individual review text, up to 2,000 characters. Longer reviews are skipped for title generation. The text itself may contain personal information. Requests run one at a time, up to 100 per import and 250 per site per UTC day.

To stop generation, clear the checkbox and save the preference. Pending work is cancelled. Completed AI titles keep their labels.
