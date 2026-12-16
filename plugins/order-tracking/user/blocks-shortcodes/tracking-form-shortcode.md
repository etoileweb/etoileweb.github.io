---
layout: default
slug: order-tracking
menu: user
title: tracking-form Shortcode
---
**Free.** Add `[tracking-form]` to the [results page](../orders/add-tracking-form-to-page). To change the title and button for one page, use this example.

`[tracking-form order_form_title="Track a repair" submit_text="Check status"]`

## Attributes

- `order_form_title` and `order_instructions` set the heading and prompt.
- `order_field_text` and `email_field_text` label the number and email inputs. The email label does not turn on [verification](../settings/access).
- `submit_text` labels the lookup button. `notes_submit` labels the separate customer notes button when editing is allowed.
- `show_orders="yes"` replaces the input with a list of order numbers. Only use this when all numbers may be visible. Omit the attribute for the standard form.

For a search field on a different page use [Order Number Search](order-number-search).
