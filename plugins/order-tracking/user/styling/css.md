---
layout: default
slug: order-tracking
menu: user
title: Custom CSS
---
In **Tracking → Settings → Basic → Custom CSS**, add rules for the published page. Save and check desktop and mobile views. For example, increase the tracking form heading size.

    .ewd-otp-order-tracking-form-div h3 {
      font-size: 1.5em;
    }

## CSS Selectors

Use `.ewd-otp-tracking-form` for the lookup, `.ewd-otp-tracking-results` for results and `.ewd-otp-customer-order-form` for Premium submissions. Keep keyboard focus, labels, errors and verification inputs visible. Check your theme's styles and clear caches if changes do not appear.

See [Styling Options](./) for Premium controls or [template overrides](../../developer/) for structural changes.
