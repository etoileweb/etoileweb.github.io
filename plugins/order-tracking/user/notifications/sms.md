---
layout: default
slug: order-tracking
menu: user
title: SMS Notifications
---
**Ultimate only.** Check your [license and Production setting](../premium/activate), SMS allowance and charges before sending. Having a phone field on an order does not confirm delivery or available credit.

## Create SMS Notifications

1. Open **Tracking → Settings → Notifications → SMS Options**. Enter the **Ultimate Plan Purchase Email** and choose **Country Code** for local numbers. For international numbers include the country prefix. Set **Admin Phone Number** if you intend to receive administrative texts.
2. Under **SMS Messages**, add a name and message. Keep it short, for example *Repair* `[order-number]` *is now* `[order-status]`. Use only [placeholders](email) that are appropriate for the recipient. Save changes.
3. [Assign the notification](notifications) and check the order or rep phone number. Review the frequency before updating multiple orders.

[![SMS settings for purchase email, country code and administrator phone number](/img/{{ page.slug }}/otp-sms-options.png)](/img/{{ page.slug }}/otp-sms-options.png)

## Order-Specific Information

Sending a text passes the phone number, expanded message, purchase email, country code, product and version information and license credential to the Etoile SMS service. The service checks access and credits. A failed or paused message is not automatically replayed. Check provider status and the intended recipient before sending again.
