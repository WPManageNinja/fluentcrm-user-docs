---
title: "Webhook Integration"
description: "Create a FluentCRM incoming webhook URL that adds contacts from external services, and send contact data out with the Outgoing Webhook automation action."
slug: "webhook-integration"
category: "integrations"
order: 0
---

# Webhook Integration

Webhooks allow you to send or receive data between FluentCRM and third-party services without the need for custom coding or server management. FluentCRM supports both Incoming and Outgoing webhooks to help you automate your data flow.

>[!Note]
> Creating incoming webhooks and the **Outgoing Webhook** automation action require **FluentCRM Pro**. [See what's included →](/how-to-install-upgrade-and-activate-license)

## Incoming webhook

Incoming webhooks allow you to automatically collect and add contacts to FluentCRM from an external platform or server. Follow these steps to set up an incoming webhook:

### 1. Create a New Webhook

Navigate to **Settings** from the top menu of FluentCRM. On the left sidebar, select **Incoming Webhooks** and click the **Create Webhook** button.

![Incoming Webhook](/integrations/webhook-integration/Webhook-Settings-1.webp)

### 2. Configure Webhook Details

A popup will appear where you need to provide the following information:

 * **Webhook Type:** Choose **Contact Creation Webhook**, the only type available.
 * **Name:** Give your webhook a descriptive name so you can identify the data source.
 * **Default List:** Select the list where the new contacts should be added.
 * **Default Tags:** Choose the tag(s) that should be applied to the contacts arriving via this hook.
 * **Default Companies:** Choose the companies to attach the contacts to. This field appears when the [Company Module](/company-module) is enabled.
 * **Status:** Set the subscription status for these contacts. In most cases, you should choose **Subscribed**.

![Incoming Webhook 1](/integrations/webhook-integration/create-webhook-2.webp)

### 3. Map Your Data and Save

After filling in the details, click the **Create Webhook** button. FluentCRM will then generate a unique **Webhook URL**. You can copy this URL and paste it into your external application to begin sending contact data directly into FluentCRM. Also, you can **edit** and **delete** by clciking the **three-dot** option.

![Incoming Webhook 1](/integrations/webhook-integration/copy-url-3.webp)

#### Additional Data

In your webhook source send a post request to the generated URL. Send the data as key pair formdata or JSON object. You can specify the tags and lists in the webhook source, and they replace the defaults set on the webhook. The webhook's configured **Status** always applies, so a `status` value in the payload is ignored.

| Title | Data Key | Data Type |
|---|---|---|
| Tags | `tags` | Array — e.g. `[1, 2, 3]` |
| Lists | `lists` | Array — e.g. `[5, 6, 7]` |

#### Example POST request in postman

Here is the example post request via postman

![Additional Data](/integrations/webhook-integration/additional-data-4.webp)


### Outgoing Webhook

Outgoing webhooks let you send your subscriber data within the automation to external servers and platforms. To send data to external servers and platforms, go to **Automations**, create or open an automation funnel, and click the plus(+) button to see available actions. Then select **Outgoing Webhook** from the available **Actions**.

![Outgoing Webhook](/integrations/webhook-integration/outgoing-webhook-5.webp)

Next, select your **Data Send Method**, you can choose both **Get** and Post methods. Provide your **Remote URL** and Select **Request Format**(you can do both **JSON** and **Form**).

Choose what data you want to send(you can send **Full Contact Data (Raw)** or **Custom Data**) and select whether you want to **Request Header** or not.

If you have a lot of tasks running, you may want to keep **Send data as a background process (enable this if you have many tasks)** checked, which is the default. Once you're done click the **Save Settings** button.

![Outgoing Webhook 1](/integrations/webhook-integration/outgoing-webhook-6.webp)
