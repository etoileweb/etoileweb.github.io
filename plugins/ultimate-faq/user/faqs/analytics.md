---
layout: default
slug: ultimate-faq
menu: user
title: FAQ analytics and privacy
---
Use **Premium** analytics to see which searches return no answers. An administrator must enable collection. You can review the results and write FAQs without configuring an AI service.

## Turn on local analytics

1. Go to **FAQs > Settings > Premium > Governed Analytics**.
2. Turn on **Enable FAQ Analytics**. Choose **Analytics Retention** of 7, 30, 60 or 90 days. The default is 30 days.
3. Save the settings. On a page with [FAQ search](../search/), try a fictional question that has no matches, such as *gift wrap*.
4. Open **FAQs > Content Gaps**. Look for the query and its language. Allow up to 15 minutes for cached results to refresh. A successful search will not create a gap.

![FAQ Analytics enabled with a 30-day retention period in Premium settings](/img/{{ page.slug }}/ufaq-analytics.png)

## What is stored

The site stores daily counts for searches, searches without results, FAQ opens and helpfulness responses. It also keeps normalized search text and variants. Search text can contain personal details. Tell visitors what you collect and avoid asking for sensitive information in a search box. The analytics records exclude raw IP addresses and browser user-agent strings.

Ordinary view counts are separate. Review **Save Search Terms** separately if you previously used search logging. Enabling analytics alone does not request AI drafts. Review the [data sent for AI drafts](content-gaps) before you turn on automatic generation.

## Stop collection or clear history

Turn off collection and save to stop new records. Existing data ages out according to the retention period. To remove it sooner, open **FAQs > Analytics Privacy**, choose **Clear governed analytics** and confirm.

This permanently removes retained analytics and legacy search logs. It preserves FAQ content and records of suppressed topics. Reload the screen to check progress if deletion continues in the background. Administrators can use this screen even without the Helper. If you leave collection enabled, new searches can appear again.
