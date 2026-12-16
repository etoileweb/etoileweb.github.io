---
layout: default
slug: order-tracking
menu: user
title: Enable Notifications
---
## Statuses

1. Create an [email](email), [Ultimate WP Mail template](ultimate-wp-mail) or [Ultimate SMS message](sms).
2. Open **Tracking → Settings → Statuses**. For each public status, choose a **Notification** and save. For example, assign a pickup message to *Ready / Complete*.
3. Under **Settings → Basic**, choose **Order Notification Frequency** and save. Choose **On Status Change** for changes, **On Save** for saves, **On Creation** for new orders only or **Never** to disable these customer notifications. A new order can also send the starting status message unless the frequency is **Never**.

[![Four frequency choices for customer order notifications](/img/{{ page.slug }}/otp-order-notification-frequency.png)](/img/{{ page.slug }}/otp-order-notification-frequency.png)

## Other Notifications

In **Settings → Premium**, choose **Customer Notes Notification** or **Customer Order Notification** for administrator alerts. Set **Admin Email** under **Notifications** or leave it blank for the WordPress administrator address. Ultimate also offers an **Admin Phone Number** for SMS. For assigned reps, review **Sales Reps Status Notifications** and the selected message.

If nothing arrives, verify the recipient, status, frequency and saved template. Check WordPress mail delivery separately. [WooCommerce synchronization](../woocommerce/) can create records without sending messages outside Production.
