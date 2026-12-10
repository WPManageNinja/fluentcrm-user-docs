---
title: "Bounce Handling with Pepipost"
description: "Enter the FluentCRM webhook in Pepipost's Custom API settings for Unsubscribes, Bounces, Spam Reports and Invalids, and learn why Drops can be skipped."
slug: "bounce-handling-with-pepipost"
category: "bounce-handlers"
order: 0
---

# Bounce Handling with Pepipost

If you use [PepiPost](https://pepipost.com) email service then use this documentation to set up Bounce handling with FluentCRM.

First copy the **Webhook URL** at **FluentCRM > Settings > Email Settings > Email Service** and Select **Pepipost** from the dropdown

![Select Pepipost ](/bounce-handlers/bounce-handling-with-pepipost/select-pepipost.webp)

Login to your **PepiPost** account and then navigate to **Settings > Webhook -> Custom API** then paste the webhook URL to the following inputs and click "**Add Webhook*" Button

-   Unsubscribes
-   Bounces
-   Spam Reports
-   Invalids

![PepiPost](/bounce-handlers/bounce-handling-with-pepipost/PepiPost.webp)

If you set up the webhook correctly, FluentCRM updates the contact status for bounces and invalid addresses (**Bounced**), spam reports (**Complained**), and unsubscribes (**Unsubscribed**). FluentCRM ignores Drops events, so you don't need to select them.

### Viewing Bounced Contacts

To view bounced contacts, go to **FluentCRM > Contacts**, click the **Filters** icon, choose **Status**, and tick **Bounced**.

With FluentCRM Pro, you can also turn on **Advanced Filter**, click **Add Property > Contact Segment > Status**, and select **Bounced**.

<!-- TODO(screenshots): bounce-filter.webp is outdated: it shows the Pro Advanced Filter with the old Bounce label. Retake the Filters > Status > Bounced view. Update later. -->
![view bounced contacts in fluentcrm](/bounce-handlers/bounce-handling-with-pepipost/bounce-filter.webp)