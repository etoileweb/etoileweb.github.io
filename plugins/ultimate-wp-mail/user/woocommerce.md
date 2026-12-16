---
layout: default
slug: ultimate-wp-mail
menu: user
title: Notify WooCommerce customers
---
Activate WooCommerce and create a [saved email](email). Email events are available in Free. Sending a text requires [Ultimate SMS](sms). For **Subscription Created**, you also need the WooCommerce subscription integration that creates the subscription at checkout.

## Send a follow-up after purchase

1. Go to **Settings → Send Events**, add an enabled row and choose **X Time after Purchase**.
2. In **WC Include**, choose **Any Product**, a product or a category. Select the template, set **Target** to **User** and choose a delay such as one day. Save the settings.
3. On a test site, place a paid order with a registered test customer and a matching product. Use a short delay for the test, then restore the intended delay. Check [Diagnostics](diagnostics) and confirm the order details in the message.

**Product Purchased** listens for payment completion. **X Time after Purchase** uses the order creation time and checks for paid orders. For example, a one-day delay makes an order created on Monday afternoon due on Tuesday afternoon. Cron may run later.

The delayed check looks back 24 hours from the current due cutoff and selects up to 100 eligible orders per pass. An order can fall outside this window during downtime or after a long payment delay. Compare your orders with notification history before arranging any manual follow-up. An empty queue does not prove that every older order was processed.

## Other store events

- **X Time after Cart Abandoned** uses saved cart activity. Test with a signed-in customer and a cart that still contains items after the delay. Do not assume that anonymous carts are covered.
- **Product Added** and **Subscription Created** have their own event choices. Check the product filter, target and message for each. Avoid enabling overlapping rules for the same purpose.

## Send once to previous purchasers

Enable **Settings → Basic → WooCommerce Integration** and save. In the email editor, open **WooCommerce Lists** and choose all previous purchasers, a product or a product category. Check your selection before using **Send Email to Selected Groups**.

The purchaser list uses paid orders linked to WordPress user accounts. Guest orders without a customer ID do not add a user. The scan covers up to 10,000 orders before filtering. If more orders are found, the plugin rejects the request without queuing a partial audience. Use a smaller verified [saved list](lists) instead.

Version 1.4.0 moved order lookups to WooCommerce APIs for improved High-Performance Order Storage (HPOS) compatibility. On a staging copy, verify an actual order and its message fields after changing order storage or reactivating WooCommerce.
