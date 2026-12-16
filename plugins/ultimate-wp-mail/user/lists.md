---
layout: default
slug: ultimate-wp-mail
menu: user
title: Create a list and manage unsubscribe choices
---
## Save a group of WordPress users

1. Go to **Emails → Lists**. Select **+ ADD**, then click **New List** in the new row.
2. Name the list, for example *Workshop team*. Use **Search users** to find an account. Select the checkbox beside it and choose **Add Users**. Check the names under **Current Users**. Select **More users** for additional results when available.
3. To take someone off this list, select them under **Current Users** and choose **Remove Users**.
4. Select **Save** in the editor, then **Update Email Lists** on the main screen. Reload and check **Number of Users**. If another administrator changed the list, reload their version before reapplying your edits.

[![Workshop team list editor with a selected account added to Current Users and Save at the bottom right](/img/{{ page.slug }}/list.png)](/img/{{ page.slug }}/list.png)

Open a [saved email](email), choose the list in **Send Email** and use **Email User List**. Start with one test member. The list count is a membership count. Some members may be excluded at send time.

## Respect recipient choices

Under **Settings → Basic**, review the following before sending.

- **Add Subscribe Checkbox** records a preference at registration and on profiles. Checking this setting does not limit all sends to users who opted in. Build your audience from people who agreed to receive the message.
- **Add Unsubscribe Checkbox** gives users a way to opt out on registration and profile forms. The plugin checks unsubscribe status for ordinary user notifications.
- **Add Unsubscribe Link** adds an unsubscribe link to messages. Set **Unsubscribe Redirect URL** if you want to direct users to a confirmation page. Test the link with a sample account and confirm its preference before sending another notification.

An older unsubscribe link may send a new confirmation link to the registered address. Open the latest message to finish the change.

Use **Settings → Labelling** for the subscribe, unsubscribe and interest form text. [Topic choices](interests) let users narrow their interests. Removing a user from one list does not unsubscribe them from other notifications.

## Can I import a spreadsheet?

Version 1.6.0 has no built-in CSV list import or export screen. Use existing WordPress accounts in **Lists**. If you move a site, preserve user IDs, subscription preferences and list data together. Check a sample of memberships and opt-outs before turning events back on.
