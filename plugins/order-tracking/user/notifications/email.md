---
layout: default
slug: order-tracking
menu: user
title: Create and Edit Emails
---
In **Tracking → Settings → Notifications → Email Messages**, edit a row or choose **+ ADD**. Give the template a **Name** for your team, a **Subject** and a **Message**. Open the message editor, save the text and choose **Save Changes**. Then [assign the notification](notifications).

[![Email Messages settings with the Default template, subject and message preview](/img/{{ page.slug }}/otp-emails-table.png)](/img/{{ page.slug }}/otp-emails-table.png)

## Example

**Subject** — Repair `[order-number]` is now `[order-status]`

**Message** — Your `[order-name]` was updated on `[order-time]`. Check progress at `[tracking-link]`.

## Order-Specific Information

- `[order-name]`, `[order-number]` and `[order-status]` insert the order name, number and customer-facing status. `[order-time]` is the status update time.
- `[order-notes]` inserts public notes and `[customer-notes]` inserts the customer's notes. Review who will receive them.
- `[tracking-link]` requires **Status Tracking URL** in [Basic settings](../settings/basic). Treat the resulting link as private. [Login requirements](../settings/access) still apply.
- With appropriate paid access and assignments, use `[customer-name]`, `[customer-number]`, `[customer-id]`, `[sales-rep]` or `[sales-rep-number]`. For a customer lookup use the number, since the ID is an internal record identifier.
- Enclose a [custom field slug](../custom-fields/create) in brackets, for example `[repair-type]`.

These placeholders belong in a notification template. For a page, use [form shortcodes](../blocks-shortcodes/).
