---
layout: default
slug: ultimate-product-catalog
menu: user
title: Premium License Status and Recovery
---
Use **Product Catalog > Dashboard** to check Premium access after an update, a site move or a failed transfer. First confirm that **Ultimate Product Catalog** and **EWD Premium Helper** are active. For 5.7.0 use Helper 0.4.0.

## Read the status

As an administrator, look for **Premium license status** when a saved license needs attention. The recovery panel can be absent on a fresh install, during an active trial or with a valid license. If shown, check **Runtime status**, **Compatibility**, **Last successful validation**, **Last attempt** and **Reason**. A lifetime URL license and its support or update subscription have separate statuses. If you see an empty key field on a new installation, [activate Premium](activate) or [start a trial](trial).

- **Already active** — If a paid feature is unavailable, check the affected feature’s settings and your WordPress permissions.
- **Cached access** — Helper can temporarily use a previous successful check for the same key and site during a communication failure. **Cached access ends** is fixed at up to seven days from the successful validation. Repeated failures do not extend it.
- **Legacy transition or recovery** — Follow the displayed deadline. An upgrade does not grant a new trial. Check the saved key while access is still available.
- **Trial ended, invalid, revoked or site unauthorized** — Check the site URL and key. A rejected license cannot rely on the outage allowance. Contact [support](../support/contact) for a site move or a disputed status.

## Recheck or replace a key

1. Check that the site can reach Étoile Web Design over HTTPS and that WordPress scheduled tasks can run. Helper reads the saved result locally, normally schedules a refresh after a day and can retry communication failures after an hour. Actual timing depends on scheduled tasks.
2. Choose **Recheck license**. This sends the product identifier, key, site URL and requested operation to the licensing service. If a check just ran, wait a minute before trying again.
3. If you have a new key, use **Replacement key** and **Validate and replace**. Check the result before assuming access has changed.

Free catalog features remain available if Premium cannot be verified. Settings and products are retained, but paid work such as spreadsheet transfers and WooCommerce synchronization requires restored access. Recheck a product, its custom fields and [synchronization status](../woocommerce/sync). For an interrupted import, [retry the identical file](../products/import#recover-an-interrupted-import).

When requesting help, include both versions, the status message and time of the last attempt. Leave license keys out of screenshots and public posts.
