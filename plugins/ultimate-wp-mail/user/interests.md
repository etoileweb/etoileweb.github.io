---
layout: default
slug: ultimate-wp-mail
menu: user
title: Let members choose subscription interests
---
<div markdown="1" style="overflow-wrap: anywhere">

Use the **Subscription Interests** block or shortcode to let signed-in users choose topics. For example, a studio member can request workshop announcements without selecting every news category.

## Add the block

1. Create the topics in **Posts → Categories**, **Emails → Email Categories** or, with WooCommerce, **Products → Categories**.
2. Under **Settings → Basic → Listed in Interests**, select the groups to display by default and save. For a form on individual posts, also set **Display Post Interests** to **Before** or **After** and include the relevant group.
3. Edit a page in the block editor. Insert **Subscription Interests**. Leave **Display Interests** blank to use your defaults, or enter `post_categories,uwpm_categories` to show just those two groups.
4. Publish and view the page while signed in. Tick a topic's checkbox, select **Subscribe** and reload to verify the selection. Signed-out visitors normally see a login prompt.

[![Subscription form showing Workshops selected in the Post Categories list and the Subscribe button](/img/{{ page.slug }}/subscription-interests.png)](/img/{{ page.slug }}/subscription-interests.png)

The editor shows a placeholder. Check the published page for the actual form. On sites with classic widget areas, **Email Interests Widget** is another way to show the form.

## Use the shortcode

Paste one example into a **Shortcode** block. The first uses the groups saved under **Listed in Interests**.

`[subscription-interests]`

This example shows only post categories.

`[subscription-interests display_interests="post_categories"]`

This version shows two specific post categories to signed-in members and hides the login prompt.

`[subscription-interests display_interests="post_categories" post_categories="2,3" display_login_message="no"]`

Replace `2,3` with your category IDs. These attributes apply to the shortcode.

`display_interests`<br>
One or more of `post_categories`, `uwpm_categories` and `woocommerce_categories`, separated by commas. The last group needs WooCommerce.

`post_categories`<br>
Comma-separated WordPress post category IDs.

`uwpm_categories`<br>
Comma-separated email category IDs.

`woocommerce_categories`<br>
Comma-separated product category IDs.

`display_login_message`<br>
Defaults to `yes`. Use `no` to hide the prompt. Visitors still need to sign in to save topics.

The ID attributes narrow a displayed group. They do not enable the group. If you see no topics, check your group names, category IDs and sign-in state.

## Connect topics to messages

Create a [send event](events) for **Post Published in Interest**, choose a saved template and publish a sample post in the selected category. Check [Diagnostics](diagnostics) after cron runs. For a one-off mailing, look for **Interest Lists** in the email editor. Choosing a topic alone does not create a send event.

</div>
