---
layout: default
slug: ultimate-wp-mail
menu: user
title: Manage email logs and tracking
---
## Choose what gets stored

Open **Emails → Dashboard → Settings → Logging**. WordPress messages from other plugins can appear here too when they use the WordPress mail system and report success or failure.

[![Logging settings showing the record count, retention period and Capture email bodies turned on](/img/{{ page.slug }}/logging.png)](/img/{{ page.slug }}/logging.png)

- **Maximum Number of Logged Emails** defaults to 200. **Log retention days** defaults to 90. New records are subject to both limits. Cleanup runs in batches, including a daily cron task.
- **Capture email bodies** is on unless you previously saved an opt-out. Turn it off to avoid storing message text in new logs. Earlier entries remain. Treat the log as private even when body capture is off because subjects and recipients can still identify people.
- **Notify Admin on Error** sends a failure alert. Edit **Admin Notification Subject** and **Admin Notification Email** using the listed tags. For example, `Mail failed on {date} — {status}` keeps the message body out of the subject. Review the body too, especially `{message}` and `{recipient}`. The same mail problem can prevent the alert from arriving.

Select **Save Changes**. In **Emails → All Email Logs**, compare the recipient, time, subject and result with [Diagnostics](diagnostics). Mail sent outside WordPress may be absent.

## Clean up earlier records

Automatic retention leaves historical logs from before the new policy alone. Back up any records you must keep. In **Emails → Log cleanup**, review the permanent deletion warning and confirm only when you are ready.

- **Apply retention to next batch** includes historical records when applying the age and count limits.
- **Purge next batch** deletes a batch without those retention checks.

Check the remaining entries before repeating either action. Email logs and SMS diagnostic records have separate retention rules.

## Track opens and clicks

Open **Settings → Basic** and decide separately whether to enable **Track Opens** and **Track Clicks**. Save the settings and use a test message to check **Emails → User Stats**.

[![Separate Track Opens and Track Clicks switches in Basic settings, both turned off](/img/{{ page.slug }}/tracking.png)](/img/{{ page.slug }}/tracking.png)

In 1.6.0, turning off **Track Opens** stops new open records from old tracking images too. Earlier counts remain. A blocked image can hide an open, and an automated image request can trigger one.

Turning off **Track Clicks** stops new click counts. Valid signed links can still redirect. Older unsigned links with a retained send record can ask the reader to confirm the destination. If the site's signing keys changed, an older signed link may fail. Provide a fresh link after checking the destination.
