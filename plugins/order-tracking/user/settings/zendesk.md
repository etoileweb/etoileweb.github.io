---
layout: default
slug: order-tracking
menu: user
title: Zendesk Settings
---
**Premium or Ultimate.** A signed Zendesk webhook creates or updates a tracking order for a ticket. You need a Zendesk account with webhook access and a site authorized for [Production](../premium/activate). Review any provider charges and decide which ticket details can appear on a tracking page.

## <a id="linking-your-zendesk-account"></a>Replace the old integration

1. Create the [order statuses](../orders/statuses) you need. In **Tracking → Settings → Zendesk**, enable **Zendesk Integration**. Copy the REST address displayed for this site, normally `/wp-json/order-tracking-zendesk/v1/webhook`.
2. Configure the Zendesk webhook to send signed JSON by **POST** to that HTTPS address for the ticket events you choose. Replace the old query-string integration. **Legacy Zendesk API Key** is unused.
3. Enter the webhook's **Zendesk Signing Secret** in WordPress. Under **Zendesk Status Mappings**, choose **+ ADD** for each incoming value. For example, map `open` to *Assessment* and `solved` to *Ready / Complete*. Save changes.

[![Zendesk signing secret field and Add control for mapping Zendesk statuses to existing order statuses](/img/{{ page.slug }}/otp-zendesk-1.png)](/img/{{ page.slug }}/otp-zendesk-1.png)

## Check the event body

**The sample shown in Helper 0.4.0 omits a required field.** Supply `event_timestamp` from the actual ticket event. This example illustrates the data after substitution. Replace every sample value dynamically.

`{"ticket_id": 2041, "title": "Turntable repair", "status": "open", "event_timestamp": "2026-12-10T14:30:00Z"}`

Include `requester_email` only if needed. Zendesk must also supply its webhook invocation ID, signature and signature timestamp headers. The signature timestamp is separate from the ticket event time. The plugin accepts a parseable date or Unix time in seconds or milliseconds for the event.

Use a fictional ticket to verify creation and a later mapped update on the same ticket ID. If a request fails, check for missing fields, mismatched signing settings, a clock difference over five minutes or an unmapped status. After an interruption, compare the current ticket and order before resuming. Earlier events may require manual reconciliation.
