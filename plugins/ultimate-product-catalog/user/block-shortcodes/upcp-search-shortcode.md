---
layout: default
slug: ultimate-product-catalog
menu: user
title: upcp-search Shortcode
---
Place the search form on a page that links to your catalog. Replace the URL with the public page containing the Display Product Catalog block or catalog shortcode.

`[upcp-search catalogue_url="https://example.com/studio/" search_label="Find a product" search_placeholder="Try Mug" submit_label="Find"]`

- `catalogue_url` sets the destination.
- `search_label` is the text above the field.
- `search_placeholder` is the hint inside the empty field.
- `submit_label` sets the button text.

Test with a word that matches only one product. Starting with 5.7.0, the form can open the catalog without applying the term, even when name search is enabled. If all products appear, enable **Product Search > Name** in **Product Catalog > Settings > Basic** and use the [catalog sidebar search](../catalogs/filtering). For a fixed link to a selection, try `/studio/?prod_name=Mug` with your own page path and term.
