---
layout: default
slug: order-tracking
menu: user
title: Show WooCommerce Shipments
---
**Premium or Ultimate.** With [WooCommerce integration](./) active, the tracking page can show native WooCommerce fulfillments. This read-only display works without an EasyPost account. WooCommerce 11.0.1 supports this workflow when its Fulfillments feature and API are available.

1. Check that **Fulfillments** is enabled in your WooCommerce feature settings. Open an order linked to Order Tracking.
2. In WooCommerce, create a native fulfillment for the items and quantities dispatched. Add a carrier, tracking number and tracking URL if available. Mark the fulfillment fulfilled.
3. Open the linked tracking result as an authorized visitor. Look for **Shipments**. A valid tracking URL adds a **Track shipment** link.

[![Shipments section with the carrier, a fictional tracking number and one replacement stylus](/img/{{ page.slug }}/otp-shipments.png)](/img/{{ page.slug }}/otp-shipments.png)

Only eligible fulfilled records for that order appear. Drafts, deleted records and private or custom fulfillment states are excluded. A third-party tracking field alone is insufficient. If the feature is disabled or unavailable, ordinary order tracking remains.

Make corrections in WooCommerce. Order Tracking does not create shipments, send a second shipment notification or query the carrier for this list. For recent scans and estimates, see [Ultimate Carrier Tracking](../orders/carrier-tracking).
