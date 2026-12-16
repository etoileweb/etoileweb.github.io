---
layout: default
slug: ultimate-faq
menu: user
title: select-faq Shortcode
---
The following shortcode lets you display an individual FAQ:

`[select-faq faq_id="X"]`

Where “X” is the ID of the FAQ post. You can find the ID by going to the **FAQs** page and clicking on an FAQ. The ID will show in your browser's address bar. (It's the same way you would find the ID of a regular post in WordPress.)

![Gif of finding FAQ ID](/img/{{ page.slug }}/ufaq-find-faq-id.gif)

## Attributes

Choose one identifier. For example, `[select-faq faq_id="10"]` displays the FAQ with Post ID 10. Substitute the ID shown in **FAQs > All FAQs**.

`faq_id` Specify the ID of the FAQ you would like to show.

`faq_name` Specify the name of the FAQ you would like to show.

`faq_slug` Specify the slug of the FAQ you would like to show.

`no_comments` Setting this to "yes" will disable comments for the FAQs.