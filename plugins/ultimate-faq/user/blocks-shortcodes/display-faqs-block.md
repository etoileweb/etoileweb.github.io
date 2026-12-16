---
layout: default
slug: ultimate-faq
menu: user
title: Display FAQs Block
---
Use **Display FAQs** in Free or Premium to show a changing list of FAQs or choose individual questions for one page.

## Show a list

1. Edit a page, open the block inserter and search for **Display FAQs**.
2. Select the block. In the Block sidebar, leave **Number of FAQs** at `-1` to show all matches or enter a smaller number.
3. Under **Categories to Include**, use **Find a category** to choose an existing topic. To omit a category, enter its slug in **Exclude Category**, for example `returns`. In 2.8.0 the sidebar mentions IDs, but this field matches slugs. Separate multiple slugs with commas.
4. Choose whether to group by category and use the FAQ or category accordion. **Default (from settings)** follows the site settings. Save the page and preview it.

For example, choose Delivery on your shipping page. New matching FAQs can then appear without editing the page. To start with an entire layout, try a [block pattern](patterns).

## Reuse a question

Save a new page as a draft once and wait for the save to finish. Open the management area below the preview using **Create a new FAQ**. Under **Find an existing FAQ by title**, enter 2 to 200 characters. Browse with **Previous FAQs** and **Next FAQs**, then choose **Use existing FAQ** next to a published question.

![A title search for track finds a published FAQ and offers Use existing FAQ](/img/{{ page.slug }}/ufaq-block-reuse.png)

An explicit selection takes priority over the category list. **Edit FAQ** opens the shared entry. Changes to its answer affect every place that uses it. Save and reload the page to refresh its preview. With Premium, use **Up** and **Down** to arrange selected questions within this block.

## Create a question

**Create FAQ publishes a reusable FAQ immediately, even on a draft page.** To keep the question private while writing it, [create it in the FAQ editor](../faqs/create) and save it as a draft instead.

1. In the management area, enter a **Question** and **Answer**.
2. Choose up to 50 existing **FAQ Categories** if your role permits it. The categories belong to the shared FAQ. To make a new category, use [FAQ Categories](../faqs/categories).
3. Select **Create FAQ** once. If category assignment fails, choose **Retry category assignment** or **Edit FAQ**. The question already exists.
4. Save the page to keep its block selection. Check the public result.

![New pickup question with an answer, the Pickup category selected and the Create FAQ button](/img/{{ page.slug }}/ufaq-block-create.png)

## Remove or trash a question

- Use **Remove** to take an existing FAQ out of this selection. If you just created an FAQ in this block and remove it before saving, the plugin can discard that unused FAQ to Trash. Check the notice and **FAQs > All FAQs**. An empty selection can show the full filtered list again.
- **Move FAQ to Trash** affects the shared FAQ. Confirm only if it should disappear from other displays too. This action requires deletion permission and WordPress Trash support. To recover a trashed FAQ, restore it in **All FAQs > Trash** and recheck the page.
