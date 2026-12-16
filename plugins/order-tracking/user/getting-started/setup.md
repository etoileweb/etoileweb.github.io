---
layout: default
slug: order-tracking
menu: user
title: Walk-Through
---
On first activation the setup screen shows whether a tracking page is configured and which access mode applies. You can complete these steps in Free.

## 1. Choose statuses

Choose **Starter workflow**. General Order Tracking, Custom Production / Manufacturing, Repair / Service, B2B Fulfillment / Approval and Project / Application Status each supply a different list. For a repair shop, choose **Repair / Service** and select **Replace statuses with template**.

**This replaces the configured status list.** On a working site, review existing orders, notifications and integrations first. To keep your list, [edit individual statuses](../orders/statuses) instead. A percentage controls the graphic. It never moves an order automatically.

[![Repair workflow with six statuses from Received at 10% to Ready / Complete at 100%](/img/{{ page.slug }}/otp-walkthrough.png)](/img/{{ page.slug }}/otp-walkthrough.png)

## 2. Add an Order Tracking Page

Select **Next**, enter a title such as *Track a repair* and choose **Create Page**. This publishes the page and saves its URL. If you already have a page, [add the form manually](../orders/add-tracking-form-to-page) and set **Status Tracking URL**.

## 3. Set Key Options

Select information suitable for your visitors. Choose a notification frequency and use **Save Options**. The walk-through’s **On Change** option corresponds to **On Save**. For status changes only, select **On Status Change** in [Basic settings](../settings/basic) after setup. Check [tracking access](../settings/access) before entering personal information.

## 4. Create an Order

Enter a unique number such as `MW-2041`, a name such as *Turntable repair* and a starting status. Look up the number on the tracking page. If setup reports a missing page, check that the saved address opens the published page with the form.
