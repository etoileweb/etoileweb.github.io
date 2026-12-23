---
layout: default
slug: ultimate-product-catalog
menu: developer
plugin_title: Ultimate Product Catalog
title: Ultimate Product Catalog Developer Documentation
---
For site configuration, see the [User Guide](../user/). For template changes, keep overrides in a child theme so plugin updates leave your changes intact.

## Templates

1. On staging, locate `ewd-upcp-templates` in your active Ultimate Product Catalog installation. The standard plugin directory is `wp-content/plugins/ultimate-product-catalogue/`.
2. Copy only the templates you need into `ewd-upcp-templates` under your child theme. Keep the exact filenames. The default lookup order is child theme, parent theme, then plugin. The `ewd_upcp_template_directories` filter can change this order.
3. For example, copy `catalog-category-header.php`. Inside `.ewd-upcp-catalog-category-label`, add the following snippet before the escaped term name. Replace the text domain with your child theme’s domain.

~~~php
<?php
esc_html_e(
    'Category',
    'my-child-theme'
);
?> —
~~~

View a catalog that contains categories. Check that the label precedes each category name. Compare with the original by temporarily moving the override out of the lookup directory on staging.

## After an update

Compare overrides against the matching files in the installed release. Port custom changes into fresh copies when wrappers, attributes or visibility checks change. Preserve escaping, public product checks and conditional prices and checkout controls. Avoid embedding paid implementation files from Helper.

Starting in 5.7.0 the Display Product Catalog block passes responsive settings separately from shortcode attributes. Preserve the card container and thumbnail classes used by the bundled CSS. Test [all three width ranges](../user/block-shortcodes/responsive-layout), multiple instances, sidebar filtering, AJAX refreshes and both visible and hidden prices.

## Yoast and custom templates

Place the catalog in page content where possible. The integration can recognize published synced patterns and a routed product rendered in the selected block template before `wp_head()`. The scan is limited to 64 distinct synced references. A classic PHP template that first outputs a catalog after the head cannot change metadata already sent to the browser.

Compare a public product’s query and pretty URLs with an unrelated page, then check the title, description and canonical. Also check a missing product and [catalog-only indexing rules](../user/settings/showcase).
