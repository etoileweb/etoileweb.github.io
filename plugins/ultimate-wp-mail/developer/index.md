---
layout: default
slug: ultimate-wp-mail
menu: developer
title: Ultimate WP Mail Developer Guide
---
<div markdown="1" style="overflow-wrap: anywhere">

## Override the subscription form

1. Copy only the required files from the plugin's `ewd-uwpm-templates/` directory to an `ewd-uwpm-templates/` directory in your active child theme. Keep the filenames.
2. Start with `subscription-interests.php` for the wrapper, `subscription-interest-login.php` for the signed-out prompt or `subscription-interest-selections.php` for the form. The individual post, email and WooCommerce category templates render their own controls.
3. Preserve the existing input classes, hidden category values, escaping and submit button. Test the [block and shortcode](../user/interests) signed out and signed in. Save one topic, reload and verify that the selection persists.

The view checks the active stylesheet directory, parent theme and then plugin templates. Compare overrides after updates. Remove the child-theme copy on staging to test the bundled version.

## Filters

`ewd_uwpm_template_directories`<br>
Ordered list of directories with trailing slashes, followed by the view.

`ewd_uwpm_tracking_form_shortcode_atts`<br>
Default attribute array for the interests shortcode, before supplied attributes are applied.

`ewd_uwpm_customer_form_classes`<br>
Class list and interests view.

`ewd_uwpm_subscription_interests_output`<br>
Rendered HTML and interests view.

`ewd_uwpm_content_pre_substitutions` and `ewd_uwpm_content_post_substitutions`<br>
Email content and message parameters before and after substitutions.

`ewd_uwpm_headers`<br>
Mail headers and message parameters.

Return the same type you receive. For example, add this filter in a site plugin to apply a styling class without duplicating a template.

<pre style="white-space: pre-wrap"><code>add_filter( 'ewd_uwpm_customer_form_classes', function ( $classes ) {
    $classes[] = 'workshop-topics';
    return $classes;
} );</code></pre>

## Pending SMS handover

Use this procedure with the [upgrade guide](../user/upgrade) for a site with pending SMS retries. Arrange a maintenance window with the host. Keep the original site, database and service history together.

1. Update the Helper first. Stage the new Ultimate WP Mail files **outside the active plugin directory**. Stop new SMS triggers and all competing cron runners, including external host jobs. Wait for active workers and requests to settle.
2. From the correct WordPress installation, run the staged tool with WP-CLI as an authorized site manager. Replace the example account and path. The final argument confirms that you have already stopped competing runners.

   <code style="white-space: normal">wp --user=manager eval-file /staging/ultimate-wp-mail/includes/tools/prepare-sms-handover.php cron-quiesced</code>

3. Require confirmation that SMS is paused and retries captured. A busy worker or preservation error means stop, investigate and prepare again. If a pause is already in effect, **Capture pending retries** refreshes the capture. An earlier capture cannot authorize a failed new attempt.
4. Keep cron stopped through the replacement. Check both plugin versions, Ultimate access, saved settings, original request IDs and [SMS retry recovery](../user/diagnostics#sms-retry-recovery). Verify Free email independently.
5. Use **Resume prepared SMS handover** after successful checks, then restore the intended cron runners and triggers once. If resume is refused, leave the pause in place and resolve the reported problem. Never force a replay by editing queue data or restoring stale service history.

For integrations, keep email code independent of the Helper. SMS authoring, workers and WPForms callbacks now belong to the Helper. Check access before offering paid actions. A stored template or previous license level alone does not establish current access.

</div>
