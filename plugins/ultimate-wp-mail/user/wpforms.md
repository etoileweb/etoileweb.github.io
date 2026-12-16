---
layout: default
slug: ultimate-wp-mail
menu: user
title: Send an SMS after a WPForms submission
---
Activate WPForms and [set up Ultimate SMS](sms) first. You need a saved SMS, a supported input for the phone number and a form whose users have agreed to receive the message. Regular WPForms email notifications are configured separately.

## Example — confirm a workshop booking

1. In WPForms, edit the booking form. Add a field for a mobile number. The integration accepts a **Phone** or single-line text field. For this example add a dropdown called *Confirmation method* with *Text* and *Email* choices.
2. Open **Settings → SMS** in the form builder. In **Ultimate WP Mail SMS**, choose **Specific Field**. Choose **Enable** instead if every qualifying submission should trigger a text, or **Disable** to stop it.
3. Select your saved booking confirmation SMS and the mobile number field. For the conditional rule, select *Confirmation method* as the trigger field and enter `Text` as the accepted value.
4. Save the form. If several values qualify, enter the actual values separated by commas, for example `Text,SMS`. Avoid adding spaces unless they are part of the submitted value.
5. On a test site, verify the *Email* path first. It should not produce an SMS. Only test *Text* with permission to incur a charge and a number you control. Check the request in [Diagnostics](diagnostics).

If nothing happens, check that the form completed, the phone field was filled and the submitted value matches. After replacing a field, select its new mapping and save. If SMS settings are read-only, check [Ultimate access](sms) before changing the form. Do not resubmit an uncertain request until the service outcome is known.
