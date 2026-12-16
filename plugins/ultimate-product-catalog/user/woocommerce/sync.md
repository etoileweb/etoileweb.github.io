---
layout: default
slug: ultimate-product-catalog
menu: user
title: WooCommerce Sync
---
**Premium** synchronization connects products on the same WordPress site. It can create products in both systems and update existing records. Back up both sets of data and test on staging before enabling it.

## Start and monitor sync

1. Activate WooCommerce, Ultimate Product Catalog and [EWD Premium Helper](../premium/activate). Confirm Premium access and that WP-Cron or a system scheduler running WordPress tasks is working.
2. Open **Product Catalog > Settings > WooCommerce**, turn on **WooCommerce Sync** and save.
3. Check **Synchronization status**. The initial run processes categories, tags, WooCommerce attributes and products in batches. You can leave the page. Return to check the stage and batch number.
4. After completion, compare a linked simple product on both sides. Test a small description change on staging, then check price, visibility, images and categories before rolling out.

If the status says the existing integration was preserved, ongoing synchronization is active. A full initial run is unnecessary. A failed batch retries automatically and retains completed progress. See [troubleshooting](faq) if the same batch keeps failing.

## Which changes travel between plugins?

- **Simple products** can be created or updated in WooCommerce from the catalog. Shared data includes the name, description, display or publication state, supported prices, featured and gallery images, categories and tags. Use decimal prices without thousands separators.
- **Variable, grouped, external and other non-simple products** can appear in the catalog from WooCommerce. Maintain them and their variations in WooCommerce. Catalog edits do not write those products back.
- **WooCommerce attributes** are managed in WooCommerce. Supported attributes can populate catalog custom fields. Creating a custom field in the catalog does not create a global WooCommerce attribute.
- **Stock, shipping, tax and purchasing rules** belong in WooCommerce. Removing one product does not delete its counterpart. Check both records before retiring an item.

If WooCommerce or Premium becomes unavailable, restore it and confirm the status before relying on new changes. [Checkout](checkout) requires a usable product link as well as synchronization.
