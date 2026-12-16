---
layout: default
slug: ultimate-product-catalog
menu: user
title: Responsive Thumbnail Layout
---
In **5.7.0**, Free and Premium users can choose how many product cards fit in each row of a **Display Product Catalog** block. The controls affect only that block’s **Thumbnail** view. Detail, List, other blocks and shortcode displays keep their own layouts.

## Set up a three-column catalog

1. Select the [Display Product Catalog block](display-catalog-block) in the editor. Choose **Thumbnail** under **Starting Layout** and make sure it is absent from **Excluded Layouts**.
2. In the **Block** sidebar, expand **Responsive thumbnail layout**. Set columns and spacing for each size. Try the example below.
3. Save and view the page. Resize the window and test again with the filtering sidebar visible.

| Space for product cards | Columns allowed | Example |
| --- | --- | --- |
| Desktop, over 1,000 px | 1–6 | 3 columns, 24 px spacing |
| Tablet, over 600 through 1,000 px | 1–4 | 2 columns, 16 px spacing |
| Phone, up to 600 px | 1–2 | 1 column, 8 px spacing |

![Responsive thumbnail layout panel with three desktop columns, two tablet columns and one phone column](/img/{{ page.slug }}/upcp-responsive-layout.png)

Each spacing control accepts **0 to 48 px** in 4 px steps. **0 px** explicitly removes the gap. Choose **Use catalog default** to clear an individual override. Existing blocks need no changes to keep their defaults.

## Why does a desktop show one column?

The browser measures the area available for cards. A sidebar, narrow theme template or enclosing column can leave 600 px or less even in a wide window. Try a full-width group, then compare with the sidebar off. Test the published page as well as the editor.

If you still see the old layout, check the plugin version, clear cached styles and compare [custom CSS](../styling/css) and [theme overrides](../../developer/) with the current templates. The Premium **Thumbnail Number of Columns** setting controls the underlying catalog style.
