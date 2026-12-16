---
layout: default
slug: ultimate-product-catalog
menu: user
title: Add Catalog to a Page
---
Choose one method per placement. If the walk-through already published a page, edit it under **Pages** to avoid adding a second copy.

## Use a block

Insert **Display Product Catalog**, choose your catalog under **Which Catalog?** and set the sidebar and starting layout. The [block guide](../block-shortcodes/display-catalog-block) also explains how to [adjust thumbnail spacing by screen size](../block-shortcodes/responsive-layout).

## Use a shortcode

Open **Product Catalog > Catalogs** and copy the entry in the **Shortcode** column. The Studio Collection example has catalog ID 11.

![Studio Collection with Catalog ID 11 and the corresponding product-catalogue shortcode](/img/{{ page.slug }}/upcp-catalogs-tab.png)

Add a **Shortcode** block to a page and paste the code. Both `[product-catalogue id="11"]` and `[product-catalog id="11"]` work. Replace 11 with your own catalog ID.

Save the page. Open it while signed out, select a category and follow a product link. Use this page’s public URL for [Insert Products](../block-shortcodes/insert-products-shortcode) and [Product Search](../block-shortcodes/upcp-search-shortcode).
