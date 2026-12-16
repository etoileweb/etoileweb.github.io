---
layout: default
slug: ultimate-wp-mail
menu: user
title: Troubleshoot a missing notification
---
Start at **Emails → Diagnostics**. Match the event, template, user ID and channel to your test. **Created** and **Due** use UTC. Compare the attempts and reason with the time you expected it to run.

[![Diagnostics showing a queued user_registers email with zero attempts](/img/{{ page.slug }}/diagnostics.png)](/img/{{ page.slug }}/diagnostics.png)

| State | What to do |
| --- | --- |
| `queued` | Work is waiting. Check the due time, WordPress cron and whether your host permits background requests back to the site. |
| `attempting` or `retry_wait` | An attempt is active or another attempt is scheduled. Wait and recheck before intervening. |
| `accepted` | WordPress or the SMS service accepted the request. Check the inbox, mail provider or service report for actual delivery. |
| `suppressed` | Check the user's unsubscribe preference and the intended target. Respect an opt-out. |
| `failed` or `attention_required` | Read **Reason**. Check the sender, template, queue and applicable license or service. Confirm what happened before retrying. |
| `unknown` | The outcome is uncertain. Save the request details immediately and check with the provider before resending. |

## No matching event

Check that you saved an enabled [send event](events) with the correct target and a published template. A successful test email does not run the registration rule. Register a new test user. For [store events](woocommerce), verify the order, customer account, product filter and timing.

## Email was accepted but never arrived

Find the recipient and subject under **Emails → All Email Logs**. Check spam, sender restrictions and your provider's delivery report. If you see `wp_mail_failed`, check the [SMTP host, port, encryption and account](install). Test one address after the change. Avoid repeating an entire list send if only some addresses failed.

## SMS retry recovery

1. Record the **SMS request ID**, UTC time, state and reason. Share the minimum necessary details privately with [support](https://www.etoilewebdesign.com/support-center/). Omit license keys, message text and customer phone numbers.
2. Compare the original request with the service record and credit history. Unresolved `unknown` rows can age out of local Diagnostics after the default 90-day retention period. Disappearance does not settle the outcome.
3. Restore [Ultimate access](sms) if required. For a retained, eligible request under **SMS retry recovery**, confirm the service history only after you know a retry is safe. **Manually retry original SMS** keeps the original request ID.
4. Recheck the result. If the original request is accepted, unidentified, conflicting or still uncertain, stop and ask support to reconcile it. A fresh send could duplicate a message or incur another charge.
