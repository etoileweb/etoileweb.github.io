---
layout: default
slug: order-tracking
menu: user
title: Customer Order Form
---
**Premium or Ultimate.** Let a visitor request a new job, such as a speaker repair. To view existing orders instead, use the [Customer Form](tracking-form).

1. Under **Tracking → Settings → Premium → Customer Order Form**, choose the starting status, number prefix or suffix, rep selection and [administrator notification](../notifications/notifications). Without a default status the form uses the first configured status.
2. Add the [Customer Order Form block](../blocks-shortcodes/customer-order-form-block) or [customer-order shortcode](../blocks-shortcodes/customer-order-shortcode) and publish.
3. Enter an order name, email, notes and any required [custom fields](../custom-fields/orders). With Ultimate SMS access, the form also requires **Order Phone Number**. Complete the verification challenge if configured.
4. Submit once. Unless a redirect is configured, look for confirmation with a generated number. Check the new entry in **Tracking → Orders** before sharing it with a customer.

[![Customer Order Form with name, email, phone number, customer notes and Send Order button](/img/{{ page.slug }}/otp-customer-order-form.png)](/img/{{ page.slug }}/otp-customer-order-form.png)

A linked customer account can supply the assignment. **Assign Orders to Customers** can also match an existing customer by email. Review the assignment before exposing private details.

## If submission fails

Reload an expired form and exclude the page from stale caches. If you enabled Google reCAPTCHA, configure the site and secret keys for your domain. The browser loads Google's challenge and the site sends the response and verification credential to Google. Check Google's terms and usage limits. Failed verification blocks submission. This check does not verify ownership of an email address.
