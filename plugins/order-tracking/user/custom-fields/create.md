---
layout: default
slug: order-tracking
menu: user
title: Create and Edit Custom Fields
---
**Premium or Ultimate.** Open **Tracking → Custom Fields** and choose **+ Add Field**. For a repair shop, enter **Repair type** as the name and `repair-type` as a unique slug. Use the name in [spreadsheets](../orders/import) and `[repair-type]` in [emails](../notifications/email).

[![Repair type text field for orders with the Front-End Display option selected](/img/{{ page.slug }}/otp-custom-fields-tab.png)](/img/{{ page.slug }}/otp-custom-fields-tab.png)

1. Choose a **Type**. Use Text or Textarea for written responses, Dropdown or Radio for a single choice and Checkbox for multiple choices. For a list, enter comma-separated **Input Values** such as `Audio,Video,Other`.
2. Choose **Applicable to** for orders, customers or sales reps. Select **Required** for mandatory form input, **Admin Display?** for an admin column or **Front-End Display?** for information suitable for visitors.
3. For a connected store, choose a **WooCommerce Equivalent** if you want to copy an available order value. Review any billing or contact details before displaying them.
4. Select **Update Fields** and [check the result](orders). File and Image fields are unavailable on customer submission forms.
