---
layout: default
slug: order-tracking
menu: user
title: Frequently Asked Questions
---
## <a name="shortcode"></a>Is there a shortcode to display the tracking form?

Use [`[tracking-form]`](blocks-shortcodes/tracking-form-shortcode). For a compact input that sends a visitor to the results page, use [Order Number Search](blocks-shortcodes/order-number-search).

## <a name="block"></a>Is there a Gutenberg block to display the tracking form?

Yes. Insert [Tracking Form](blocks-shortcodes/tracking-form-block) and leave **Show Orders?** off for a single lookup.

## <a name="google-map"></a>How do I add a map to the tracking page?

With Premium, configure [locations, coordinates and a Google Maps API key](orders/locations). For carrier events, see [EasyPost](orders/carrier-tracking).

## <a name="sales-reps"></a>Can sales reps manage and create their own orders?

Yes. [Link a rep to a WordPress user](sales-reps/wordpress-user) with Premium. Test the rep's assigned orders using that account.

## <a name="customer"></a>Can a customer see their orders without entering a number?

[Link their WordPress account](customers/wordpress-user) and publish the Customer Form. A manual lookup requires verification even on a public tracking site.

## <a name="wpml"></a>Is this compatible with WPML?

Use [translation tools](labelling/translating) for localized strings. Check your own status names and template content separately.

## <a name="custom-fields"></a>Can I add extra fields?

Premium adds [custom fields](custom-fields/). File and image fields are unavailable on the customer order form.

## <a name="trial"></a>Do you offer a free trial?

Eligible sites can [try Premium for seven days](premium/trial). Ultimate features require a separate subscription.

## Why can a visitor see an order but not change a note?

Public tracking is read-only. Review [note permissions](settings/access) and test with an authorized account or the current private link in email mode.

## Why did a paid form or menu disappear?

Check [plugin versions and license status](premium/activate). If Settings is missing even for the administrator, record your active plugins and versions and [contact support](support/contact). Avoid reinstalling to reset a trial.

## <a name="support"></a>How do I contact support?

See [support options](support/contact).

{% include faq/refund.md %}
