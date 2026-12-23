---
layout: default
slug: ultimate-faq
menu: developer
plugin_title: Ultimate FAQ
title: Ultimate FAQ Developer Documentation
---
For site setup, see the [User Guide](../user/). Test customizations on staging against the same plugin pair as production.

## Templates

Find the current template. For a standard FAQ answer, start with `wp-content/plugins/ultimate-faqs/ewd-ufaq-templates/faq-answer.php`. Some Premium templates, including ratings and submission forms, now ship in `ewd-premium-helper/templates/ufaq/ewd-ufaq-templates/`.
1. Create `ewd-ufaq-templates` in the active child theme. Copy only the templates you need, keeping their filenames. The plugin checks the active theme and then the parent theme before the bundled templates.
2. For example, to label an answer, add `<strong>Answer</strong>` inside the answer wrapper before the existing PHP output. Keep the current filtering, wrapper classes, attributes and hooks.
3. Check the result in a list, in search and on a narrow screen. Compare overrides with both packages after updates. To diagnose a difference, temporarily remove the override on staging and retest.

An individual FAQ permalink uses the theme's single post layout. In a classic theme, use `single-ufaq.php` for a post-type-specific template. For a block theme, check the single template in the Site Editor.

## Answer notifications

Since 2.4.14, <code style="overflow-wrap:anywhere;max-width:100%;box-sizing:border-box">ewd_ufaq_user_question_answered_message_body</code> receives the HTML message followed by the FAQ object. Since 2.8.0, the Helper's submission notification handler supplies `$faq->question` and `$faq->answer`. Register for two arguments to read them. Existing callbacks that accept only the message can keep doing so.

```php
add_filter(
    'ewd_ufaq_user_question_answered_message_body',
    function ( $message, $faq ) {
        if ( empty( $faq->question ) ) {
            return $message;
        }

        return '<h2>' . esc_html( $faq->question ) . '</h2>' . $message;
    },
    10,
    2
);
```

The example adds a heading to the existing message. It does not enable email delivery. Check **FAQs > Settings > Premium > Email Submitter on FAQ Answer** and test with a controlled mailbox.

## Free search

For a page-load form, <code style="overflow-wrap:anywhere;max-width:100%;box-sizing:border-box">ewd_ufaq_basic_search_rendered</code> fires after a non-empty submitted search. Its arguments are the form identity, term, count on this page, display arguments and returned post IDs. The <code style="overflow-wrap:anywhere;max-width:100%;box-sizing:border-box">ewd_ufaq_basic_search_output</code> filter receives the HTML, identity, arguments, term and count. These hooks belong to the Free renderer. Test [Premium live search](../user/search/) separately. Avoid writing visitor search text into logs.

## Premium files after an upgrade

The Helper supplies Premium display templates, scripts and styles, WooCommerce and WPForms integrations, and spreadsheet and PDF support. Check custom code for references to files formerly bundled with Ultimate FAQs. The Helper uses `assets/ufaq/` and `templates/ufaq/ewd-ufaq-templates/`. Avoid loading its internal classes or vendor libraries directly.

Use the active theme for template overrides. Test with the Helper active and inactive. The Free search form must remain usable when live search is unavailable. See [updating both plugins](../user/getting-started/upgrade).
