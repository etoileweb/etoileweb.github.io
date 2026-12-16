---
layout: default
slug: ultimate-faq
menu: user
title: Updating Ultimate FAQs
---
If you use Premium, plan to update **Ultimate FAQs 2.8.0 and EWD Premium Helper 0.4.0 together**. Free works on its own. Both plugins require WordPress 6.0 or later and PHP 7.4 or later. [AI drafts from search activity](../faqs/content-gaps) have additional requirements.

## Before you update

1. Back up the database, plugins, uploads and any theme overrides. Keep copies of both previous plugin versions so you can restore the site if necessary.
2. Test the update on a staging copy first. Record the order of a few FAQs, a filtered page and any product selections. Check which other Étoile plugins share the Helper.
3. If you use Premium, have both updates ready. Use **Dashboard > Updates** or **Plugins > Installed Plugins**. If updating manually, replace the plugin files with the complete release package. Avoid copying new files over an old directory.

## Check the updated site

- Keep Ultimate FAQs active. For Premium, install both updates in the same maintenance window before editing settings. If one plugin updates first and Premium controls disappear, complete the other update and reload. Check the versions under **Plugins** and the license status under **FAQs > Dashboard**. If WordPress reports an incompatible pair, [check the Helper and license](../premium/activate). A successful license check alone cannot supply missing plugin files.
- If you see an obsolete files notice, ask your host to replace the entire Ultimate FAQs plugin directory from a clean release ZIP and clear the PHP opcode cache if needed. Keep uploads and [theme overrides](/plugins/ultimate-faq/developer/).
- Clear page caches. Visit an FAQ page while signed out, expand a question and run a search. Check a translated page, a product, custom fields and submission forms if you use them. Compare the results with your staging notes.
- If Premium is unavailable, the plugin keeps existing FAQs, field data and settings. Paid controls and output may disappear and search can revert to page reloads. Restore access before recreating content. Check the saved configuration again afterwards.

## Changes since August 2026

- **2.4.14** added FAQ details to the [answer notification filter](/plugins/ultimate-faq/developer/#answer-notifications).
- **2.5.0** added [block editing](../blocks-shortcodes/display-faqs-block), [Free search](../search/) and optional [Premium analytics](../faqs/analytics). Analytics and automatic drafting start off. Review consent before using AI Assist.
- **2.6.0** added categories and a separate Trash action in the editor. Check [spreadsheet imports](../faqs/import), license status and retained settings when upgrading an older site.
- **2.7.0** moved more Premium features into the Helper. The release called for Helper 0.3.1. **2.7.1** adjusted compatibility. Check [manual category order](../faqs/order), product selections and TranslatePress language URLs.
- **2.8.0** pairs with Helper 0.4.0. Try the [page patterns](../blocks-shortcodes/patterns), [translated search](../search/multilingual) and [saved product preview](../woocommerce/preview). On WPML sites, check Premium access in a second language.

## If you need to roll back

Stop editing content and take a fresh backup first. Restore the previous matching plugin versions and their corresponding database and files together on staging. Check other products that use the shared Helper before restoring production. Restoring an older database can lose newer orders, questions and settings. Ask your host for help preserving changes made since the backup.
