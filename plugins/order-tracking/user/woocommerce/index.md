---
layout: default
slug: order-tracking
menu: user
title: WooCommerce Integration
---
**Premium or Ultimate.** The WooCmmerce integration in Order Tracking requires WooCommerce 7.1 as its minimum. Use the [paired Helper](../premium/activate) and meet WooCommerce's own requirements. Native shipment display also needs [WooCommerce Fulfillments](shipments).

1. Activate WooCommerce and set up your [tracking page](../orders/add-tracking-form-to-page). Check the [statuses](../orders/statuses) you plan to use.
2. Open **Tracking → Settings → WooCommerce**. The plugin defaults to integration and status replacement when no values are stored. Check both switches. Enable **WooCommerce Integration** and review [numbering, status replacement and mappings](settings) before saving.
3. Place a test order through checkout. Look for one corresponding record under **Tracking → Orders**. Verify its number and current status, then change a mapped status in WooCommerce and compare the result.

[![WooCommerce Integration enabled with status replacement and the option to disable reversion both off](/img/{{ page.slug }}/otp-woocommerce-1.png)](/img/{{ page.slug }}/otp-woocommerce-1.png)

New eligible orders and WooCommerce status changes can flow into Order Tracking on a local or staging site, even before you choose an operating environment. Customer notifications from this synchronization and writes back to WooCommerce require [Production](../premium/activate). A successful staging import cannot confirm live delivery.

Both classic and block checkout events are supported. The relationship uses the internal WooCommerce ID across classic storage and High-Performance Order Storage (HPOS). Enabling the integration does not bulk import old orders. See [troubleshooting](faq).
