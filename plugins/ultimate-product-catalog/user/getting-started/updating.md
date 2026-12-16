---
layout: default
slug: ultimate-product-catalog
menu: user
title: Updating to 5.7.0
---
For **Ultimate Product Catalog 5.7.0**, use WordPress 6.0+ and PHP 7.4+. If you use Premium or a trial, update **EWD Premium Helper to 0.4.0** in the same maintenance window. Free sites can update the catalog plugin alone.

## Before you update

1. Back up the database, plugins, theme and uploads. Rehearse the update on staging. A product spreadsheet alone cannot restore a site.
2. Record current versions, product and catalog counts, key page URLs, display settings and WooCommerce synchronization status. Save copies of custom CSS and [theme overrides](../../developer/).
3. Let active imports finish. Confirm that WordPress scheduled tasks run. A staging URL may have a different license status from the live site.

## Update the plugins

1. In **Plugins > Installed Plugins**, update Helper first if you use it. If you received a ZIP, use **Plugins > Add Plugin > Upload Plugin** and check the versions before replacing the installed copy.
2. Update **Ultimate Product Catalog** and confirm both required plugins are active. If you updated the catalog first and Premium is unavailable, finish the Helper update before changing settings or entering a new key.
3. Open **Product Catalog > Dashboard**. Check [Premium license status](../premium/license-status) if applicable. The general compatibility check starts at Helper 0.3.0. Use the recommended 0.4.0 pairing for 5.7.0, including the updated Yoast integration.
4. For older installations converting legacy data, let the scheduled conversion resume if interrupted. Compare counts and spot-check category membership before importing anything again. If progress stops, check scheduled tasks and [contact support](../support/contact) with versions and counts.

## What changed since August 2026

- **5.3.17** updated compatibility with WordPress 7.1 and WooCommerce 11.0.
- **5.4.0** changed mobile [filtering](../catalogs/filtering), request handling, admin permissions and [WooCommerce sync](../woocommerce/sync). Verify the roles that edit products and manage settings.
- **5.5.0 and 5.5.1** improved license recovery, WooCommerce links and spreadsheet transfers. Version 5.5.1 accepts supported comma-formatted prices.
- **5.6.0 and 5.6.1** moved spreadsheet processing into Helper, added [XLSX export](../products/export) and updated Helper compatibility. The 5.6.0 release recommended Helper 0.3.1.
- **5.7.0** adds [responsive thumbnail settings](../block-shortcodes/responsive-layout), revises public product links and [SEO](../seo/), and improves recovery for legacy upgrades and damaged imports.

## Check before going live

- Open a catalog and a published product while signed out. Test filters, search, sorting, pagination and the back button on a phone and desktop. Check old product links.
- Existing blocks keep their catalog defaults until you change them. Compare a shortcode page and a block page, including custom layouts. Clear site and browser caches before diagnosing stale output.
- Check [price and visibility options](../settings/showcase), product titles, descriptions and URLs. Verify that a showcase still hides prices where intended.
- On Premium sites, check custom fields, product tabs and a small [test import](../products/import) on staging. Loss of access preserves saved data and settings. Restore access before editing paid features.
- For WooCommerce, verify **Synchronization status** and test one eligible item through to the cart without placing an order. Completed integrations do not need a fresh full sync.

If results differ, pause rollout. Compare staging with the backup and record the steps to reproduce the issue. If you must roll back, restore a matching set of files and data, accounting for any new orders or edits first.
