---
layout: default
slug: ultimate-product-catalog
menu: user
title: Showcase and Catalog-Only Visibility
---
Use these two **Free** settings independently. A studio can show its work without prices, while a wholesale catalog can keep prices visible and limit search discovery. Neither requires WooCommerce.

1. Open **Product Catalog > Settings > Basic** and find **Standalone / Showcase**.
2. Choose the switches below and select **Save Changes**.
3. Open the catalog, a product link and an ordinary WordPress search in a signed-out window.

![Standalone / Showcase settings for hiding prices and limiting product discovery](/img/{{ page.slug }}/upcp-showcase.png)

## Hide Prices Across UPCP

Turn this on to hide prices throughout the plugin’s displays, along with price filtering, price sorting and purchase offer data. Stored prices and linked WooCommerce storefront prices stay unchanged. Turn it off to use your normal price settings again.

To hide only the price filter, use **Disable Price Filtering**. To hide the price only on the product page, use **Disable Product Page Price**. Check external shop pages separately.

## Catalog-Only Visibility

Turn this on to exclude products from ordinary WordPress search while keeping published products accessible in catalogs and by direct link. The plugin removes product and product taxonomy entries from core sitemaps and requests `noindex, follow` on relevant product and taxonomy pages. With Yoast integration enabled, the catalog-only rules take priority over product metadata customization.

Both switches default to off on a fresh installation. Search engines may take time to revisit a URL. **Anyone with a public product link can still open it.** Keep confidential content unpublished. See [SEO and product URLs](../seo/) for checks.
