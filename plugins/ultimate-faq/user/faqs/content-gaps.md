---
layout: default
slug: ultimate-faq
menu: user
title: Turn unanswered searches into FAQs
---
Open **FAQs > Content Gaps** after enabling [Premium analytics](analytics). Use **Query**, **Locale**, **No results** and **Share** to decide whether visitors need a new answer or a clearer existing one.

![One unanswered search for gift wrap with Create manual draft and Suppress actions](/img/{{ page.slug }}/ufaq-gaps.png)

## Write an answer yourself

Choose **Create manual draft** beside a query. The query becomes the draft title. Rewrite it as a question, add an answer and category, then publish when ready. For example, turn *gift wrap* into *Can you wrap a gift before shipping?* Use **View FAQ** to edit an existing linked response.

An AI candidate needs **at least three** no-result searches and **more than 1%** of all retained no-result searches. Three out of 100 qualifies. Three out of 300 is exactly 1% and does not. You can still write a manual draft below the threshold.

## Set up optional AI drafts

You need an administrator account, current Premium access, WordPress 7.0 or later and a provider that supports text generation through the WordPress AI Client.

1. Configure a supported provider under WordPress **Settings > Connectors**. Check the provider's terms, usage limits and charges. Budget for provider usage separately from the plugin license.
2. Open **FAQs > Settings > Premium > Content Gap AI Drafts**. Review **Use Associated Display Context** and **Use Published FAQs as Sources**. Both are enabled by default. You can also supply up to ten comma-separated **Selected Public Post/Page IDs** and **Administrator Source Notes**.
3. Leave **Automatic AI Draft Generation** off to decide case by case. Save the settings, return to **Content Gaps** and choose **Generate AI draft** for an eligible question.
4. To allow background requests, turn on **Automatic AI Draft Generation** and save. WordPress schedules daily processing, with a limit of five automatic attempts per UTC day. Failed attempts can count towards the limit.

![Content Gap AI Drafts settings with automatic requests off, source switches, public page IDs and administrator notes](/img/{{ page.slug }}/ufaq-gap-settings.png)

The configured provider receives the normalized search, variants, locale and selected source context through WordPress. This can include public excerpts, titles, links and your notes. Remove confidential details before use. Automatic processing can send this information without prompting you for each request.

## Review, suppress or retry

Generated FAQs are **drafts**. Open **AI draft review** in the FAQ editor. Verify facts, language, source material and any limitations before you publish. Check the provider's response against your actual policy, especially when source text was shortened.

- **Suppress** excludes a gap from automatic generation. **Unsuppress** makes it available again. **Generate once (keep suppressed)** requires confirmation and leaves suppression in place.
- Rejecting an AI draft permanently deletes that draft and suppresses automatic regeneration for the gap. Use ordinary editing if you want to keep the draft.
- If generation is unavailable, check the provider, Premium status, eligibility and any linked response. A missing provider still allows manual review. For delayed automatic work, check WordPress scheduled events. After Premium access resumes, the schedule restarts without replaying missed runs.
