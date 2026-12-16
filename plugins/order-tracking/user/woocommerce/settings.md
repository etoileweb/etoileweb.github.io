---
layout: default
slug: order-tracking
menu: user
title: WooCommerce Integration Settings
---
Open **Tracking → Settings → WooCommerce** and enable [WooCommerce Integration](./) to see the related options.

## Order numbers and display

<a id="woocommerce-prefix"></a>**WooCommerce Prefix** adds text before the internal WooCommerce ID. Unless <a id="disable-woocommerce-random-suffix"></a>**Disable WooCommerce Random Suffix** is on, four random characters are added. For internal ID 2041 and prefix `WEB-`, one possible number is `WEB-2041a7k2`. A custom storefront number can differ. Check for duplicates before disabling the suffix.

Use <a id="show-tracking-on-order-page"></a>**Show Tracking On Order Page** for order details and **Show Tracking On View Order Page** for the account view. Confirm the [Status Tracking URL](../settings/basic) and test as the buyer. <a id="location-dropdown-for-woocommerce-orders"></a>**Location Dropdown for WooCommerce Orders** adds location selection to the WooCommerce order screen.

## Map or replace statuses

Map Completed, Unpaid, Processing, Cancelled, On-Hold, Failed and Refunded to the stages your site uses. For example, map Processing to *In Service* and Completed to *Ready / Complete*. Check the mapping in both directions before relying on it. Multiple WooCommerce states mapped to the same label can make the reverse choice unclear.

<a id="replace-woocommerce-statuses-with-status-tracking-statuses"></a>**Replace WooCommerce Statuses with Status Tracking Statuses** changes the available statuses. Test order lists, checkout and other store extensions on a copy before enabling it.

<a id="disable-revert-woocommerce-statuses-on-deactivation"></a>**Disable Revert WooCommerce Statuses on Deactivation** opts out of the normal attempt to restore standard statuses. Orders left with custom statuses may disappear from WooCommerce lists. Back up and check affected orders before and after deactivation. See [synchronization troubleshooting](faq).
