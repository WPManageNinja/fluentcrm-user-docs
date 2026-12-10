---
title: "Bounce Handling with Mailgun"
description: "Mailgun bounce handling for FluentCRM uses two webhooks, Spam Complaints and Permanent Failure, plus optional ones for Unsubscribes and temporary failures."
slug: "bounce-handling-with-mailgun"
category: "bounce-handlers"
order: 0
---

# Bounce Handling with Mailgun

If you use Mailgun email service then use this documentation to set up Bounce handling with FluentCRM.

First copy the Webhook URL at **FluentCRM > Settings > Email Settings > Email Service** and Select **Mailgun** from the dropdown.

![Select Mailgun](/bounce-handlers/bounce-handling-with-mailgun/mailgun.webp)

Login to your **Mailgun** account and then navigate to **Sending > Webhook** then click on the "**Add webhook**" button.

Select the Event type as **Spam Complaints** and then paste the URL that you have copied from FluentCRM for Mailgun.

![Event Type](/bounce-handlers/bounce-handling-with-mailgun/Screenshot-2021-07-20-at-12.27.03-PM-1024x640.webp)

Then create another webhook in Mailgun for Permanent Failure

![Webhook ](/bounce-handlers/bounce-handling-with-mailgun/Screenshot-2021-07-20-at-12.26.26-PM-1024x637.webp)

If you set up these two webhooks correctly, FluentCRM marks a contact **Complained** when they report spam and **Bounced** on a permanent failure.

FluentCRM also handles two more Mailgun events if you add webhooks for them. An **Unsubscribes** event sets the contact to **Unsubscribed**, and a temporary failure counts as a soft bounce (see [Bounce Handling Overview](/bounce-handling-overview)).

### Viewing Bounced Contacts

If you want to view bounced contacts, go to FluentCRM **Contacts**. Then, click the **Filters** icon, choose **Status**, and tick **Bounced**. With FluentCRM Pro, you can also turn on **Advanced Filter**, click **Add Property > Contact Segment > Status**, and select **Bounced**.

<!-- TODO(screenshots): bounce-filter.webp is outdated: it shows the Pro Advanced Filter with the old Bounce label. Retake the Filters > Status > Bounced view. Update later. -->
![view bounced contacts in fluentcrm](/bounce-handlers/bounce-handling-with-mailgun/bounce-filter.webp)