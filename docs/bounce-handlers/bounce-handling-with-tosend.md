---
title: "Bounce Handling with toSend"
description: "Forward toSend bounce and spam complaint events to the FluentCRM REST webhook, test it on a contact, and see which toSend events FluentCRM ignores."
slug: "bounce-handling-with-tosend"
category: "bounce-handlers"
order: 0
---

# Bounce Handling with toSend

If you use the [toSend](https://tosend.io/) email service to deliver your FluentCRM campaigns, this guide shows you how to forward bounces and complaints back to FluentCRM so contact statuses stay clean and accurate.

## Copy your FluentCRM webhook URL

First, copy the **Webhook URL** from FluentCRM. Go to **FluentCRM > Settings > Email Settings > Email Service**. In the **Bounce Handling Settings** card, select **ToSend** from the **Select Your Email Service Provider** dropdown, and copy the URL that appears.

The URL is a REST address on your site and ends with a security code that starts with `fcrm_`:

```text
https://yourdomain.com/wp-json/fluent-crm/v2/public/bounce_handler/tosend/handle/<security-code>
```

Keep this URL handy – you will paste it into your toSend account in the next step.

## Configure the webhook in toSend

1. **Log in** to your [toSend account](https://tosend.io/) and open the project that sends mail for your FluentCRM site.
2. Navigate to **Settings → Webhooks** (or **Notifications → Webhooks**, depending on your plan).
3. Click **Add Webhook** and paste the FluentCRM webhook URL into the **URL** field.
4. Select both the bounce and complaint events:
    -   **Bounce** – hard and soft bounces.
    -   **Spam Complaint** – recipient marked the email as spam.
5. Save the webhook.

> **Note:** FluentCRM ignores every other toSend event type, so there is nothing to gain from forwarding unsubscribes.
>
> You do **not** need to forward message content. FluentCRM only requires the recipient address and the bounce/complaint reason to update contact status.

## Test the integration

After saving the webhook, send a test bounce from inside toSend (most providers offer a "send test event" or "trigger sample webhook" button). FluentCRM doesn't log incoming bounce requests, so check the result on the contact instead: open the contact in **FluentCRM > Contacts** and look at its status.

You can also send a real campaign to a known-bouncing address and verify the contact's status flips to **Bounced**.

## View bounced contacts

To view bounced contacts, go to **FluentCRM > Contacts**, click the **Filters** icon, choose **Status**, and tick **Bounced**.

With FluentCRM Pro, you can also turn on **Advanced Filter**, click **Add Property > Contact Segment > Status**, and select **Bounced**.

## How FluentCRM treats toSend events

-   **Hard bounce:** the contact becomes **Bounced**. A repeat delivery changes nothing once the status already matches.
-   **Spam complaint:** the contact becomes **Complained**.
-   **Other bounces:** FluentCRM counts them as soft bounces. Each delivery adds to the count, so a retried webhook can count more than once. See [Bounce Handling Overview](/bounce-handling-overview) for the limit.
-   **Sender-side bounces:** FluentCRM ignores bounces toSend flags as the sender's fault (for example a message that is too large, or content or an attachment that was rejected).
