---
title: "Bounce Handling with SendGrid"
description: "SendGrid setup for FluentCRM bounce handling: an Event Webhook in Mail Settings that posts Dropped, Bounced, Unsubscribed and Spam Report events."
slug: "bounce-handling-with-sendgrid"
category: "bounce-handlers"
order: 0
---

# Bounce Handling with SendGrid

If you use [SendGrid](https://sendgrid.com/) email service, then use this documentation to set up Bounce handling with FluentCRM.

First copy the Webhook URL at **FluentCRM > Settings > Email Settings > Email Service** and Select **SendGrid** from the dropdown and copy the **webhook URL**.

![Select Sendgrid](/bounce-handlers/bounce-handling-with-sendgrid/select-sendgrid.webp)

Then Login to your SendGrid account then navigate to **Settings -> MailSettings** and click on **Event Webhook**.

![Event Webhook](/bounce-handlers/bounce-handling-with-sendgrid/event-webhook.webp)

Then use the following data to setup the webhook

-   **Authorization Method** -> None
-   **HTTP** Post URL: Paste the Webhook URL copied from FluentCRM
-   **Events to be POSTed to your URL:** Select **Dropped**, **Bounced, Unsubscribed,** and **Spam Reports** here.
-   **Event Webhook Status:** Enabled

Now, click on the **Save** button to save the event.

![Event Webhook](/bounce-handlers/bounce-handling-with-sendgrid/event-webhook-1.webp)

If you set up these two webhook correctly, so whenever an email mark as a complaint or Detected as a bounced, Then FluentCRM will change the contact status accordingly.

### Viewing Bounced Contacts

To view bounced contacts, go to **FluentCRM > Contacts**, click the **Filters** icon, choose **Status**, and tick **Bounced**.

With FluentCRM Pro, you can also turn on **Advanced Filter**, click **Add Property > Contact Segment > Status**, and select **Bounced**.

<!-- TODO(screenshots): bounce-filter.webp is outdated: it shows the Pro Advanced Filter with the old Bounce label. Retake the Filters > Status > Bounced view. Update later. -->
![view bounced contacts in fluentcrm](/bounce-handlers/bounce-handling-with-sendgrid/bounce-filter.webp)