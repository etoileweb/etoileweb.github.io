---
layout: default
slug: order-tracking
menu: user
title: Workflow Analytics
---
**Ultimate · Order Tracking 3.8.0+ and EWD Premium Helper 0.4.0+:** Use this report to find orders waiting in a stage and compare them with previous visits. It runs locally on request and does not update orders or contact a carrier.

1. Open **Tracking → Workflow Analytics** with both site administration and Order Tracking management access.
2. Leave the filters blank for the full history, or enter **Exit date from** and **Exit date through**. The range includes both days in the WordPress site timezone.
3. Choose **Generate report**. Read the **As of** time before comparing runs.
4. To investigate a queue, choose an **Exact status** such as *In Service* and generate again. Follow the current order links below the table. Use **Order list page** for additional results when available.

[![Repair shop report with two orders currently In Service and three completed visits with a median of 18,000 seconds](/img/{{ page.slug }}/otp-workflow-analytics.png)](/img/{{ page.slug }}/otp-workflow-analytics.png)

## How to read the results

- **Current / open** counts orders in each saved status now, including hidden orders and internal statuses. A final status still has a count. Dates only filter visits that ended during the selected period.
- **Current median age** measures how long current orders have been in that status, using known entry times. An initial observation or import alone gives an unknown age. A location change or repeated save in the same status does not restart the clock.
- **Median completed visit** measures elapsed time between distinct recorded transitions. In the example, 18,000 seconds is five hours. Three visits lasting three, five and nine hours have a median of five hours. An order that leaves a stage and returns can contribute two completed visits to the same row.
- **Excluded visits** have insufficient or ambiguous timing. An unknown duration is different from zero. Raw names are counted separately. Reusing a name can combine unrelated work.

If a report fails because records changed, wait at least 30 seconds and run it again. The cooldown is shared across the site. If it still fails, check permissions, license status and the displayed error with support. A failed run provides no partial report.
