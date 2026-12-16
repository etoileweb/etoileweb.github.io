---
layout: default
slug: ultimate-faq
menu: user
title: Add FAQs to a Page
---
Choose one method for each page to avoid duplicate lists.

- To display all FAQs on an existing page automatically, select it under **FAQs > Settings > Basic > FAQs Page** and save.
- To control placement, filter by topic or create questions while editing the page, insert the [Display FAQs block](../blocks-shortcodes/display-faqs-block).
- To build a help centre with headings and search or categories, insert a [page pattern](../blocks-shortcodes/patterns).
- In a Shortcode block or a page builder that processes WordPress shortcodes, enter `[ultimate-faqs]`.

To show only Delivery, use `[ultimate-faqs include_category="delivery"]`. Replace `delivery` with your [category slug](categories).

Save and visit the page while signed out. If the list is empty, check that the FAQs are published and match any filters. See [shortcode attributes](../blocks-shortcodes/ultimate-faqs-shortcode) for more examples.
