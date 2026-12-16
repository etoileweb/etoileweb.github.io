---
layout: default
slug: ultimate-product-catalog
menu: user
title: Import Products
---
**Premium** requires an active, compatible [EWD Premium Helper](../premium/activate) and permission to edit the affected products and catalogs. Use Helper 0.4.0 with Catalog 5.7.0. Test on staging first. New products are published, and saving them can also affect linked WooCommerce products.

## Prepare the spreadsheet

Start with this [two-product CSV example](/files/spreadsheet-templates/upcp-example.csv) or an [export from your site](export). For the example, create Ceramics first and [add that category to a catalog](../catalogs/add-products). Use a single sheet with the exact headings in row 1. Save as CSV, XLS or XLSX. Use values only.

- **Name** is required. Rows without a product name are skipped.
- **ID** targets an existing editable catalog product on this site. Leave it empty for new products. IDs from another site may refer to different products.
- **Description**, **Slug**, **Price** and **Sale Price** describe the product. Use nonnegative prices without currency symbols. Since 5.5.1, examples include `1,250.50` and `12,50`. Quote fields containing commas in CSV. For WooCommerce sync, use plain decimals such as `1250.50` without thousands separators.
- **Category**, **Sub-Category** and **Tags** take names. Separate multiple names with commas. Create sub-categories first. To allow new top-level categories, enable **Settings > Premium > Create Categories on Import**.
- **Catalogue ID** adds the product to an editable catalog. Use the spelling shown here and the ID from **Product Catalog > Catalogs**.
- Use full, accessible HTTP or HTTPS URLs for **Image** and **Link**. For extra media and custom fields, follow the headings in an export. Custom field headers must match existing field names.

**Before updating products**, back up the database and keep a copy of the original file. Include descriptions you want to keep. An omitted description can clear existing text, display defaults to on, and importing can affect ordering. Check the saved results before proceeding with a large batch.

## Import and check results

1. Go to **Product Catalog > Products** and select **Import**.
2. Under **Spreadsheet Containing Products**, select the file, then choose **Import Products** once.
3. Read the created, updated, skipped and failed counts. Record any rejected row numbers. Check products, prices, images and catalog membership on the site. The example should add Tide Mug and Sand Bowl on its first import.

## Recover an interrupted import

Completed changes are kept. If the upload stops, wait for any active import to finish and restore [Premium access](../premium/license-status) if needed. Retry the **identical file**. The importer uses the file contents and row number to recognize products it created.

Editing, reordering or resaving the file changes that match. For corrections, import just the rejected rows or supply the correct product IDs for existing records. A name alone does not prevent duplicates.

## If a file is refused

- Stay within 10,000 data rows, 100 columns and 10 MiB, or the lower site upload limit. Large amounts of formatting, compressed data or shared text may exceed workbook limits sooner.
- Remove formulas and cells beginning with `=`, `+`, `-` or `@` after leading whitespace, even if the value is intended as text.
- Reopen a damaged file in the original application and save a clean copy in the correct format. Renaming the extension does not convert it. For failures after some rows were saved, reconcile IDs first.
- Check **Name**, editable IDs and URLs. If the reader cannot load, check Helper, temporary storage and conflicts with other spreadsheet plugins.
