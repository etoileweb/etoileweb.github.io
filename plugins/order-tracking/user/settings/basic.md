---
layout: default
slug: order-tracking
menu: user
title: Basic Settings
---
Under **Tracking → Settings → Basic**, start with these controls and choose **Save Changes**. Check the published page while signed out.

## Tracking results

- <a id="order-information-displayed"></a>**Order Information Displayed** selects details such as status, notes and dates. Keep private information off public pages. <a id="hide-blank-fields"></a>**Hide Blank Fields** removes empty values.
- <a id="form-instructions"></a>**Form Instructions** sets the message above the form. For changes on a single page, see the [tracking shortcode](../blocks-shortcodes/tracking-form-shortcode).
- <a id="email-verification"></a>**Email Verification** asks for the matching order email. Check [access and note permissions](access) before enabling customer notes. Premium login requirements take precedence.

[![Email Verification switch and explanation of single-order and customer list access](/img/{{ page.slug }}/otp-email-access.png)](/img/{{ page.slug }}/otp-email-access.png)

- <a id="status-tracking-url"></a>**Status Tracking URL** is the published address containing the tracking form. Set it for links in [email messages](../notifications/email) and WooCommerce.
- <a id="disable-ajax-reloads"></a>**Disable AJAX Reloads** switches to a full page load. <a id="new-window"></a>**New Window** requires AJAX to be disabled. <a id="display-print-button"></a>**Display "Print" Button** offers printing of the results.

## Display and timing

<a id="custom-css"></a>Use [Custom CSS](../styling/css) to style the page. <a id="google-maps-api-key"></a>Premium sites using **Tracking Map** also need [locations and a Google Maps API key](../orders/locations).

<a id="datetime-format"></a>**Date/Time Format** accepts [PHP date formatting](https://www.php.net/manual/en/datetime.format.php), for example `Y-m-d H:i`. New status times follow the WordPress timezone. <a id="use-wp-timezone"></a>**Use WP Timezone** only affects interpretation of timestamps from before 3.6.0.

<a id="order-email-frequency"></a>Use **Order Notification Frequency** to decide when to send a [configured notification](../notifications/notifications).
