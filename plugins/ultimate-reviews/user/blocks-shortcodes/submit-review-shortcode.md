---
layout: default
slug: ultimate-reviews
menu: user
title: submit-review Shortcode
---
You can add a submit review form to a page using the following shortcode:

`[submit-review]`

To use this shortcode on the page edit screen, just click the + button and add a new shortcode block to the page. Then write or paste in the above shortcode.

![Gif of adding the shortcode](/img/{{ page.slug }}/urp-add-submit-review-shortcode.gif)

## Link the form to an item

Use the same pair of attributes on the [review list](ultimate-reviews-shortcode). Replace 42 with the published post or page ID. Use `woocommerce_product` and the product ID for a WooCommerce product.

`[submit-review entity_type="wordpress_post" entity_id="42"]`

The link follows the item if its title changes. For name-based reviews, use `product_name` instead.

## Attributes

The submit-review shortcode takes the following attributes:

`redirect_page` The URL of a thank-you page on your site.

`product_name` Specify the name of the product you want the review submission to be for. Without a name or target, visitors can choose an item subject to your settings.

`submit_review_toggle` Setting this to "Yes" will hide the form and display a link that, when clicked, will reveal the form.

`success_message` The message to display after the form is submitted (if not using the redirect_page attribute).

`draft_message` The message to display after the form is submitted if admin approval is required (if not using the redirect_page attribute).

`review_form_title` The title of the form.

`review_instructions` The instruction text displayed below the form title.

`submit_text` The text of the submit button.

Example:

`[submit-review redirect_page="https://www.my-site.com/page/" submit_review_toggle="Yes" product_name="Bicycle" review_form_title="Submit a Review" review_instructions="Please use this form to submit a review" submit_text="Submit"]`
