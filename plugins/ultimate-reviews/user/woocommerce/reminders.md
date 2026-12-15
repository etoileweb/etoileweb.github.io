---
layout: default
slug: ultimate-reviews
menu: user
title: WooCommerce Review Reminders
---
With [Premium and WooCommerce](enable), you can request a review after an order reaches a chosen status. Create the email first, then schedule it.

## Create the message

1. Publish a [submission page](../reviews/submit-review-form) with `[submit-review]`. Leave it open to different products so each link can identify the purchased item.
2. Open **Reviews > Settings > WooCommerce > Review Reminder Emails**. Under **Email Messages**, add a unique **Message ID**, a **Message Subject** and your **Message**.
3. Put the following in the message, replacing the example address with your submission page. Keep the single quotes.

`[review-items link='https://example.com/review/']`

This creates a separate review link for each eligible order item. To include the purchase date in the subject or message, use `[purchase-date]`. You can also format the body with `[section]...[/section]` and `[footer]...[/footer]` or add a general link with `[button link='https://example.com/']Visit the shop[/button]`.

Save the message. Choose the saved message under **Sample Email Message**, enter your own **Sample Email Address**, save the settings and choose **Send Sample Email** to check the layout. Test the product links with a test order on staging.

## Schedule the reminder

1. Under **Review Reminders**, choose **+ ADD** and enter a unique **Reminder ID**.
2. For **Email to Send**, select the message you saved.
3. Choose the order **Status** and set **Reminder Interval** and **Reminder Unit**. For example, choose Completed and a delay of seven days to request feedback a week after completion.
4. Save the settings. Check that the test order reached the selected status and the delay has passed before troubleshooting delivery.

![Review Reminders table with message, delay and order status fields](/img/{{ page.slug }}/urp-reminders.png)

## How purchase verification works

New reminder links are signed for the order and product and expire after 30 days. They omit the customer's email address and raw order key. Ask guest purchasers to use the billing email from the paid order. Keep each link private.

If verification fails, check the product, order payment status, billing email and link age. A product name by itself cannot verify a purchase. See [WooCommerce troubleshooting](faq).

## Style the email

Use **Review Reminder Styling** to adjust the email colors.

![WooCommerce review reminder color settings](/img/{{ page.slug }}/urp-reminder-style.png)
