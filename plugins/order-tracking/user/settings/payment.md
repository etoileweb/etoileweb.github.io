---
layout: default
slug: order-tracking
menu: user
title: Payment Settings
---
**Premium or Ultimate.** Use a merchant PayPal account and check its terms and fees. A live payment form and automatic completion actions require a verified license and [Production environment](../premium/activate).

## Setting up Payment for an Order

1. In **Tracking → Settings → Payments**, enable **Allow Order Payment By PayPal**.
2. Enter the merchant **PayPal Email Address** and **Pricing Currency**. Choose a **Default Post-Payment Status** if a confirmed payment should move the order. Enter a **"Thank You" Page URL** for the return visit and save.
3. Edit an order, enter **Order Payment Price** in **PayPal Payment** and save. Check what an authorized visitor sees before asking for payment.

[![PayPal configuration fields for the payment status, merchant email, currency and return page](/img/{{ page.slug }}/otp-payment-switch.png)](/img/{{ page.slug }}/otp-payment-switch.png)

The payment form sends order identifiers, price, currency, merchant details and return and notification addresses to PayPal. PayPal processes payment and sends an instant payment notification. The plugin returns that notification to PayPal for verification and checks the payment against the order. A return to the thank-you page alone cannot confirm payment.

If payment is missing, compare the merchant, currency, amount and transaction receipt with PayPal before requesting another payment. Check the site's notification delivery and license state. Previously recorded receipts remain when paid access pauses. Restoring access does not replay completion actions for an already recorded receipt.
