---
title: "Advanced Reports Overview"
description: "A tour of the FluentCRM Reports dashboard, covering contact and email reports plus WooCommerce, EDD, LearnDash, and LifterLMS revenue and enrollment data."
slug: "advanced-reports-overview"
category: "advanced-reports"
order: 0
---

# Advanced Reports

FluentCRM's Reports dashboard gives you a unified view of your contacts, email performance, and the revenue impact of your marketing — all without leaving WordPress. Reports pull live data from FluentCRM and any connected plugins (WooCommerce, EDD, LearnDash, LifterLMS) so you always see an up-to-date picture.

>[!Note]
> This feature requires **FluentCRM Pro**. [See what's included →](/how-to-install-upgrade-and-activate-license)

To access reports, click the **Reports** dropdown in the top navigation bar of your FluentCRM dashboard.

The Reports sidebar groups reports into sections, and connected integrations can add their own sections. Revenue figures refresh automatically, so you don't need to reload data by hand.

## Available Reports

### Contact & Email Reports

These reports cover your core CRM and email activity.

| Report | What it shows |
|--------|--------------|
| [CRM Contact Report](/crm-contact-report) | Contact database health — status breakdown, geographic distribution, growth over time, and top lists and tags |
| [Emails Report](/emails-report) | Email marketing performance — sent, delivered, opened, clicked, and bounced metrics across all campaigns and automations |
| [Abandoned Cart Report](/abandoned-cart-report) | Revenue lost, recovered, and in-progress from your abandoned cart recovery funnels |
| [Campaign Calendar](/campaign-calendar) *(Pro)* | Every email, SMS, and WhatsApp campaign on a month, quarter, or year calendar |
| [Messaging Reports](/messaging-reports) *(Pro)* | SMS and WhatsApp volume, delivery, failures, replies, and opt-outs over time. The **Messaging** tab only appears while the Messaging module is on |

### E-commerce Reports

These reports appear when the corresponding plugin is active.

| Report | What it shows |
|--------|--------------|
| [WooCommerce Advanced Reports](/woocommerce-advanced-reports) | Sales performance, revenue trends, customer growth, and top-selling products from your WooCommerce store |
| [EDD Advanced Reports](/edd-advanced-reports) | Digital product sales, customer acquisition, and product performance from Easy Digital Downloads (version 3 or later) |

### LMS Reports

These reports appear when the corresponding LMS plugin is active.

| Report | What it shows |
|--------|--------------|
| [LearnDash Advanced Reports](/learndash-advanced-reports) | Course enrollment trends, student growth, and course performance data from LearnDash |
| [LifterLMS Advanced Reports](/lifterlms-advanced-reports) | Course and membership enrollment trends and student metrics from LifterLMS |
| Tutor LMS | Enrollment and student data from TutorLMS, in a **Tutor LMS** tab |

>[!Note]
> E-commerce and LMS reports need the respective plugin to be active. If its data sync is off, the tab opens a **Data sync is required** screen telling you to enable data sync under **Settings > Integration Settings** for that plugin. If a tab doesn't appear at all, check that the plugin is active.

>[!Note]
> Some tabs depend on permissions. The **WooCommerce** tab needs the `view_woocommerce_reports` capability and the **EDD** tab needs `view_shop_sensitive_data`. The **Reports** menu itself needs access to both FluentCRM settings and the dashboard, **Contacts** and **Emails** need settings access, and **Calendar** and **Messaging** need permission to read emails.
