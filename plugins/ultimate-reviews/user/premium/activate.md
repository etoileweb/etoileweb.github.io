---
layout: default
slug: ultimate-reviews
menu: user
title: Activate Premium Version
---
Keep Ultimate Reviews installed and active. If you already have Premium, follow the [update instructions](updating) before replacing a key.

1. [Download EWD Premium Helper](https://etoilewebdesign.com/downloads/ewd-premium-helper.zip).
2. In WordPress go to **Plugins > Add Plugin > Upload Plugin**. Select the ZIP file, choose **Install Now**, then activate the Helper.
3. Open **Reviews > Dashboard**, enter your Ultimate Reviews key and select **Unlock Premium**. Validation sends the key, site address and product information to the licensing service.
4. Expand **Premium license status**. Check **Runtime status**, **Compatibility** and **Last saved-key check**.

![Empty product key field beside Unlock Premium on the Reviews dashboard](/img/{{ page.slug }}/urp-unlock-premium.png)

## Check your license

![Premium license status showing a valid lifetime license, compatible plugins, unknown support coverage and the Recheck license button](/img/{{ page.slug }}/urp-license-status.png)

In this example the lifetime license is valid. Expired or unknown **Support & Updates** coverage does not end a valid lifetime license.

## If Premium is unavailable

- **The versions are incompatible.** [Update both plugins](updating) and check that both are active.
- **The site cannot reach the licensing service.** Check the site's connection, then choose **Recheck license**. Checks normally run daily and retry after an hour if the service is unavailable. Previously validated access can continue for up to seven days from the last success. Check **Cached access ends** for your site.
- **The service rejected the saved key.** Premium access can stop immediately. Check the licensed site address and key. Reviews and saved settings remain in place.
- **You have a new key.** Enter it in **Replacement key** and choose **Validate and replace**. An unsuccessful replacement leaves your existing key in place.

If you need [support](../support/contact), include the plugin versions and status message. Keep your full key private.
