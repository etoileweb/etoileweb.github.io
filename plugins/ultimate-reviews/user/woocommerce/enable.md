---
layout: default
slug: ultimate-reviews
menu: user
title: Enable and Set Up WooCommerce Reviews 
---
Activate WooCommerce and [Ultimate Reviews Premium](../premium/activate). Go to **Reviews > Settings > WooCommerce**.

![WooCommerce Settings with Replace WooCommerce Reviews at the top and product rating options below](/img/{{ page.slug }}/urp-store-settings.png)

Enable **Replace WooCommerce Reviews** and save. Open a product page as a visitor and check the **Reviews** tab. You should see the Ultimate Reviews list and submission form for that product.

If your store already has native reviews, [preview and import them](../reviews/import). Replacing the tab alone does not copy reviews. To generate titles for new imports, [save your AI title preference](../review-intelligence/import-titles) first.

You can choose to display the submit review form above the reviews by enabling the **Submit Review on Top** option.

To restrict a separate [submission form](../blocks-shortcodes/submit-review-block) to store products, set **Product Name Input Type** to **Dropdown** in **Reviews > Settings > Basic**. Then enable **Only Review WooCommerce Products** under WooCommerce.

- **WooCommerce Review Types** sets the order. Choose the default, most recent, top rated or most voted reviews. For votes, enable **Review Karma** in Premium settings.
- **Match WooCommerce Categories** assigns the product's categories, overriding the reviewer's choice.
- **Display Related Reviews** can fill a short list with reviews from products in the same categories. Set it to **0** to keep the list specific to this product.

## Find reviews for a product

In **Products > All Products**, open the product in the classic editor. In the **Ultimate Reviews** box, choose **View product reviews**. The [filtered reviews list](../reviews/) uses the product ID, so another product with the same name stays separate.

![Ultimate Reviews box in the WooCommerce product editor with the View product reviews button](/img/{{ page.slug }}/urp-product-shortcut.png)

If an older review is missing, search **Legacy name (unlinked)** in the reviews list. [Edit the review](../reviews/create) to link it only after you have checked which product the customer meant.

## Ratings and Stars

If you enable the **Override Product Page Ratings** option, it will replace the overall rating/score on the product page with one calculated from the reviews in our plugin. This affects both the numerical score and the displayed star rating. 

*It's important to note, however, that, for the stars, your theme must support the WooCommerce rating stars to begin with. Our plugin does not create or add the star graphic itself. It replaces the calculated score used by the star graphic. If your theme doesn't already display the star graphic with WooCommerce's built-in reviews, it will not display it with our reviews.*

![Screenshot of front-end WooCommerce product page](/img/{{ page.slug }}/urp-woocommerce-4.png)

The WooCommerce integration also comes with the ability to send reminders to people who have purchased any/certain products to ask them to review the product(s). You can find more info about this [here](reminders).

