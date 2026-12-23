---
layout: default
slug: ultimate-faq
menu: user
title: Search translated FAQs
---
For live search in a visitor's language, use at least **Ultimate FAQs 2.8.0 with EWD Premium Helper 0.4.0**, active Premium access and one supported translation plugin. This feature searches existing translations. It does not create translations or require an AI provider.

The steps below were checked separately with Polylang 3.9.2 and TranslatePress 3.3.8 on WordPress 7.2. These are tested examples. Check your own combination on staging.

## Prepare your translations

- **Polylang** — Enable translation for the FAQ post type (`ufaq`). Publish and link the translated FAQs. Translate the FAQ categories and tags used as filters and associate them with their equivalents in the other language.
- **TranslatePress** — Save translations of both the questions and the answers. Use stored translations with machine translation switched off for non-default-language search. The local search integration cannot provide those results when TranslatePress machine translation is enabled.

Use one of these integrations at a time. The plugin does not support running both together. **WPML** users can [translate FAQ posts](../labelling/translating). The WPML license fix keeps the same site's Premium access consistent across language URLs. It does not add the Polylang or TranslatePress search integration to WPML.

## Check each language

1. [Add a search form](add-to-page) and turn on **FAQ Auto Complete Titles** in **FAQs > Settings > Premium** if you want suggestions.
2. Open the translated page as a visitor. Search for a word that appears only in a translated answer. For example, search for *livraison* in a French delivery answer.
3. Type at least three letters of a translated question and check that suggestions and the selected result use the intended language.
4. Repeat with a category filter and in the default language. Check that links open the expected translation.

If results are missing, verify that translations are saved and public. Check the selected language, translated categories and any page cache. See [search troubleshooting](faq) before changing license settings.

## Examples and missing translations

With Polylang, a search for *livraison* found the question *Quand vais-je recevoir ma commande ?* because the word appeared in the French answer. Typing *commande* suggested translated question titles. If a selected FAQ has no linked translation, it can be absent from that language's results.

![French answer containing livraison returned for a question whose title does not contain the term](/img/{{ page.slug }}/ufaq-french.png)

With TranslatePress, start with an English FAQ titled *Return counter*. Save the Dutch question *Loket voor retouren* and the answer *Uw retourtermijn is dertig dagen.* On the Dutch page, try *Loket* for a title suggestion and *retourtermijn* for an answer-only match. Where a translation is missing, a search for the original wording can still return the original question and answer.
