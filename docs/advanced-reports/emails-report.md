---
title: "Emails Report"
description: "Track FluentCRM email marketing performance with the Emails Report — monitor sent, delivered, opened, clicked, and bounced metrics, performance charts, and recent campaign engagement in one dashboard."
slug: "emails-report"
category: "advanced-reports"
order: 1
---

# Emails Report

The **Emails Report** in FluentCRM provides a centralized dashboard to analyze the performance of your email marketing efforts across all campaigns and automations. It offers high-level metrics and granular visual data to help you track deliverability and engagement over time.

>[!Note]
> This feature requires **FluentCRM Pro**. [See what's included →](/how-to-install-upgrade-and-activate-license)

To access this report, navigate to **Reports** in the top navbar and select **Emails** from the left sidebar.


## 1. Key Performance Indicators (KPIs)

At the top of the dashboard, you will find five primary cards that summarize your overall email activity for the selected date range:

* **Sent:** Delivered plus bounced emails in the selected range.
* **Delivered:** The emails in the range that were sent and not marked as bounced, often shown with a percentage to indicate deliverability health. FluentCRM doesn't read a separate acceptance signal from the recipient's server.
* **Opened:** The total number of unique opens across your emails.
* **Clicked:** The total number of unique clicks on links within your emails.
* **Bounced:** The number of emails that failed to reach the recipient (usually due to invalid addresses or server issues).

![Emails Reports](/advanced-reports/emails/email-reports-1.webp)

## 2. Performance Charts

The dashboard uses interactive line graphs to visualize trends and help you identify high-performance periods.

* **Email Sending Stats:** This chart tracks the volume of **Emails Sent** on specific days. Spikes in this graph typically correlate with major campaign launches or high-traffic automation triggers.
* **Link Click Stats:** A dedicated graph to monitor subscriber engagement through **Link Clicks**. This helps you see if specific content drove more traffic to your site on certain days.
* **Unsubscribe Stats:** This line graph monitors **Unsubscribes**. Monitoring this daily helps you ensure your content remains relevant and that your sending frequency isn't overwhelming your audience.

![Performance Chart](/advanced-reports/emails/email-reports-2.webp)

## 3. Campaigns

The **Campaigns** card ranks your top 10 sent one-time campaigns by open rate. It always shows these campaigns, whatever date range you pick in the header:

* **Avg. Open Rate:** The percentage of sent emails that were opened.
* **Avg. Click Rate:** The percentage of recipients who clicked a link.
* **Total Sends:** The sum of emails sent across the campaigns included in this specific view.
* **Comparison Graph:** A visual overlay comparing **Open Rate** (Blue) vs. **Click Rate** (Yellow) to help you analyze the gap between subject line interest and content engagement.


## 4. Recent Campaigns

The bottom section of the report lists your most recently executed campaigns. This quick-view table allows you to see the individual **Open Rate** and basic stats for each broadcast at a glance without leaving the main reporting page.

![Campaign Analytics](/advanced-reports/emails/campaign-3.webp)

## Pro Tips for Email Reporting

* **Date Filtering:** Use the date picker in the top right corner to filter the cards and charts for specific periods (e.g., Last 30 days). The **Campaigns** card doesn't change with the date range.
* **Campaign Filtering:** You can use the **All Campaigns** dropdown in the Sending Stats section to isolate the data for a single campaign or view the aggregate of all activity.
* **Monitor Bounces:** Always aim for a **Delivered** rate above **99%**. If your **Bounced** rate increases, it may be time for a list hygiene session to remove inactive or invalid contacts.

