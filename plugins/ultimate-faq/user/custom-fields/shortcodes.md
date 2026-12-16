---
layout: default
slug: ultimate-faq
menu: user
title: Show an FAQ with Its Custom Fields
---
Custom fields belong to a specific FAQ. The plugin does not register the field name or slug as a standalone shortcode.

1. [Create a field](create) with Premium and [assign its value](faqs) to the FAQ.
2. Find the FAQ's **Post ID** under **FAQs > All FAQs**.
3. Use `[select-faq faq_id="10"]` to show the FAQ with its visible fields. Replace `10` with the actual ID.

For a list of questions use [ultimate-faqs](../blocks-shortcodes/ultimate-faqs-shortcode). If values disappear after an update, check [Premium status](../premium/activate) before recreating fields.
