---
title: "MemberPress integration with FluentCRM"
description: "Use the Membership Enrolled and Subscription Expired triggers or the MemberPress upsell template in FluentCRM, and see member status in a contact widget."
slug: "memberpress-integration-with-fluentcrm"
category: "integrations"
order: 0
---

# MemberPress integration with FluentCRM

Integrating MemberPress with FluentCRM allows you to build automated marketing funnels for your course students, send personalized emails, and efficiently manage memberships on your website.

The best part? FluentCRM integrates with MemberPress automatically! Just ensure both plugins are installed on your WordPress site, and follow these straightforward steps to set up MemberPress automation.

>[!Note]
> This feature requires **FluentCRM Pro**. [See what's included →](/how-to-install-upgrade-and-activate-license)

## Creating a New Automation

In your FluentCRM dashboard, click on **Automation** from the navbar. This will take you to the Automation page. From there, click on the **New Automation** button to get started.

![memberpress integration fluentcrm 1](/integrations/memberpress-integration-with-fluentcrm/Memberpress-Integration-FluentCRM-1-scaled-1.webp)

A popup will appear, where you will find the **Membership Upsell Automation (MemberPress)** funnel template. This is a ready-to-use basic automation funnel for MemberPress that you can start with right away.

If you'd prefer to create your own funnel, you can start from scratch by clicking on the **Create From Scratch** button.

![memberpress integration fluentcrm 2](/integrations/memberpress-integration-with-fluentcrm/Memberpress-Integration-FluentCRM-2-scaled-2.webp)

Now enter an **Internal Label** for the automation funnel, select the **MemberPress** category to see the available triggers for the MemberPress, now choose the trigger that suits your needs. There are two [Memberpress Triggers](/fluentcrm-membership-triggers).

1.  **Membership Enrolled:** When a member enrolls at a membership level.
2.  **Subscription Expired:** when members' subscriptions expire this trigger will start.

Click the **Continue** button for the next step.

![memberpress integration fluentcrm 3](/integrations/memberpress-integration-with-fluentcrm/Memberpress-Integration-FluentCRM-3-scaled-3.webp)

 * **Automation Name**: Start by giving your automation a name. You can also add an internal description if needed.
 * **Subscription Status**: Set the subscription statuses for enrolled or expired members. For example, if you select **"Subscription Status: Pending"**, a double opt-in email will automatically be sent to new subscribers.
 * **Run Actions for Non-Subscribed Contacts**: If you check the **"Run the automation actions even if the contact status is not subscribed"** box, the automation will execute even for contacts who are not subscribed.
 * **Target Membership Levels**: To run the automation for specific membership levels, click the dropdown field and select the MemberPress membership levels you want the automation to target. Leave it blank to run for any level enrollment.
 * **Restart Automation for a Contact**: Enable the **Allow this event to restart the automation for the same contact** option if you want the automation to restart for a contact who’s already in it. If left unchecked, the automation will skip the contact if they already exist in the funnel.

![memberpress integration fluentcrm 4](/integrations/memberpress-integration-with-fluentcrm/Memberpress-Integration-FluentCRM-4-scaled-4.webp)

## Setting Up Actions and Triggers

 **Action Blocks**: [Actions](/primary-automation-actions) are tasks triggered by you, like sending an email. Add actions based on what you want to happen next. 

![memberpress integration fluentcrm 5](/integrations/memberpress-integration-with-fluentcrm/Memberpress-Integration-FluentCRM-5-scaled-5.webp)

 **Goal/Trigger Blocks**: These track what your users do, like clicking a link or being added to a list.

![memberpress integration fluentcrm 6](/integrations/memberpress-integration-with-fluentcrm/Memberpress-Integration-FluentCRM-6-scaled.webp)

 **Conditional:** If you want to add a condition to your funnel click on the **Condition** and you will see the Condition actions.

![memberpress integration fluentcrm 7](/integrations/memberpress-integration-with-fluentcrm/Memberpress-Integration-FluentCRM-7-scaled.webp)

This is how you can create your MemberPress Automation Funnel.

## MemberPress Contact Widget

The Contact section of FluentCRM includes a dedicated widget that shows the recurring and non-recurring statuses of your MemberPress members. This makes it easy to track and manage their statuses directly from your CRM.

![memberpress integration fluentcrm 8](/integrations/memberpress-integration-with-fluentcrm/Memberpress-Integration-FluentCRM-8.webp)

So, this is the process of Memberpress Integration with FluentCRM.
