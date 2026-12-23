---
layout: default
slug: ultimate-product-catalog
menu: user
title: Frequently Asked Questions
---
Quick answers to your most common questions. Anything missing? [Let us know](https://www.etoilewebdesign.com/support-center/).

## <a name="shortcode"></a>Is there a shortcode to display the catalog?

Use `[product-catalog id="11"]` with your own catalog ID. See [catalog shortcode examples](block-shortcodes/product-catalog-shortcode).

## <a name="block"></a>Is there a Gutenberg block to display the catalog?

Search for [Display Product Catalog](block-shortcodes/display-catalog-block) in the block inserter. Use [responsive thumbnail settings](block-shortcodes/responsive-layout) to change columns and spacing.

## <a name="starting-layout"></a>Can I change the default layout of the catalog?

Choose **Starting Layout** in the [block](block-shortcodes/display-catalog-block) or set `starting_layout` in the [shortcode](block-shortcodes/product-catalog-shortcode). Choose Thumbnail, Detail or List.

## <a name="excluded-layouts"></a>Can I remove layouts from the catalog?

Enter the layouts in **Excluded Layouts** in the [block](block-shortcodes/display-catalog-block) or use `excluded_layouts` in the [shortcode](block-shortcodes/product-catalog-shortcode). Leave the starting layout available.

## <a name="sidebar"></a>Can I remove the sidebar from my catalog page?

Set **Sidebar** to **No** in the [block](block-shortcodes/display-catalog-block) or use `sidebar="No"` in the [shortcode](block-shortcodes/product-catalog-shortcode). This hides the [sidebar filters](catalogs/filtering).

## <a name="sort-order"></a>How do I sort the order of the products in my catalog?

[Reorder catalog items](catalogs/order) on the catalog edit screen. To [sort categories and their products](products/categories#order-of-categories-and-products-in-a-category), open **Categories**.

## <a name="translate"></a>Can I translate my products and catalogs?

Enable translation of both product and catalog content. [Check translations](labelling/translating) in each language.

## <a name="wpml"></a>Is this compatible with WPML?

Configure WPML to translate the [catalog post types and taxonomies](seo/post-types#post-type-slugs). Check the selected catalog ID and links on each translated page. Test the combination on staging before updating a multilingual site.

## <a name="custom-fields"></a>Can I add extra fields to my products?

With Premium, [create custom fields](custom-fields/create) and use them for [filtering](custom-fields/filters).

## <a name="custom-fields-not-displaying"></a>My custom fields are not displaying

Check [Premium access](premium/license-status), the assigned value and [field display options](custom-fields/products). For the Additional Information tab, check **Settings > Basic > Extra Elements > Custom Fields** and the selected product page layout.

## <a name="trial"></a> Do you offer a free trial of the premium version?

See [the seven-day trial](premium/trial). When it ends, Premium features become unavailable. Saved settings and product data are retained.

## <a name="premium-update"></a>Why are Premium tools missing after an update?

Check [the update sequence](getting-started/updating) and [license status](premium/license-status). Make sure EWD Premium Helper is updated. Check [transfer permissions](products/import) and [WooCommerce status](woocommerce/faq) before retrying work.

## <a name="product-link"></a>Why does a product link show the catalog?

Check that the product is published, available to visitors and still uses that slug. Open it from the current catalog and update old links. See [product URLs](seo/).

## <a name="support"></a> How do I contact support?

[Choose a support channel](support/contact) and include your plugin versions and steps to reproduce the problem.

{% include faq/refund.md %}
