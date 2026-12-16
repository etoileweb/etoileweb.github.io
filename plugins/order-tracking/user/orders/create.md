---
layout: default
slug: order-tracking
menu: user
title: Create an Order
---
1. Open **Tracking → Orders → Add New**. Give the order a descriptive **Order Name** and a unique **Order Number**. Customers use the number to track the order. The internal record ID is different.
2. Enter a customer email for [email verification](../settings/access) or notifications. Select a [status](statuses). Premium sites can select a location, customer and sales rep. Ultimate adds the phone field shown below. Configure [SMS](../notifications/sms) separately.
3. **Show in Admin Table?** determines whether staff see the order in the list. Use **Public Order Notes** for information visitors may see and **Private Order Notes** for internal information.
4. Choose **Save Order**. Visit your [tracking page](add-tracking-form-to-page) and check the result. To change progress later, edit the row, select the new status and choose **Update Order**.

[![Order Details fields including number, email, status, Premium assignments and admin table visibility](/img/{{ page.slug }}/otp-add-new-order.png)](/img/{{ page.slug }}/otp-add-new-order.png)

## Status history

Review the **Statuses** section on the edit screen before removing a history entry. Deleting an entry affects the recorded timeline and may change [analytics](workflow-analytics).

Here is another workshop order. The customer can enter order number `MW-2041` to see the repair move from *Received* to *Assessment*, *In Service* and *Quality Check*. The fields shown depend on [Basic settings](../settings/basic).

[![Tracking result for turntable repair MW-2041 showing the four recorded status updates](/img/{{ page.slug }}/otp-tracking-result.png)](/img/{{ page.slug }}/otp-tracking-result.png)

## Premium Features

Use [Custom Fields](../custom-fields/orders) for information such as repair type. For an order that requires payment, review [PayPal settings](../settings/payment).
