---
layout: default
slug: ultimate-faq
menu: user
plugin_title: Ultimate FAQ
title: Activate Premium Version
---
Keep **Ultimate FAQs** installed and active. For version 2.8.0, use **EWD Premium Helper 0.4.0**. If the Helper is already installed for another Étoile plugin, [check its version](../getting-started/upgrade) before adding another copy.

## Install the Helper

1. Download the [EWD Premium Helper ZIP](https://etoilewebdesign.com/downloads/ewd-premium-helper.zip).
2. In WordPress go to **Plugins > Add Plugin > Upload Plugin**. Select the ZIP, choose **Install Now**, then **Activate Plugin**.
3. Open **FAQs > Dashboard**. Enter your Ultimate FAQs product key in **Enter Product Key Here** and select **Unlock Premium**. To try Premium without a purchased key, use the [trial option](trial) if offered.
4. Open **Premium license status > View license details and recovery options** for this site and confirm that the feature you need is available under **FAQs > Settings**.

![Empty product key field beside Unlock Premium on the FAQs dashboard](/img/{{ page.slug }}/ufaq-activation.png)

Activation and validation send your product identifier, key and site URL to Étoile Web Design. Keep the key private. Each product needs its own authorization.

## If access is missing

- **No key field or incompatible versions** — Check both plugins are active. Finish both updates and reload the dashboard. If a key is already saved, look for **Recheck license**.
- **Invalid or unauthorized** — Check the key belongs to Ultimate FAQs and that the site's URL is authorized, especially after a move. Correct the issue and recheck. A confirmed denial can stop paid access immediately.
- **Cached or temporary access** — The Helper normally refreshes validation daily. If communication fails, a matching successful validation can provide cached access for up to seven days from that success. Check the displayed end time, including any separate recovery period. Restore connectivity and use **Recheck license**.
- **Only one language fails** — Update both plugins. TranslatePress language prefixes and WPML language changes on the same site should not require separate keys. Check the site's configured URL before changing anything.

If you still need help, [contact support](../support/contact) with both versions, the site address and the status message. Leave the product key out of screenshots.

## Recover access after an outage

The Helper normally checks again after an hour if it cannot reach the licensing service. A site upgrading from an older paid installation may show a separate **Legacy transition ends** date while validation completes. Eligible transition access lasts up to seven days. Support subscription status is separate from the site license.

Administrators can open **Tools > EWDPH license recovery** to check the recovery deadline. Automatic recovery needs prior paid access and 18 qualifying communication failures over at least 18 hours. Each new qualifying series can renew temporary access for seven days. If checks stop, the current deadline applies.

If support provides an offline activation code for the saved product, key and site, keep the original key saved. Enter the code on the recovery screen and choose **Apply offline code**. This requires PHP Sodium. The code expires and cannot override a confirmed license rejection. Keep recovery information private.
