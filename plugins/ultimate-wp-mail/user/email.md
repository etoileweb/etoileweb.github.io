---
layout: default
slug: ultimate-wp-mail
menu: user
title: Create and test an email
---
## Build a reusable message

1. Open **Emails → Add New Email**. Enter a title such as *Welcome to Willow Workshop*. The title supplies the email subject.
2. Under **Build Email**, select a starting design such as **Newsletter** or choose a column layout to start with an empty section. Selecting a design loads sample content.
3. Edit the sections and replace the sample text, images and links. For a welcome email, include one next step, such as a link to your [subscription interests page](interests).
4. Adjust alignment, width, backgrounds and borders in **Styling Options**. Select **Save**. Reopen the message from **Emails → All Emails** to confirm the saved design before using it in an event.

[![Build Email with column layouts and six starting designs, including Newsletter and Thank You](/img/{{ page.slug }}/builder.png)](/img/{{ page.slug }}/builder.png)

## Test before choosing an audience

Use **Send Test Email** in the **Send Email** panel. Check the address before confirming. Review the subject, sender, links and layout in a mailbox you control. If the test fails, check [SMTP and Diagnostics](diagnostics).

[![Send Email panel with Send Now, individual user, user list, all users and test controls](/img/{{ page.slug }}/send-email.png)](/img/{{ page.slug }}/send-email.png)

For a real send, choose **Send Now** or **Send Later** and enter the requested date and time. Then use the button for the intended audience.

- **Email User** sends to the selected registered user.
- **Email User List** uses the [saved list](lists) you select.
- **Email All Users** addresses the whole user population, subject to the plugin's recipient checks. Avoid this button when testing.

Scheduled messages depend on WordPress cron. Check [Diagnostics](diagnostics) before submitting the same send again. A test email checks the mail route. To test automatic delivery, [trigger an event](events) with a sample account.
