---
layout: default
slug: order-tracking
menu: user
title: Carrier Tracking with EasyPost
---
**Ultimate · Order Tracking 3.8.0+ and EWD Premium Helper 0.4.0+:** Add carrier progress to a selected parcel on an existing order. The carrier section is separate from your business status. It does not change stock, payment, fulfillment or order status. For a shipment link alone, see [native WooCommerce shipments](../woocommerce/shipments).

## Before connecting

Use your own dedicated EasyPost account or integration context. Confirm that your account supports the carrier and region you need. Confirm tracking availability, charges for registrations, refreshes and cleanup, limits and data terms with EasyPost. Your plugin subscription does not pay EasyPost fees. The plugin sends the chosen carrier and tracking number using your API credential. EasyPost sends signed events to your site.

Ask your site administrator to check scheduled WordPress tasks and public HTTPS access to the callback without a query string. Under [Operating environment](../premium/activate), outbound operations require **Production**, even with EasyPost Test credentials. WordPress local, staging or development detection keeps these operations paused. You may see only the information below on a local site.

[![Carrier Tracking overview on a local site with separate billing, retention and cleanup guidance](/img/{{ page.slug }}/otp-carrier-settings.png)](/img/{{ page.slug }}/otp-carrier-settings.png)

## Connect and check the webhook

1. Have the server administrator configure the constants `EWDPH_OTP_EASYPOST_API_KEY`, `EWDPH_OTP_EASYPOST_WEBHOOK_SECRET` and `EWDPH_OTP_EASYPOST_KEY_MODE` in private server configuration. The mode must match the credentials, either `test` or `production`. Keep secrets out of WordPress fields and support messages.
2. Open **Tracking → Carrier Tracking**. Enter the **EasyPost account ID** and choose the matching **Mode**. Test mode accepts only [EasyPost’s synthetic USPS tracking codes](https://docs.easypost.com/docs/trackers). Before using real parcels, verify the account, fees and signed delivery with the provider. Production mode also requires the operator to set `EWDPH_OTP_EASYPOST_LIVE_VERIFIED` to boolean `true` after verification.
3. Set positive **Daily requests from this site** and **Monthly registrations from this site** limits. Both start at zero. Daily and monthly counts follow UTC. The daily limit includes refresh and cleanup calls. Uncertain requests count. Neither cap limits other clients or cancels plan charges. Review the consent box and choose **Save connection**.
4. In EasyPost, create a webhook for the exact URL shown under **Connection**, with the same mode and signing secret. Paste the **EasyPost webhook ID** back into WordPress and choose **Save webhook ID**.

## Link one shipment

Under **Link one shipment**, enter the internal Order Tracking record ID. Find the numeric `order_id` in the Edit link under **Tracking → Orders**. This differs from the customer-facing order number. For a standalone order, enter the EasyPost carrier code and shipment tracking number. Leave the Woo fulfillment field empty.

For a linked WooCommerce order, supply the exact eligible native fulfillment ID and matching tracking number. The provider saved in WooCommerce must match the EasyPost carrier code, ignoring capitalization. The plugin cannot infer an alias from a display name.

Confirm the possible charge and choose **Queue shipment** once. Check **Recent parcel jobs**. Each order can have up to 50 parcels queued, being registered or active at once. A queued job has yet to run. WordPress schedules the worker every minute and the retention check daily. Actual timing depends on WP-Cron. For example, a repair shop can link the return shipment while leaving its own status at *Ready / Complete*. After processing, authorized visitors can see the latest saved carrier state, up to 20 recent events per parcel and a delivery estimate when provided. Compare **Last carrier event** with **Last received by this site** to distinguish scan time from receipt time. Test results are labelled as simulated data. Page views use saved data. A 48-hour freshness warning concerns the last update, not a delivery deadline.

## Missing updates or uncertain registration

Check the license, mode, credentials, task scheduler, quota and webhook delivery first. Use **Queue refresh** for an active parcel if needed. A temporary WooCommerce read failure can defer a refresh. If registration is uncertain or a tracker may be shared, check it directly in the matching EasyPost account and mode before taking further action. Repeating registration can incur charges.

## Disconnect and clean up

Use **Unlink** for stale parcels. Before moving sites, rotating credentials, removing the Helper or rolling back, choose **Disconnect EasyPost** and allow cleanup to run. Check the provider dashboard for pending trackers and the webhook. Remove only records known to belong to this integration. Reconnecting does not replay old shipments.

If **Manual cleanup required** appears, automatic retries have stopped. Verify the tracker ID in EasyPost, resolve or rule out outstanding work, then confirm and choose **Mark checked**. Lost access, credentials or connectivity can require manual cleanup. Check plan cancellation separately.

Local event details are kept for up to 90 days from the earlier of first recorded delivery or disconnection. Delete an order or complete an approved privacy erasure to remove event details earlier. A minimal cleanup reference may remain. An undelivered connected parcel has no delivery-based deadline. EasyPost applies its own retention terms.
