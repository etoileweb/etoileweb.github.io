---
layout: default
slug: order-tracking
menu: user
title: Activate Premium or Ultimate
---
## Install the Helper

1. Keep the [Order Tracking plugin](../getting-started/install) active. Check **Plugins → Installed Plugins** for an existing shared Helper before adding one.
2. For Order Tracking 3.8.0, use version 0.4.0 of [EWD Premium Helper](https://etoilewebdesign.com/downloads/ewd-premium-helper.zip). The Helper needs WordPress 6.0 or later and PHP 7.4 or later. Verify the version offered before installing.
3. In **Plugins → Add New Plugin → Upload Plugin**, choose the ZIP and select **Install Now**. Activate it. For an existing installation, [review the upgrade sequence](../getting-started/upgrade) before replacing the installed copy.

## Verify a key

Open **Tracking → Dashboard → License status → View license details and actions**. Under **Premium or Ultimate license**, enter your key in **Replacement license key** and select **Validate and replace**. The Helper sends the product identifier, key, site address and verification request to Etoile Web Design. Check **Current access**, the license type and the reason shown.

[![Replacement license key field with Validate and replace, Check saved key and Delete saved key actions](/img/{{ page.slug }}/otp-license-actions.png)](/img/{{ page.slug }}/otp-license-actions.png)

Use **Check saved key** to retry verification for the existing site. **Delete saved key** removes the saved credential. Only use **Additional lifetime Premium license (optional)** if you own a separate Premium lifetime key and want Premium access when Ultimate ends. It does not extend Ultimate.

## Operating environment

Select the environment that matches the site and choose **Save environment**. On a live site, **Production** allows eligible outbound operations such as SMS, WooCommerce write-back and carrier requests. Detected local, development and staging sites keep production operations paused. Changing the selection does not replay missed work.

[![Local operating environment selector and Download redacted support record button](/img/{{ page.slug }}/otp-environment.png)](/img/{{ page.slug }}/otp-environment.png)

## When access changes

- **Active using recent verification** means a recent successful check is still valid. Checks normally run daily. Temporary failures can retry after an hour. Cached access lasts at most seven days after successful verification, subject to earlier expiry or rejection. Check the displayed deadline and WordPress scheduled tasks.
- **Legacy validation period** or **Trial active** uses the original deadline. Reinstalling does not restart it. Lifetime Premium access is separate from support and update coverage. Ultimate access depends on its subscription expiry.
- If verification fails after a move, check the site address, plugin versions and license allowance. Use **Download redacted support record** and [contact support](../support/contact) if needed. Never send your key.
- An inactive or incompatible Helper or loss of paid access can remove paid forms and integrations. Saved orders and settings remain. The saved **Require Login** setting can still restrict orders even when its paid control is unavailable. Verify the public page and [access rules](../settings/access) before continuing.
