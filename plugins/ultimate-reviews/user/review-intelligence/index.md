---
layout: default
slug: ultimate-reviews
menu: user
title: Review Intelligence
---
Review Intelligence is an optional Premium feature. It can show visitors a summary of published reviews and let administrators request [Merchant Insights](insights). The setting starts off. Turning it on can display summaries publicly, so check your review pages before enabling it.

## Before you enable AI

Use WordPress 7.0 or later, [activate Premium](../premium/activate) and configure a provider that supports text generation under **Settings > Connectors** in WordPress. Review your provider's charges and data handling. Check the suggested privacy text under **Settings > Privacy** and adapt it for your site.

For summaries and insights, WordPress can send the provider published review titles and text, scores, dates, review IDs, information about the item and verified purchase status. The plugin excludes separate reviewer email addresses, IP addresses, user IDs and internal notes. Customers may still have included personal details in their review text. AI can miss details or make mistakes.

## Show a visitor summary

1. Go to **Reviews > Settings > Premium > Review Intelligence** and turn on **Enable Review Intelligence**.
2. Choose **Visitor Summary Cache Expiration** and save your settings. The example below uses one hour. A longer interval means the plugin checks for changes less often.
3. Open a page with a [Display Reviews block](../blocks-shortcodes/display-reviews-block) or `[ultimate-reviews]` and published reviews. Eligible lists show summaries by default, including the replacement WooCommerce reviews tab. Generation runs in the background, so the reviews may appear first.

![Review Intelligence enabled with the visitor summary check set to one hour](/img/{{ page.slug }}/urp-intelligence-settings.png)

To exclude one list, select its block and turn off **AI visitor summary** under **Review Intelligence**, or use `[ultimate-reviews ai_summary="no"]`. This leaves other displays unchanged.

## Why is the summary missing or unchanged?

Clear visitor filters first. The summary describes the matching collection across pages and disappears while visitors narrow the list. Check **Reviews > Insights > Availability** for any missing requirements.

The plugin saves summaries locally. After the selected interval, an eligible unfiltered view checks the source again. If the reviews used for the summary haven't changed, the plugin reuses it without a new provider request. A summary can draw on up to 200 reviews and 120,000 characters, so it may cover only part of a large collection.

## Other AI tools

- [Request insights or compare two periods](insights) to investigate feedback on a specific item.
- [Draft a reply](replies) to edit in WordPress Comments.
- [Generate titles for WooCommerce imports](import-titles) before importing new reviews.

Period comparisons, reply drafts and import titles each have their own opt-in. Enabling visitor summaries leaves those three choices unchanged.
