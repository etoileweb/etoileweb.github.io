---
layout: default
slug: ultimate-wp-mail
menu: user
title: Install Ultimate WP Mail and choose a sender
---
## Install the Free plugin

Ultimate WP Mail 1.6.0 requires WordPress 5.0 or later and PHP 7.4 or later. The optional EWD Premium Helper 0.4.0 requires WordPress 6.0 or later and PHP 7.4 or later.

1. In WordPress, open **Plugins → Add New Plugin** and search for **Ultimate WP Mail**. Choose [Ultimate WP Mail](https://wordpress.org/plugins/ultimate-wp-mail/) by Rustaurius, install it and select **Activate**.
2. On the welcome screen, choose **Go to Settings**. To return later, open **Emails → Dashboard** and select the **Settings** tab. This is the **Settings** tab used throughout this guide.
3. Under **Basic**, enter **Email "From" Name** and **Email "From" Email Address**. Use a sender your mail provider allows. Blank fields use the site's defaults.
4. Review [unsubscribe options](lists) and [message storage](logging) before you start sending. Select **Save Changes**.

A notice about an unavailable SMS module does not prevent email setup. If you bought Ultimate, follow [Set up Ultimate SMS](sms). If you're replacing an older version, start with the [upgrade guide](upgrade).

## Choose how WordPress sends mail

If your host or another plugin already routes WordPress mail, leave **Enable SMTP** off unless you intend to change that setup. Ultimate WP Mail's SMTP settings can affect other WordPress messages, including password resets and store receipts.

1. Open **Settings → SMTP** and turn on **Enable SMTP**.
2. Copy the **SMTP Host**, **Encryption** and **SMTP Port** from your provider's instructions. Leave automatic TLS available unless your provider advises otherwise.
3. If your provider requires **Authentication**, supply **SMTP Username** and **SMTP Password**. Use **Force From Email** only if the username is the email address you want to use as the sender.
4. Save and [send a test email](email). Check the receiving inbox and test another WordPress message on a staging site. If messages stop, review the transport settings and [check the logs](diagnostics) before sending again.

Your provider sets its own sending limits and charges. Keep credentials out of support messages and screenshots.
