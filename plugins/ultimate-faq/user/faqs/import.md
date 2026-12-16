---
layout: default
slug: ultimate-faq
menu: user
title: Import FAQs
---
**Premium** imports a CSV, XLS or XLSX spreadsheet into the FAQ library. **Imported FAQs are published.** You need access to plugin settings and permission to edit and publish FAQs. Back up the site and test a small file on staging before importing a full library.

## Prepare the file

Download the [example spreadsheet](/files/spreadsheet-templates/ufaq.xlsx) or start with an [export](export). Put the headers in the first row. Include **Question** and **Answer** exactly once each. Use plain values and one FAQ per row.

For example, put *Can I collect a gift?* under **Question**, *Bring the order confirmation.* under **Answer**, *Pickup* under **Categories** and *Gifts* under **Tags**.

## Optional columns

- **ID** — Leave blank for a new FAQ. An existing FAQ ID updates that entry if you can edit it. Remove IDs when moving between sites. An unrelated or inaccessible ID can cause a row to be skipped.
- **Categories** and **Tags** — Create terms in WordPress first. Use comma-separated names within a cell. On updates the assignments are replaced. Missing columns, blanks or unmatched names can clear previous assignments.
- **Post Date** — Optional. A valid date such as `2026-10-10` can set the post date. Omit the column if you don't intend to supply dates. The exported view count is informational.
- **Custom fields** — Match the field name in the header. Separate checkbox values with commas.

Use at most 10 MiB per file, 10,000 data rows, 100 columns and 65,535 characters per cell. Your server may impose a smaller upload limit.

## Run and check the import

1. Open **FAQs > Import**, choose your spreadsheet and select **Import FAQs**.
2. Check the imported, skipped and failed counts. If the file is rejected, check the headings, size and actual file format. Save a fresh copy from your spreadsheet program instead of renaming the extension.
3. Inspect the entries under **FAQs > All FAQs**. Check dates, categories and [manual order](order). Imported records receive an order value of 9999.
4. Correct only missing or failed rows before retrying. Repeating rows without IDs can create duplicates.
