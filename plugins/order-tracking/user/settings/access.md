---
layout: default
slug: order-tracking
menu: user
title: Tracking Access and Customer Notes
---
Decide what someone who knows an order number should be able to see. Use a fictional order to test as a visitor. An administrator can have access that a customer lacks.

## Choose an access mode

1. **Public (Free)** — with both verification options off, a visitor can look up an order by number. Keep the displayed fields suitable for public viewing. Public tracking is read-only.
2. **Email Verification (Free)** — under **Tracking → Settings → Basic**, turn on **Email Verification** and save. Enter the number and matching order email on the form. This compares addresses. There is no emailed code. A valid tracking link or authorized account can also allow a read.
3. **Require Login for Order Tracking (Premium)** — first [link a customer](../customers/wordpress-user) or [sales rep](../sales-reps/wordpress-user) to a WordPress account and assign the order. Enable this option under **Tracking → Settings → Premium**. It takes precedence over email verification. Only authorized staff or the associated account can open the order, even from a tracking link.

Review **Order Information Displayed** in [Basic settings](basic). Avoid **Show Orders?** on a public page if order numbers are private. Hiding a row from your admin table does not restrict access.

[![Premium setting requiring an account associated with the order](/img/{{ page.slug }}/otp-login-access.png)](/img/{{ page.slug }}/otp-login-access.png)

## Why can I read the order but not edit a note?

Select **Customer Notes** for display. In email mode, use the current private order link or an authorized linked or staff account. A matching email or a link from a customer list alone only proves enough to view the order. In login mode use the authorized account. Public mode prevents front-end changes.

Set **Status Tracking URL** before using `[tracking-link]` in [messages](../notifications/email). Share each link only with the intended recipient. Resending can reuse the current link. Rotating the private link invalidates the previous token. Try the newest message if an older link fails.

## Customer and sales rep lists

A manual [customer](../customers/tracking-form) or [sales rep](../sales-reps/tracking-form) lookup needs the number and matching email even when a single order is public. A linked account can open its own list automatically. In login mode the associated account or staff authorization is required. If a list or download expires, open the form and verify again.
