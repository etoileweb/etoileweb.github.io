---
layout: default
slug: ultimate-product-catalog
menu: user
title: Export Products
---
With **Premium** and [Helper](../premium/activate) active, use an account allowed to edit products.

1. Open **Product Catalog > Products** and choose **Export**.
2. In **Export Products**, choose **File format** and select **Export**. Save the downloaded `products_export` file.
3. Compare its rows with the published products on your site. Check a price, description, image, category and custom field before editing the file.

The export covers **published products** across the site. It includes IDs, names, slugs, descriptions, prices, image and link fields, categories, tags, custom field columns and slots for additional images and video URLs. Back up your database and uploads separately. The file does not recreate your settings, catalog structure or media library.

## Choose a format

- **CSV** suits plain text and larger sheets. Check delimiters and preserve product IDs when opening the file.
- **XLS** is the older workbook format.
- **XLSX** is available from 5.6.0 and requires PHP ZIP support. It is checked against import restrictions before download.

## Limits and recovery

All formats allow up to 10,000 products and 100 columns. XLS and XLSX allow at most 100,000 cells **including headings**, 32,767 bytes of text per cell and 16 MiB of text in total. CSV allows 65,535 bytes per cell and 64 MiB of text. Switching to CSV can help with a workbook limit, but the overall row and column limits still apply.

If even a small XLSX file fails, ask your host to check the PHP memory limit. The workbook check sets aside 64 MiB in addition to memory already in use. A 64 MiB limit leaves no room for the check. Try CSV or ask your host about increasing the limit.

For other XLSX errors, check ZIP support, upload size, repeated or highly varied text and [formula-like values](import#if-a-file-is-refused). If all formats fail, check [license status](../premium/license-status), permissions and temporary storage. Correct the cause before retrying. Review the [import precautions](import) before using an export to update products.
