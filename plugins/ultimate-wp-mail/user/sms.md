---
layout: default
slug: ultimate-wp-mail
menu: user
title: Set up Ultimate SMS
---
SMS requires an active Ultimate license for this site, EWD Premium Helper and service credits. A general Premium trial does not unlock SMS. Free email remains available without the Helper.

## Install and activate

1. Keep Ultimate WP Mail active. For an existing SMS site, start with the [paired upgrade](upgrade). On a new site, check **Plugins → Installed Plugins** for a shared Helper before adding a copy.
2. Use [EWD Premium Helper](https://etoilewebdesign.com/downloads/ewd-premium-helper.zip) **0.4.0** for Ultimate WP Mail **1.6.0**. Verify the downloaded version. Older releases may satisfy the SMS module’s 0.3.0 minimum, but the 1.6.0 release calls for 0.4.0. The Helper requires WordPress 6.0 or later and PHP 7.4 or later. Use **Plugins → Add New Plugin → Upload Plugin**, choose the ZIP, install and activate it.
3. Open **Emails → Dashboard**. Enter the product key in **Enter Product Key Here** and select **Unlock Ultimate**. License verification sends the product, operation, key and site URL to Etoile. Confirm the license is active for this site before sending.

[![Empty product key field and Unlock Ultimate button on the Emails dashboard](/img/{{ page.slug }}/activation.png)](/img/{{ page.slug }}/activation.png)

## Configure sending

1. Open **Settings → Send Events → Contact Information**. Set **Ultimate Plan Purchase Email** to the address used for the plan. For alerts targeting staff, enter **Admin SMS Phone Number**.
2. Select **Country Code** for the destination and save. The choice affects dialing and pricing. A blank country treats local ten-digit numbers as North American. An international number without a country selection needs an unambiguous rate.
3. Open **Emails → All SMS Messages** and add a new SMS. Give it a recognizable title, enter the text under **Message Content** and save. Review the full message and recipient before you authorize any send, including **Send Test SMS**.
4. To send to one account, verify its profile **Phone Number**. If blank, the plugin can use a WooCommerce billing phone and then a shipping phone. Choose **Send Now** or **Send Later**, select the user and use **SMS User**. For a group, confirm the audience and credit cost before using **SMS User List**.
5. For automation, select the saved SMS in [Send Events](events) or configure [WPForms](wpforms). Look up the outcome under [Diagnostics](diagnostics). Acceptance by the service does not guarantee delivery to the handset.

## Costs and information sent

Check the applicable rates and credit balance before enabling an event. An SMS request sends the license key, purchase email, destination phone number, optional country code, message body and request ID to Etoile Web Design's SMS service over HTTPS by default. Review the [service terms](https://www.etoilewebdesign.com/plugin-terms-and-conditions/) and describe this processing in your site's privacy notice. Use numbers whose owners have agreed to the messages.

## License checks and recovery

Expand **Ultimate license status** on the dashboard for a saved license. Check the site, last verification and expiry. Choose **Recheck license** after correcting a connection problem. Allow a minute between manual requests. To change an invalid key, use **Replacement key → Validate and replace**.

- Verification normally refreshes daily. During a service outage the plugin schedules hourly retries. Previously verified access can continue for up to seven days, ending earlier at a known expiry.
- Eligible older Ultimate sites awaiting their first verification have a separate one-time seven-day transition once both updated plugins are present. Reinstalling or rechecking does not restart it.
- The SMS credit expiry date is the Ultimate license expiry date. A zero balance alone does not expire the license, but sending needs credits.
- When access expires or cannot be confirmed beyond the allowance, paid settings and saved SMS become read-only and SMS pauses. Restore the compatible pair and license, then [check blocked and uncertain requests](diagnostics#sms-retry-recovery) individually.
