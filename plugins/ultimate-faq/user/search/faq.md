---
layout: default
slug: ultimate-faq
menu: user
title: Frequently Asked Questions for the FAQ Search Feature
---
## Can visitors browse before searching?

Yes. Set **Show all FAQs on Page Load?** to **Yes** or use `[ultimate-faq-search show_on_load="yes"]`. Category filters and result limits still apply. Remove any duplicate Display FAQs block.

## Why does search reload the page?

This is the normal Free search. For live results check [Premium access](../premium/activate), then reload the page. Check that your theme loads the plugin scripts. If only suggestions are missing, enable **FAQ Auto Complete Titles** and type at least three characters.

## Why do I see a request to reload?

Premium search uses page information valid for one hour. Reload the page. If the message persists, purge the page cache and check that it serves a fresh version in the correct language. Exclude the search page from long-lived caching if necessary.

## Why are answers missing?

Check the FAQ is published and publicly readable without a password. Try the plain `[ultimate-faq-search]` shortcode on a separate page. If it works, check category restrictions, result limits and [language settings](multilingual). A search form searches FAQs, not the rest of the site.
