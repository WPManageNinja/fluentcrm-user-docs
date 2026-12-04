---
title: "Bounce Handling with Postal Server"
description: "Create a webhook on your self-hosted Postal Server with the MessageDeliveryFailed and MessageBounced events so FluentCRM marks failed addresses as Bounced."
slug: "bounce-handling-with-postal-server"
category: "bounce-handlers"
order: 0
---

# Bounce Handling with Postal Server

Postal Server is an open source that is ready to run your server. Managing bounced emails is critical for improving the availability of emails. This documentation describes how the Postal handles bounce messages with FluentCRM. 

## Setup Bounce Handling

First, go to your FluentCRM dashboard, navigate to the **Settings** tab, and open **Email Settings** in the left sidebar and click **Email Service**. 

Now Select your email service provider **Postal Server** from the drop-down menu. Next, copy the Postal Server Bounce Handler **Webhook URL** for later use.

![bounce handling settings 10 15 2024 04 49 pm](/bounce-handlers/bounce-handling-with-postal-server/bounce-handling-settings.webp)

## Postal Server Webhook Settings

Now log in to your account or create a new [Postal Server](https://github.com/postalserver/postal). Then navigate to the **Webhooks** settings section. Here you’ll see:

 * **Name:** Enter a name to identify these Webhooks.
 * **URL:** Paste the **Webhook URL** that you copied from your FluentCRM websites.
 * **Enabled:** Here you’ll pick **Yes- send requests to this webhook**.
 * **Events:** In this events section you’ll choose **No-I’ll choose which requests to send**. After that scroll down and select **MessageDeliveryFailed** and **Message Bounced** by tick the boxes.

Now click on the **Save Webhook** to save your webhook settings. 

![fluentcrm 2 8 40 multi threaded email sending event monitoring and a lot more ](/bounce-handlers/bounce-handling-with-postal-server/FluentCRM-2-8-40-Multi-Threaded-Email-Sending-Event-Monitoring-and-a-Lot-More-.webp)

## Viewing Bounced Contacts

To view bounced contacts, go to **FluentCRM > Contacts**, click the **Filters** icon, choose **Status**, and tick **Bounced**.

With FluentCRM Pro, you can also turn on **Advanced Filter**, click **Add Property > Contact Segment > Status**, and select **Bounced**.

<!-- TODO(screenshots): bounce-filter.webp is outdated: it shows the Pro Advanced Filter with the old Bounce label. Retake the Filters > Status > Bounced view. Update later. -->
![bounce handling with sendgrid fluentcrm](/bounce-handlers/bounce-handling-with-postal-server/bounce-filter.webp)
