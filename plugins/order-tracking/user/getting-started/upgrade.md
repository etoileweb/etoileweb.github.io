---
layout: default
slug: order-tracking
menu: user
title: Upgrade Order Tracking to 3.8.0
---
## Before you update

Back up files and the database together and confirm you can restore them. Record your versions, access settings, order count, tracking URL, status mappings and any theme overrides. Test a copy first. Keep it marked as a staging site and prevent messages to real customers.

## Update in one maintenance window

1. **Free only** — update Order Tracking through **Plugins → Installed Plugins**. You can skip the Helper.
2. **Premium, trial or Ultimate** — check which other Etoile plugins share the Helper. Update **EWD Premium Helper to 0.4.0 first**, then **Order Tracking to 3.8.0**. Keep both active. If WordPress offers no Helper update, use the [Helper installation instructions](../premium/activate) to replace the existing copy.
3. Open **Tracking → Dashboard** and review any notices. Allow database updates to finish before editing or importing. If saving is blocked, check the database error with your host before retrying.
4. Review [License status and Operating environment](../premium/activate). A saved key on a copy may need verification for that site. Never mark a test site as production to send messages.

## What changed since August 2026

- **3.5.4** added compatibility updates for WordPress 7.1 and WooCommerce 11.0.
- **3.6.0** added [starter workflows](setup), revised tracking access and links, spreadsheet validation and WooCommerce order linking. Database updates preserve historical time text and add UTC timestamps for new records. Existing duplicate records are retained. The lowest internal ID is the primary record. Review duplicates before importing, since new duplicates are rejected. Existing PayPal receipts remain, while old raw debug data is removed. Replace legacy [Zendesk requests](../settings/zendesk). Developers should review [templates and the v2 API](../../developer/).
- **3.6.1** corrected an import error. **3.6.2** tightened customer and sales rep lookups. Replace instructions that ask for a number alone.
- **3.7.0** moved paid functions into Helper 0.3.0 and tightened customer note and form checks. **3.7.1** updated Helper compatibility. The 3.7.1 and Helper 0.3.1 pair predates the new Ultimate screens. You can update to the current pair together. An incompatible or inactive Helper can pause paid functions while orders and settings remain saved.
- **3.8.0** adds [Workflow Analytics](../orders/workflow-analytics) and optional [EasyPost tracking](../orders/carrier-tracking) for Ultimate with Helper 0.4.0. Updating alone does not register shipments.

## Check the result

- Compare an old order and a new test order. Confirm status history, local time, notes and the latest tracking link. Test signed out, then with a linked customer where applicable. Recheck access after any downgrade.
- Confirm a customer or sales rep can see only their own orders. Test a small [spreadsheet](../orders/import) and compare the export. Review [WooCommerce](../woocommerce/) links and statuses before allowing live synchronization.
- Clear page caches and check theme overrides for the current form fields and shipment sections. Check scheduled tasks, notification recipients and any paused integration work. Restoring a license does not resend missed SMS messages.

## If you need to roll back

Pause writes and preserve orders received since the backup. If EasyPost is connected, [disconnect and resolve cleanup](../orders/carrier-tracking#disconnect-and-clean-up) before changing versions or removing credentials. Review rolling back Order Tracking first with support if other plugins require the newer Helper. Avoid restoring an old database over live orders or deleting license and trial records.
