---
layout: default
slug: ultimate-product-catalog
menu: user
title: Walk-Through
---
On a new site, the walk-through helps you publish a catalog page. If you already have products or a page, you can [add a catalog to that page](../catalogs/add-catalog-to-page) instead.

1. **Categories** — Enter a name such as Stoneware and choose **Add Category**. Repeat for each group you need.
2. **Add an Ultimate Product Catalog Page** — Name the catalog and choose **Create Page**. This creates a catalog with the existing categories and publishes a WordPress page containing its shortcode. Check **Pages** before repeating this step.
3. **Set Key Options** — Choose a currency symbol, catalog color and how external product links open. Under **Show UPCP Prices** and **Product Discovery**, choose whether to show prices and include products in ordinary search. Select the fields to search under **Product Search** and choose **Save Options**.
4. **Create a Product** — Enter a name, description and price, choose a category and select **Add Product**. Repeat for other products.

![Category name, description and Add Category control in the setup walk-through](/img/{{ page.slug }}/upcp-walkthrough.png)

Visit the new page while signed out. If a product is missing, confirm it is published and assigned to a category in the catalog. You can change the [showcase settings](../settings/showcase) later.

To reopen the walk-through as an administrator, use `/wp-admin/index.php?page=ewd-upcp-getting-started` under your WordPress installation. For [responsive thumbnail controls](../block-shortcodes/responsive-layout), replace the generated shortcode with the Display Product Catalog block and select the same catalog.
