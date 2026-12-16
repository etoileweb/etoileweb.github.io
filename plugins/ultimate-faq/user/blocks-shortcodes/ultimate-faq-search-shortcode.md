---
layout: default
slug: ultimate-faq
menu: user
title: ultimate-faq-search Shortcode
---
Enter `[ultimate-faq-search]` in a Shortcode block to search public FAQs. Free submits a page-load search. Premium adds live search and optional [title suggestions](../search/add-to-page).

## Examples

Show the Delivery FAQs before visitors type and limit searches to that category.

`[ultimate-faq-search include_category="delivery" show_on_load="yes"]`

Start with a search field only and limit the results to five.

`[ultimate-faq-search post_count="5"]`

## Attributes

- `show_on_load` — Use `"yes"` to show FAQs immediately. Omit the attribute to start with the form alone. A value of `"no"` can still display results because the value is non-empty.
- `include_category` and `exclude_category` — Use comma-separated category slugs. For numeric IDs, use `include_category_ids` and `exclude_category_ids`.
- `include_tag` — Restrict the search to tag slugs.
- `post_count` — Limit the total number of matches. Free displays up to 20 per page.
- `search_id` — Give each Free form a distinct name such as `"delivery"` or `"returns"` when placing several on one page.
- `empty_message` — Supply a message when there are no FAQs to show initially.
- `orderby` and `order` — Set a list order, for example `orderby="title" order="ASC"`. A search can use relevance instead of a stored ranking.
- `display_all_answers` and `no_comments` — Use `"yes"` to expand answers or hide comments respectively. Turn off accordion mode if you want multiple answers open.

Replace example slugs with the ones under **FAQs > FAQ Categories**. If a form shows stale results, see [search troubleshooting](../search/faq).
