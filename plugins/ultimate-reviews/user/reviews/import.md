---
layout: default
slug: ultimate-reviews
menu: user
title: Import Reviews
---
Administrators with [Premium](../premium/activate) can preview a spreadsheet or WooCommerce reviews in **Reviews > Import**. A preview estimates what will happen to up to 100 records. It creates no reviews. Check the examples before you confirm.

## Prepare a spreadsheet

Start with the [sample spreadsheet](/files/spreadsheet-templates/urp.xlsx) or a [CSV export](export). Use unique column headings. Each review needs a **Title** and **Review**.

- Optional columns include **Author**, **Email**, **Score**, **Product Name** and **Categories**. Separate category names with commas. For custom fields, use the configured field names.
- For an existing post or page, put `wordpress_post` in **Entity Type** and its ID in **Entity ID**. For a WooCommerce product use `woocommerce_product` and the product ID. Verify the IDs on the destination site. Leave both columns empty for a name-only review.
- Use valid email addresses and numeric scores within your site's range. Replace formulas with values. A cell starting with `=`, `+`, `-` or `@` can cause rejection even if it contains ordinary text.
- Upload a CSV, XLS or XLSX file of up to 10 MiB, 10,000 data rows, 100 columns and 65,535 characters per cell.

## Preview and confirm

1. Choose the file under **Spreadsheet containing reviews** and select **Preview spreadsheet**.
2. Check the column matches and the examples of rows to create, skip or reject. In the example below, row 4 exceeds the maximum score. Choose **Cancel preview**, fix the score and preview again.
3. When ready, select the **same file** again and choose **Confirm import**. Spreadsheet reviews are created with published status. Check the content before confirming.
4. Read the counts for imported, skipped, invalid and failed rows. Each confirmation processes up to 250 rows. If prompted to continue, select the same file and confirm again. If the preview expires, preview the original file again.

![Preview of three spreadsheet reviews with two valid rows and one score outside the configured range](/img/{{ page.slug }}/urp-import-preview.png)

Check the [reviews list](./) after each run. An edited file can start a new import. If some rows succeeded, prepare only the missing rows for a separate correction file. Importing a spreadsheet does not establish a verified purchase.

## Recover an interrupted spreadsheet import

Return to **Reviews > Import** using the same administrator account. Inspect the identified row and any linked review before choosing a recovery action.

- If the correct review exists, select **Keep the verified review and advance** when offered.
- If you have checked the reviews list and no partial review exists, permit a retry. Resume with the original file and settings.
- If you cannot continue, read the acknowledgement before choosing **Abandon this import run**. Existing reviews stay in place. The site blocks a new import of that identical file, including for other administrators.

## Import from WooCommerce

1. With WooCommerce active, optionally set the [AI title preference](../review-intelligence/import-titles) before importing.
2. Select **Preview WooCommerce reviews**. Check the sample, including the products and replies. The sample size does not tell you the total number of reviews.
3. Select **Confirm import**. Approved reviews are imported as published and unapproved reviews as drafts. Check the results for skipped, unresolved and failed records.
4. The importer skips reviews and replies it can match to existing records. For an uncertain older match, compare the linked WooCommerce comment with reviews for that product before adding anything manually. Resolve the parent review first if a reply was skipped.

Running the importer again does not remove existing duplicates. To show imported reviews on product pages, [enable the WooCommerce integration](../woocommerce/enable).
