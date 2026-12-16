---
layout: default
slug: ultimate-wp-mail
menu: user
title: Frequently asked questions
---
## Why do I see an SMS warning if I only send email?

Free email works without the Helper. Continue with [email setup](install). If you previously used SMS, review the [upgrade sequence](upgrade) before replacing either plugin.

## Why are my email categories missing?

Edit an email, open **Screen Options** and enable **Email Categories**. Version 1.5.0 respects this choice for each user. Create missing terms in **Emails → Email Categories**. Check the [interest settings](interests) separately if topics are missing on the front end.

## Does a newsletter signup create a WordPress account?

The [interests form](interests) saves choices for a signed-in user. A visitor needs an account. The registration subscribe checkbox records a preference. Review your [audience and opt-outs](lists) before mailing.

## Why did a test arrive but the real message did not?

A test bypasses the original event. Check the [enabled row, target and delay](events), then match the event and user in [Diagnostics](diagnostics). Check for suppression and for a stopped cron runner before repeating a send.

## Can I turn off tracking without deleting the logs?

Yes. The two switches in **Settings → Basic** control future tracking. The separate [Logging and Log cleanup controls](logging) govern mail records.

## Can I use a template for Order Tracking?

Yes, with Order Tracking active on the same site. Save your email and select it in the status notification settings. Follow the [Order Tracking integration guide](/plugins/order-tracking/user/notifications/ultimate-wp-mail) to add order values and check notification frequency.

## What should I send to support?

Include the plugin and Helper versions, WordPress and PHP versions, the action you expected, UTC time, state and reason. For SMS, include the request ID privately. Remove credentials, addresses, phone numbers and message bodies from screenshots. Contact [Etoile support](https://www.etoilewebdesign.com/support-center/).
