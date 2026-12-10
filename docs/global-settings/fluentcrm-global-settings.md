---
title: "FluentCRM Global Settings"
description: "Where to find FluentCRM Settings in your WordPress admin, with a map of every settings category from business setup and email to integrations and tools."
slug: "fluentcrm-global-settings"
category: "global-settings"
order: 0
---

# FluentCRM Global Settings

The **Global Settings** panel is where you manage the main settings of your FluentCRM. Here, you can add your business information, set up how emails are sent, connect integrations, and adjust advanced options. Configuring these settings helps FluentCRM work properly and ensures your emails and automation run smoothly.

## Accessing Global Settings

To find these settings, log in to your WordPress Admin Dashboard and navigate to:
**FluentCRM ➜ Settings**

>[!Note]
>If you do not see the FluentCRM menu in your sidebar, please ensure that the FluentCRM plugin is installed and activated on your site.

https://www.youtube.com/watch?v=WTjaTvojyOQ

### Available Settings Categories

The Global Settings are divided into several key sections to help you manage your marketing automation efficiently:

| Setting | What you configure here |
|---------|------------------------|
| [Business Setup](/global-business-settings) | Your business name, logo, full business address, and admin email addresses |
| [Global Email Settings](/global-email-settings) | From name, from email, email footer, and unsubscribe link behavior |
| [Email Service (SMTP & Bounce Handlers)](/smtp-bounce-handlers-settings) | Which SMTP provider sends your emails and which bounce handler receives failures |
| [General Settings](/global-general-settings) | Contact double opt-in defaults, subscription behavior, and miscellaneous preferences |
| [Custom Fields](/global-custom-contact-fields) | Add extra fields to contact profiles beyond the built-in ones |
| [Smart Link](/global-smartlinks-settings) | Create trackable smart links that auto-apply tags or trigger automations when clicked *(Pro)* |
| [Double Opt-in Settings](/global-double-opt-in-settings) | Customize the confirmation email and page for double opt-in subscribers |
| **Messaging** *(Pro)* | Turn on the **Enable Messaging Module** switch, then use the **SMS** and **WhatsApp** tabs to configure each channel — see [Configure SMS Module](/configure-sms-module) and [Configure WhatsApp Module](/configure-whatsapp-module) |
| [Integrations](/global-integration-settings) | Enable or disable third-party plugin integrations (WooCommerce, LearnDash, etc.) |
| [Abandoned Cart Settings](/abandoned-cart-settings) | Enable abandoned cart tracking per e-commerce plugin and configure recovery timing |
| [AI Model Setup](/ai-model-setup) | Connect an AI provider (OpenAI, etc.) to power AI Writing in the email editor and AI Summary on contact profiles |
| [MCP for AI Agents](/mcp-for-ai-agents) | Let AI agents and tools such as Claude or Cursor work with your CRM data (under **AI Configuration**) |
| [Compliance Settings](/global-compliance-settings) | IP anonymizing, contact deletion when a WordPress user is deleted, personal data export, one-click unsubscribe, Gravatar, and email open and click tracking |
| [Incoming Webhooks](/global-incoming-webhooks) | Create webhook endpoints that external services can call to add or update contacts *(Pro)* |
| [CRM Managers](/global-managers-settings) | Grant other WordPress users access to the FluentCRM dashboard without giving them admin rights *(Pro)* |
| [System Admin Tools](/fluentcrm-tools-settings) | Audit log (when enabled), cron job monitor, database health, data cleanup tools, CRM database reset, and system logs (when enabled) |

>[!Note]
> The exact tabs you see depend on which features are active. **Messaging**, which holds the **SMS** and **WhatsApp** tabs, needs FluentCRM Pro (Free hides it from the menu). **License Management** appears at the end of the menu once FluentCRM Pro is active. The **Frontend Portal** is not in this menu; you set it up on the **Addons** page.