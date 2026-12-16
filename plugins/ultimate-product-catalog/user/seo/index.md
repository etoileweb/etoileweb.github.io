---
layout: default
slug: ultimate-product-catalog
menu: user
title: SEO Settings
---
First decide how visitors should find your products. [Catalog-Only Visibility](../settings/showcase) is available in Free. The options under **Product Catalog > Settings > SEO** require [Premium](../premium/activate).

## Product URLs

A link from a catalog can use a query such as `?singleproduct=5` on the catalog page. For a readable address, enter a unique slug for the product and turn on **Pretty Permalinks**. **Permalink Base** defaults to `product`. A product with the slug `tide-mug` under a catalog at `/studio/` could use `/studio/product/tide-mug/`.

**Post Type Permalink Base** controls the separate WordPress product post URL. See [post types and archives](post-types). After changing a base, save the plugin settings and, if necessary, resave **Settings > Permalinks** in WordPress. Test existing links and arrange redirects for changed URLs.

## Yoast SEO

1. Activate Yoast SEO and confirm Premium access. For Catalog 5.7.0, update Helper to 0.4.0. Leave **Catalog-Only Visibility** off if you want product metadata substitutions.
2. Set **SEO By Yoast Integration** to **Yes**. Fill in the product’s Yoast meta description. Choose **Add** to append that text to the page description or **Replace** to use just the product description stored in Yoast.
3. Set **SEO Title** to a pattern such as `[product-name] | [page-title]`. The other supported substitutions are `[category-name]` and `[subcategory-name]`. Use the hyphen in the subcategory token.
4. Save and compare the catalog page with an individual product while signed out. Inspect the title, meta description and canonical URL in the page source. A product’s canonical should identify that product. The main catalog should retain its own metadata.

Check the link from the catalog itself. In 5.7.0, draft, private or missing products should not display public product details. A stale link may return visitors to the catalog. If metadata stays at the page default, confirm that the product is published without a password, check the visibility setting and review [template timing](../../developer/#yoast-and-custom-templates).

## Why is there no purchase offer?

A displayed price alone is insufficient. In 5.7.0, product offer data requires a visible product-page price, active WooCommerce sync and checkout, and an [eligible linked product](../woocommerce/checkout). The offer uses WooCommerce’s price and currency. A standalone showcase can display a product without an offer.
