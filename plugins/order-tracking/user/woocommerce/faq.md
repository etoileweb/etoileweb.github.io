---
layout: default
slug: order-tracking
menu: user
title: Troubleshooting WooCommerce
---
## Why is a new order missing?

Check [Helper access](../premium/activate), the integration switch and the saved mappings. Check that the checkout completed and the order is no longer a draft. A new WooCommerce order can also be picked up outside checkout if WooCommerce sends the creation event with an eligible order. Existing orders do not get a bulk backfill.

## Why do the numbers differ?

The [tracking number](settings) is based on the internal WooCommerce ID. A blank prefix and disabled random suffix can match the internal ID. A numbering extension can display something else. Check the linked record before creating another one.

## Why did a status change only on one side?

Check that both statuses still exist and the [mapping](settings) is correct. Local and staging sites can receive WooCommerce updates while outbound changes and related customer alerts remain paused. On a live site verify **Production**, license state and scheduled tasks. Check both saved statuses before retrying.

If a synchronization warning remains, an administrator should resolve the stated storage or access issue and reconcile the current status where offered. A matching status alone cannot confirm retry cleanup. Review any failure notice before trying again. Avoid repeated saves that could trigger messages.

## Why are tracking details missing?

Check the [tracking page](../orders/add-tracking-form-to-page), access mode and buyer association. For parcels, check [native shipment eligibility](shipments). For persistent issues, send [support](../support/contact) the versions, environment and exact message without private order details.
