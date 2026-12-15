---
layout: default
slug: ultimate-reviews
menu: user
title: Update Ultimate Reviews
---
If you use Premium, **update EWD Premium Helper to 0.3.3 before updating Ultimate Reviews to 3.5.0**. Free users only need Ultimate Reviews. The update keeps your reviews and settings.

1. Back up your site and test on a staging copy first. Note which forms, review lists and WooCommerce pages you use.
2. In **Plugins > Installed Plugins**, update the Helper first if you use Premium. Then update Ultimate Reviews. Keep both plugins active for Premium.
3. Check [Premium license status](activate) in **Reviews > Dashboard**. Confirm that the plugins are compatible. If a feature is unavailable, check both versions before changing settings or entering another key.
4. Open a review page as a visitor. Check an existing review, submit a test review on staging and check approval, email confirmation and display. If you use WooCommerce, check a product page and the destination of your reminder links.

## What changed since August?

### 3.3.0 — Keep reviews linked to the right item

The [Submit Review](../blocks-shortcodes/submit-review-block) and [Display Reviews](../blocks-shortcodes/display-reviews-block) blocks can use a post or product ID. Two items with the same name can have different reviews. Older shortcodes and name-based reviews still work. Before switching a list to an ID, [check older reviews](../reviews/) and link only the ones you have verified.

Premium sites can also [set up visitor summaries and Merchant Insights](../review-intelligence/). Check your provider and privacy settings before opting in.

### 3.3.1 — Check reminders, imports and confirmation

New [WooCommerce reminder links](../woocommerce/reminders) expire. Check guest purchases with the billing email used for the order. Review uncertain matches when reimporting WooCommerce reviews and replies. Previously unconfirmed reviews stay hidden if email confirmation becomes unavailable. New submissions made while confirmation is unavailable do not acquire that requirement later.

### 3.4.0 — Keep the Helper active

Premium features now run through EWD Premium Helper. Version 3.4.1 included a further Helper compatibility update. If you import from WooCommerce, you can opt in to [AI-generated titles](../review-intelligence/import-titles) before starting an import.

### 3.5.0 — Find and manage reviews

Use [item, rating and status filters](../reviews/) in Free or Premium. Premium adds [spreadsheet and WooCommerce previews](../reviews/import), spreadsheet recovery, a [product editor shortcut](../woocommerce/enable) and a [photo filter](../reviews/photos). [Reply drafts](../review-intelligence/replies) and [period comparisons](../review-intelligence/insights) each require separate consent.
