---
layout: default
slug: ultimate-wp-mail
menu: user
title: Send an email when someone registers
---
## Create a welcome event

1. [Save a welcome email](email). Start with a staging site and an address you control.
2. Open **Emails → Dashboard → Settings → Send Events** and select **+ ADD**. Make sure **Enabled** is on.
3. Set **Action Type** to **On Registration**. Choose your template under **Email** and set **Target** to **User**. Choose a **Delay** of zero for an immediate welcome. Scroll across the event table if the last columns are out of view.
4. Click **Save Changes**. Reopen the tab to confirm the row. Create a new test account and look for the event in [Emails → Diagnostics](diagnostics). Check the inbox separately.

[![Enabled On Registration event with a welcome email, User as the target and a zero-minute delay](/img/{{ page.slug }}/event.png)](/img/{{ page.slug }}/event.png)

For a staff notification, use **Admin** where offered and set **Admin Email** under **Contact Information**. If you need both messages, create two rows and verify the targets. Each enabled row can cause another send.

## Other events

- **User events** cover profile updates, role changes, password resets and time since last login.
- **Site events** include [Post Published in Interest](interests) and **New Comment after Commenting**.
- **Custom post events** take a **Custom Post Type**. For **Custom Post Type Deleted**, use zero delay. The plugin pauses older delayed deletion events and disables them on save because the deleted record is no longer available. Set the delay to zero and re-enable the row if you still want it.
- **WooCommerce events** can use product or category filters. See [store notifications](woocommerce).
- **Ultimate** sites can also choose a saved [SMS template](sms) from the message selector.

## Timing and delayed messages

**Notification polling interval (minutes)** defaults to 5 and has a minimum of 1. This is how often WordPress cron should check scheduled work. The delay on a row determines when the message becomes due. A quiet site or a stopped cron runner can make a send late. Check the UTC due time and attempts in Diagnostics before creating another row.
