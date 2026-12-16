---
layout: default
slug: order-tracking
menu: user
title: Import Orders
---
**Premium or Ultimate.** Back up and start with a small file. Use the [example workbook](/files/spreadsheet-templates/otp.xlsx) for the column layout or [export current data](export). Replace sample rows and match your site's statuses.

## Prepare the file

Use CSV, XLS or XLSX with headings in row one. Use plain values in place of spreadsheet formulas. Keep **Number** as text to preserve leading zeros. Each order needs a distinct nonblank number. An existing number selects an update. A new number creates an order.

For a site with a *Received* status, save this as a CSV file.

    Number,Name,Order Status,Display
    MW-2050,Speaker repair,Received,Yes

Optional headings include **Location**, **Notes Public**, **Notes Private**, **Email**, **Phone Number**, **Customer ID** and **Sales Rep ID**. Use **Yes** or **No** for **Display** (also accepted as **Show in Admin Table**). Use internal IDs for associations. Export headings **Customer** and **Sales Rep** are accepted aliases. Custom field headings use their names. **Order Status Updated (Read-Only)** can stay in an exported sheet but cannot set the history timestamp.

## Import and verify

1. Go to **Tracking → Import**. Under **Orders**, choose the file and select **Import Orders**.
2. Compare rows read, created, updated and failed with your expectations. Open the record in [Orders](./) and check its status and assignments before importing more.
3. For unknown or duplicate headers, check spelling, case and aliases. Correct missing or repeated numbers before retrying. Review successful changes first.

[![Separate spreadsheet inputs and import buttons for orders, customers and sales reps](/img/{{ page.slug }}/otp-import.png)](/img/{{ page.slug }}/otp-import.png)

Use the separate **Customers** or **Sales Reps** section for those records. Start with the matching export. Include **Number**. Existing internal IDs select records for update. New records receive local IDs. Import related records first and verify their IDs before assigning orders on another site.
