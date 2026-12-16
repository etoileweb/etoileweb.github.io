---
layout: default
slug: order-tracking
menu: developer
title: Order Tracking Developer Documentation
---
For site configuration, use the [User Guide](../user/). Check [upgrade notes](../user/getting-started/upgrade) before carrying overrides forward to 3.8.0.

## <a id="templates"></a>Template overrides

1. Find the template in the component that supplies it. Core templates such as `order-form.php` and `order-results.php` are in `wp-content/plugins/order-tracking/ewd-otp-templates/`. Since 3.7, paid templates such as `customer-name.php`, `customer-order-form.php` and `order-shipments.php` are in `wp-content/plugins/ewd-premium-helper/includes/otp/ewd-otp-templates/`.
2. Copy only the file you need into `ewd-otp-templates/` in the active child theme. Keep its filename. For example, to customize the customer name row, copy the Helper's `customer-name.php` to `wp-content/themes/your-child-theme/ewd-otp-templates/customer-name.php`. For wording alone, try [Labelling](../user/labelling/) first.
3. In the copy, adjust the markup and preserve escaping, form fields, verification values, hooks and result containers. The view checks the active theme, parent theme and component fallback in that order unless filters change the search. Paid templates still require current access.
4. Test a public lookup, a failed lookup, a linked user, AJAX and full-page results. Compare overrides against the latest originals after each upgrade. Temporarily remove your override on staging to isolate a missing form field or shipment section.

The `ewd_otp_template_default_directory` filter receives the fallback directory, template name and view. `ewd_otp_template_directories` filters the ordered directory list. Keep the trailing slash. Use `ewd_otp_tracking_form_shortcode_atts` for tracking form attribute defaults. The `ewd_otp_insert_customer_order` action receives the order after a successful customer submission.

## REST API

**Ultimate.** Under **Tracking → Settings → API → App API Keys**, use **Add Key** and select only the access your application needs. Use a server-side client over HTTPS. Keep the app key separate from the plugin license. Never put keys in page markup, shared URLs or logs.

For v2 use an `Authorization` header with the Bearer scheme and the app key. Use WordPress's REST base for the site. For example, request 25 orders with `GET /wp-json/order-tracking/v2/orders?page=1&per_page=25` on a site using the usual REST path.

- The collection starts on page 1. The default page size is 50 and the maximum is 100. Follow `X-WP-TotalPages`. Use the internal numeric order ID for `GET /orders/{id}`.
- Under the same v2 namespace, read `/order-statuses` and `/order-locations` for configured values. Update access is required for `POST /orders/{id}/status` with the `status` field or `POST /orders/{id}/location` with `location`. Test only against disposable orders and consider notification settings.
- If a client receives 401, check header forwarding and key validity. For 403, check app permissions, Ultimate access and the Helper pairing. Native shipments and EasyPost carrier events are separate from this API.

Legacy v1 clients still use the `apiKey` query parameter. A collection matching more than 1,000 orders returns an error. Move clients to paginated v2 reads and verify identifiers and permissions before retiring v1 usage.
