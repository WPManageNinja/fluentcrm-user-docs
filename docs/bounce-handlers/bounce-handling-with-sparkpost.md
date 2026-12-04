---
title: "Bounce Handling with SparkPost"
description: "Which SparkPost events to send to FluentCRM (Bounce, Spam Complaint, Link Unsubscribe) and how hard and soft bounces affect a contact's status differently."
slug: "bounce-handling-with-sparkpost"
category: "bounce-handlers"
order: 0
---

# Bounce Handling with SparkPost

If you use [SparkPost](https://sparkpost.com) email service then use this documentation to set up Bounce handling with FluentCRM.

First copy the Webhook URL at **FluentCRM > Settings > Email Settings > Email Service** and Select **SparkPost** from the dropdown and copy the **webhook URL**.

![Select SparkPost](/bounce-handlers/bounce-handling-with-sparkpost/select-sparkpost.webp)

Then Login to your SparkPost account then navigate to Webhooks and click on Event Webhook.

![Eventy Webhook](/bounce-handlers/bounce-handling-with-sparkpost/Screenshot-2021-07-20-at-1.13.00-PM-1024x591.webp)

Then use the following data to setup the webhook

-   **Webhook Name** -> Anything you want
-   **Target URL**: Paste the Webhook Url copied from FluentCRM
-   **Events:** Select Individual Events and then check only **Link Unsubscribe**, **Bounce** and **Spam Complaint**
-   **Authentication:** None

![Setup webhook](/bounce-handlers/bounce-handling-with-sparkpost/Screenshot-2021-07-20-at-1.18.37-PM-1024x786.webp)

Then Click "Create Webhook" button

If you set up the webhook correctly, FluentCRM changes the contact status when an email is reported as a complaint or bounces.

Only hard bounces mark a contact **Bounced** right away. FluentCRM counts other bounces as soft bounces (see [Bounce Handling Overview](/bounce-handling-overview)). It also handles the **Out of Band** and **List Unsubscribe** events if you select them.

### Viewing Bounced Contacts

To view bounced contacts, go to **FluentCRM > Contacts**, click the **Filters** icon, choose **Status**, and tick **Bounced**.

With FluentCRM Pro, you can also turn on **Advanced Filter**, click **Add Property > Contact Segment > Status**, and select **Bounced**.
