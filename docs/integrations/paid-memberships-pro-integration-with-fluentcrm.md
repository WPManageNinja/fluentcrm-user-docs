---
title: "Paid Memberships Pro Integration with FluentCRM"
description: "Create FluentCRM automations for Paid Memberships Pro that run when a member enrolls in a level, or when a membership level expires or gets canceled."
slug: "paid-memberships-pro-integration-with-fluentcrm"
category: "integrations"
order: 0
---

# Paid Memberships Pro Integration with FluentCRM

The Paid Memberships Pro plugin is designed to manage subscription-based memberships. By integrating it with FluentCRM, you can automate email campaigns and manage member communication through tags and lists. FluentCRM automatically integrates with Paid Memberships Pro.

>[!Note]
> This feature requires **FluentCRM Pro**. [See what's included →](/how-to-install-upgrade-and-activate-license)

In this article, we’ll guide you through creating automation and managing tags and lists for your contacts.

## Automation Funnel For Paid Memberships Pro

Go to the FluentCRM dashboard and select **Automation** from the navbar then create or edit an **Automation Funnel** that you want to run for your site.

![New Automation](/integrations/paid-memberships-pro-integration-with-fluentcrm/image-8-1.webp)

A popup will appear here. Now, choose **Paid Memberships Pro** from the left sidebar. 

Now select the Trigger for this Automation. Here you’ll see available triggers. These are:

 **Membership Enrolled:** This funnel runs when a member is added to a membership level.
 **Membership Level Expired:** This funnel runs when a membership expires.
 **Membership Level Canceled:** This funnel runs when a membership level is canceled.

After selecting an Automation Trigger click on the **Continue** button.

![image](/integrations/paid-memberships-pro-integration-with-fluentcrm/image-7-2.webp)

Here also opens a popup and you’ll see **Enrollment in a Membership Level in PMPro**. Now fill in the required fields. 

 **Automation Name:** Enter an Automation name.
 **Internal Description:** Put an Internal Description for this Automation
 **Subscription Status:** Choose the subscription status- subscribed, pending, or unsubscribed.
 **If the contact already exists:** In the conditions section, specify what happens if the subscriber is already in your database. You can select **Update if Exists** or **Skip this automation if the contact already exists**.
 **Target Membership Levels:** Here you can choose your Paid Memberships Pro levels. You can also keep it blank to run to any level.

If you want to restart the automation for a contact multiple times check the **Allow this event to restart the automation for the same contact** option.

After that click **Save Settings** to save it.

![image](/integrations/paid-memberships-pro-integration-with-fluentcrm/image-6-3.webp)

After that, you can add [action](/primary-automation-actions) blocks to target membership websites for specific contact segments.
