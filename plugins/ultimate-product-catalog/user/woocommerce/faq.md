---
layout: default
slug: ultimate-product-catalog
menu: user
title: WooCommerce FAQ
---
## I have WooCommerce Sync enabled, but my products aren't syncing

1. Confirm WooCommerce is active, [Premium access](../premium/license-status) is valid and **WooCommerce Sync** is saved under **Product Catalog > Settings > WooCommerce**.
2. Read **Synchronization status**. A pending or running stage needs scheduled WordPress tasks. If the batch number never changes, have the site administrator check WP-Cron or the system scheduler.
3. A failed batch retries automatically. Leave sync enabled. For repeated failures, inspect **WooCommerce > Status > Logs** for `ewd-upcp-sync`. Record the stage, batch and affected product or term IDs for [support](../support/contact).
4. Check for missing, trashed or multiply linked products and conflicting term links. Do not create duplicate products or delete records to force a match. An existing integration can remain active without repeating the initial copy.

## Custom fields are not syncing with WooCommerce attributes

Manage global attributes and their terms in WooCommerce. Confirm they are assigned to the product and check its catalog fields. Catalog custom fields do not write back to global WooCommerce attributes. See [supported sync directions](sync#which-changes-travel-between-plugins).

## Why did a product stay in the other plugin after deletion?

Deletion does not propagate. Review the other product’s publication status, catalog placement and links separately.

## Can I disable the item count that shows in the cart?

Enable **Disable Cart Item Count** in **Settings > WooCommerce**.

## Can the cart pane open the cart instead of checkout?

Use **WooCommerce Cart Page**. If the button is missing, check [checkout eligibility](checkout#why-is-a-button-missing).

## Can I link back to the catalog?

Enable **WooCommerce Product Page** and **WooCommerce Back Link**. Test the [destination](product-page) with your store theme.
