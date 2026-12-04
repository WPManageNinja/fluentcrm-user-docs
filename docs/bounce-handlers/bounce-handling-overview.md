---
title: "Bounce Handling Overview"
description: "How FluentCRM handles bounces, spam complaints and unsubscribes reported by your sending service, including the soft bounce limit and a guide per provider."
slug: "bounce-handling-overview"
category: "bounce-handlers"
order: 0
---

# Bounce Handling

When you send an email and it cannot be delivered, the sending server sends back a failure notification called a **bounce**. FluentCRM can receive these bounce notifications and automatically update the contact's status — so you stop sending to addresses that don't work and protect your sender reputation.

## Why Bounce Handling Matters

Without bounce handling, FluentCRM has no way to know that an email failed after it left your server. Continuing to send to bad addresses increases your bounce rate, which can cause email providers to flag your domain as a spam source. Setting up bounce handling keeps your list clean automatically.

## How It Works

1. You configure your email sending service (e.g., Amazon SES, Mailgun, SendGrid) to forward bounce notifications to a webhook URL provided by FluentCRM.
2. When a bounce occurs, the sending service calls that URL.
3. FluentCRM receives the notification and updates the contact's status based on the event type.

The webhook URL is in FluentCRM under **Settings > Email Settings > Email Service**, in the **Bounce Handling Settings** card. Pick your provider from the **Select Your Email Service Provider** dropdown and the URL for that provider appears.

## What Each Event Does

| Event from your provider | Contact status |
|----------|-------|
| Hard bounce (permanent failure, invalid address) | **Bounced** |
| Spam complaint | **Complained** |
| Unsubscribe | **Unsubscribed** |
| Soft bounce (temporary failure) | No immediate change. FluentCRM counts it. |

A soft bounce only adds to a counter on the contact. After 5 soft bounces, the next one changes the status to **Bounced**. This applies only to contacts that are **Subscribed**, **Pending**, or **Transactional**, so an unsubscribed or complained contact keeps its status. The counter resets when the contact is set back to **Subscribed** or confirms double opt-in. Developers can change the limit with the `fluent_crm/soft_bounce_limit` filter.

If a hard bounce, complaint, or unsubscribe comes in for an email address that isn't in FluentCRM yet, FluentCRM creates a contact with that status. Developers can turn this off with the `fluent_crm/bounced_email_store` filter.

## Choose Your Provider

Find the guide for the email service you use to send campaigns:

| Provider | Guide |
|----------|-------|
| Amazon SES | [Bounce Handling with Amazon SES](/bounce-handler-with-amazon-ses) |
| Brevo | [Bounce Handling with Brevo](/bounce-handling-with-brevo) |
| Elastic Email | [Bounce Handling with Elastic Email](/bounce-handling-with-elastic-email) |
| Mailgun | [Bounce Handling with Mailgun](/bounce-handling-with-mailgun) |
| Pepipost | [Bounce Handling with Pepipost](/bounce-handling-with-pepipost) |
| Postal Server | [Bounce Handling with Postal Server](/bounce-handling-with-postal-server) |
| Postmark | [Bounce Handling with Postmark](/bounce-handling-with-postmark) |
| SendGrid | [Bounce Handling with SendGrid](/bounce-handling-with-sendgrid) |
| SMTP2GO | [Bounce Handling with SMTP2GO](/bounce-handling-with-smtp2go) |
| SparkPost | [Bounce Handling with SparkPost](/bounce-handling-with-sparkpost) |
| toSend | [Bounce Handling with toSend](/bounce-handling-with-tosend) |

>[!Tip]
> **Incoming Webhooks** (**Settings > Incoming Webhooks**) can't stand in for a bounce handler. They only create contacts, and the status you can assign is **Pending**, **Subscribed**, or **Unsubscribed**. They don't read provider bounce payloads. If your sending service isn't listed above, a developer can add a custom bounce handler with the `fluent_crm/bounce_handlers` filter.
