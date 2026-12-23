---
layout: default
slug: ultimate-product-catalog
menu: user
title: product-catalog Shortcode
---
In **Product Catalog > Catalogs**, copy the shortcode next to your catalog. Paste it into a **Shortcode** block. Replace 11 in the examples with the **Catalog ID**, which differs from the page ID and product IDs.

`[product-catalog id="11" starting_layout="Thumbnail" sidebar="Yes"]`

The older spelling `[product-catalogue id="11"]` works too. Use straight quotes. To set columns and gaps for each screen size, use the [Display Product Catalog block](responsive-layout).

## Layout

- `id` selects the catalog.
- `starting_layout` accepts `Thumbnail`, `Detail` or `List`. Use `excluded_layouts` to hide other layouts, separated by commas without spaces.
- `sidebar` accepts `Yes` or `No`. Set it to `Yes` for [filter controls](../catalogs/filtering).
- To open with categories, use **Settings > Basic > Catalog Overview Mode**. In 5.7.0+, `overview_mode="Full"` in a shortcode can be ignored on first load. Test the published page.

For a list without a layout switcher or sidebar, use

`[product-catalog id="11" starting_layout="List" excluded_layouts="Thumbnail,Detail" sidebar="No"]`

## Start with a selection

- `category`, `subcategory` and `tags` accept term IDs. Open the term in **Categories** or **Tags** and read its numeric ID in the edit URL. Use `subcategory` without a hyphen.
- `prod_name` starts a text search. `min_price` and `max_price` set price bounds when prices are visible.
- `orderby` accepts `name`, `price`, `rating` or `date`. Use `order` with `ASC` or `DESC`. Ratings depend on review data.
- With Premium custom fields, `custom_fields="4=Blue"` uses the field ID and value. Replace both with real data.

For example, to start with category 2 and sort by name, use

`[product-catalog id="11" category="2" orderby="name" order="ASC"]`

## Pagination and comparison

Use positive values for `products_per_page` and `current_page`. For example, `[product-catalog id="11" products_per_page="2" current_page="2"]` opens the second page of a six-product catalog with two items per page. [Premium settings](../settings/premium) also let you configure pagination controls and infinite scroll.

For Premium comparison, `omit_fields` accepts a comma-separated list of `image`, `price`, `categories`, `subcategories` and `tags`. For example, `omit_fields="price,tags"` hides those fields in the comparison.
