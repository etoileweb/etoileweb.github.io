---
layout: default
slug: ultimate-faq
menu: user
title: ultimate-faqs Shortcode
---
Add a Shortcode block and enter `[ultimate-faqs]`. Save and view the page. To choose questions visually, use the [Display FAQs block](display-faqs-block).

![Adding the ultimate-faqs shortcode to a Shortcode block](/img/{{ page.slug }}/ufaq-add-ultimate-faqs-shortcode.gif)

## Examples

List questions from the Delivery category alphabetically.

`[ultimate-faqs include_category="delivery" orderby="title" order="ASC"]`

Show three recent FAQs without comments.

`[ultimate-faqs post_count="3" orderby="date" order="DESC" no_comments="yes"]`

## Attributes

`post_count` limits the number of questions. Omit it to leave the list uncapped.

`include_category` and `exclude_category` take comma-separated slugs, for example `"delivery,returns"`. Use `include_category_ids` and `exclude_category_ids` for numeric category IDs such as `"34,68"`.

Set `include_category_children` to `"yes"` to include child categories when grouping a selected category. An FAQ in several groups can appear more than once.

`include_tag` takes comma-separated tag slugs.

`post__in_string` selects specific FAQ post IDs in the order given. For example, `[ultimate-faqs post__in_string="12,10"]` uses those two IDs instead of a category query. Replace them with IDs from **FAQs > All FAQs**.

`orderby` accepts `title`, `date` or `popular`. Use `rating` with Premium ratings. Use `order="ASC"` or `order="DESC"` for the direction.

`group_by_category` controls grouping. Use `"yes"` or `"no"`. Check [Ordering](../faqs/order) for site defaults.

`display_all_answers="yes"` opens answers on load. Turn off FAQ Accordion to keep multiple answers open.

`no_comments="yes"` hides comments on this list.

`empty_message` supplies text when nothing matches.

For a single question, see [select-faq](select-faq-shortcode). For a search form, use [ultimate-faq-search](ultimate-faq-search-shortcode).
