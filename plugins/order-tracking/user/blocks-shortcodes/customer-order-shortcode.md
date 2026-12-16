---
layout: default
slug: order-tracking
menu: user
title: customer-order Shortcode
---
**Premium or Ultimate.** Use `[customer-order]` for [new submissions](../customers/customer-order-form). For a repair request use this example.

`[customer-order customer_name_field_text="Item to repair" submit_text="Send request"]`

## Attributes

- `customer_name_field_text` labels the **order name** input. `customer_email_field_text` and `customer_notes_field_text` label email and notes.
- `submit_text` changes the button.
- `location` supplies the starting location. Use an existing [location](../orders/locations).
- `success_redirect_page` supplies a URL to visit after a successful submission. Leave it out to display the confirmation and order number here.
