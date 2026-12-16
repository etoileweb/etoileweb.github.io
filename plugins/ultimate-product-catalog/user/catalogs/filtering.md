---
layout: default
slug: ultimate-product-catalog
menu: user
title: Filtering and Searching a Catalog
---
Use the same published page visitors will open. The filters reflect products in that catalog.

1. Enable **Sidebar** on the [Display Product Catalog block](../block-shortcodes/display-catalog-block) or use `[product-catalog id="11" sidebar="Yes"]` with your catalog ID.
2. Under **Product Catalog > Settings > Basic**, select the **Product Search** fields. Try **Name** first. Enable **Search without Accents** if a search for *rose* should also find *rosé*.
3. Choose **Sub-Category Style** and **Tag Logic**. Enable **'Clear All' Option** to give visitors a reset control. **Hide Empty Filtering Options** removes choices with no matching products.
4. Save and test a category, then add a search term. For example, select Ceramics and search for Mug. Clear the search and check that other ceramics return.

![Catalog sidebar with Product Search, price range and Ceramics selected, showing three matching products](/img/{{ page.slug }}/upcp-category-filter.png)

On small screens, tap **Filters** if the sidebar is collapsed. Under [Premium settings](../settings/premium), you can keep the sidebar open on mobile, choose **Product Sorting**, set **Products per Page** and choose pagination or infinite scroll. Rating sorting also needs Ultimate Reviews. [Custom field filters](../custom-fields/filters) require Premium.

## If results look wrong

- Clear the filters and open the original page without search parameters. Check the shortcode for preset categories or price limits. Check product publication, display status and [catalog membership](add-products).
- If the price range is missing, check **Disable Price Filtering** and [Hide Prices Across UPCP](../settings/showcase).
- A failed update can leave earlier results on screen. Retry the filter or reload the page. If the problem repeats, note the page, device, selected filters and exact message for [support](../support/contact).
