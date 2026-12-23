---
layout: default
slug: ultimate-wp-mail
menu: user
title: Upgrade Ultimate WP Mail
---
**Free email only?** Back up the site, try the update on a staging copy, then update Ultimate WP Mail under **Plugins → Installed Plugins**. You can skip EWD Premium Helper and the SMS procedure. Continue with the [checks after updating](#checks-after-updating).

**Using Ultimate SMS?** Plan one maintenance window for **EWD Premium Helper first**, then **Ultimate WP Mail**. Check that your site meets the [requirements](install) and that other Etoile plugins sharing the Helper support it. A partial update can pause paid features.

## What changed since August 2026

| Version | What to review |
| --- | --- |
| 1.4.0 · October 5 | Review who can send and read logs. Check [Diagnostics](diagnostics), scheduled events, [log retention](logging), unsubscribe links and tracking. WooCommerce order lookups use its order APIs for improved HPOS compatibility. |
| 1.5.0 · November 24 | SMS functionality moved to the Helper. This release called for Helper 0.3.1. The email editor respects your Email Categories choice in Screen Options. |
| 1.5.1 · November 25 | Updated Helper compatibility. Check the installed pair before relying on paid events. |
| 1.6.0 · December 14 | Pair with Helper 0.4.0. Turning off **Track Opens** now stops new open records even for messages sent before you changed the setting. |

## Updating a site that uses SMS

1. Back up files and the database together. Record active versions, site URL, template and event settings, form mappings, scheduled work and recent SMS request IDs. Check service outcomes and credit history. Keep test copies from contacting customers.
2. Update or [install the Helper](sms) first. Keep the original mail plugin active. If SMS may be in progress, have your site operator stop new paid triggers and competing WordPress and host cron runners. Let active sends settle.
3. If SMS retries are pending, follow the [operator handover procedure](../developer/#pending-sms-handover) **before replacing Ultimate WP Mail**. Stop if the capture fails or you cannot confirm the queue state. Ask your host or [Etoile support](https://www.etoilewebdesign.com/support-center/) to help.
4. Make sure Ultimate WP Mail is updated to the latest version. Check both plugin versions and [Ultimate license status](sms). Inspect saved SMS content, events, forms and retained retries under **Emails → Diagnostics**.
5. If you prepared a handover, use **Resume prepared SMS handover** only after the checks pass. Restart the paused triggers and cron runners once. Review missed and blocked messages individually. Restoring access does not replay them automatically.

Do not restore an old database over newer service results. For an uncertain charge or send, keep the original request ID and [reconcile the result](diagnostics#sms-retry-recovery) before attempting another send.

## Checks after updating

- Reopen an email template and a saved list. Check members, opt-outs and your sender. Create a [test registration](events) and compare Diagnostics with the receiving inbox.
- Check **Settings → Logging**. An explicit choice to disable body capture is retained. If no choice was saved, capture is on. Older logs require deliberate cleanup.
- Check **Settings → Basic** for both tracking switches. Review [what happens to older messages](logging).
- Review delayed custom post deletion events and [WooCommerce follow-ups](woocommerce) after downtime. Check both user and admin targets.
- If an integration is missing, restore the required plugin or access before editing its rules. Saved paid settings can remain visible but read-only.
