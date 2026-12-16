---
layout: default
slug: order-tracking
menu: user
title: Customer Tracking Form
---
**Premium or Ultimate.** After [assigning an order](create), add the [Customer Form block](../blocks-shortcodes/customer-form-block) or [`[customer-form]`](../blocks-shortcodes/customer-form-shortcode) to a page and publish it.

[![Customer lookup requiring the number and matching email](/img/{{ page.slug }}/otp-customer-lookup.png)](/img/{{ page.slug }}/otp-customer-lookup.png)

## Using the Form

Test as a visitor. For example, enter `C204` and `sam@example.org` if those are the values you saved. The results should include only orders assigned to this customer. A number on its own is insufficient. Use the email on the customer record, which may differ from an individual order's email.

### Email Verification

A [linked user](wordpress-user) can open their list automatically. With **Require Login for Order Tracking**, use the authorized account. If orders are missing, check assignments and [access settings](../settings/access). If a large list is slow or unexpectedly empty, check the assignments in **Tracking → Orders** before recreating records. Ask your host to check for database or resource errors. To enable verified downloads, see [Export Orders](../orders/export).

## Linking to the Order Tracking Page

To make each number a link to a separate results page, set **Status Tracking URL** to the page containing the full Tracking Form and enable **Disable AJAX Reloads** under [Basic settings](../settings/basic). Save and test the link as a visitor. The destination still checks access.
