---
title: "Kadence Memberships Integration with FluentCRM"
description: "Automate emails for Kadence Memberships (formerly Restrict Content Pro) in FluentCRM when a membership is first enrolled, canceled or expires, by level."
slug: "restrict-content-pro-integration-with-fluentcrm"
category: "integrations"
order: 0
---

# Kadence Memberships Integration with FluentCRM

Kadence Memberships, formerly Restrict Content Pro, is a popular WordPress membership plugin that allows users to create unlimited subscriptions, manage website members, track registration members, and more. Integrate with FluentCRM helps to add membership levels, memberships canceled, and memberships or subscriptions expired. If you install Kadence Memberships it automatically integrates with the FluentCRM plugin.

>[!Note]
> This feature requires **FluentCRM Pro**. [See what's included →](/how-to-install-upgrade-and-activate-license)

>[!Note]
> FluentCRM 3.3.0 renamed this integration from Restrict Content Pro to Kadence Memberships. Some screens, including the trigger list in FluentCRM Pro's automation editor, still show the old name **Restrict Content Pro**. Both names refer to the same integration.

## Automation Funnel Settings

First, navigate the FluentCRM dashboards and click Automation from the navbar. Now click on **+New Automation**.

![create a new automation](/integrations/restrict-content-pro-integration-with-fluentcrm/Create-a-NEw-Automation.webp)

## Membership Enrolled 

Now select Restrict Content Pro and you’ll see three automation triggers. This funnel runs when a member is added to a membership level for the first time. Now Set the **Internal Lable** name Select the **Membership Enrolled** and press the **Continue** button.

![set automation trigger](/integrations/restrict-content-pro-integration-with-fluentcrm/set-automation-trigger-1.webp)

A pop-up will appear to give the Name and Descriptiona and other details about the funnel.

 **Automation Name:** Edit or set a new Automation name.
 **Internal Description:** Enter an internal description of your automation.
 **Subscription Status:** Change the Subscription Status for the contact that submits the form according to [FluentCRM Contacts Status](/fluentcrm-contacts-status).
 **Target Membership Levels:** Choose which Membership Levels to check for the trigger. Leaving it blank will run for all membership levels.
 **Allow this event to restart the automation for the same contact:** Check this option if you want the automation to run multiple times for the contact that triggers the automation.

Now click the **Save Settings** button.

![automation trigger](/integrations/restrict-content-pro-integration-with-fluentcrm/Automation-trigger-2.webp)

## Memberships canceled

When a membership is canceled automation starts with this trigger. Enter Internal Label and choose **Membership canceled**. Then click the **Continue** button.

![member canceled](/integrations/restrict-content-pro-integration-with-fluentcrm/Member-canceled-3.webp)

Now edit  Automation Name and put Internal Description. Next, Choose Subscriber Status and Target Membership Levels. After then click Save Settings button.

![member canceled trigger](/integrations/restrict-content-pro-integration-with-fluentcrm/Member-canceled-trigger-4.webp)

## Membership Expired

This funnel runs when a membership expires. This will be particularly useful for those who want to automate one or a series of reminder emails after a member’s subscription has expired to get them to subscribe to their services again.

Select Restrict Content Pro and Set the Internal Lable name. Now click the **Membership expired** and press the **Continue** button.

![membership expired](/integrations/restrict-content-pro-integration-with-fluentcrm/membership-expired-5.webp)

Here open a popup, simply fill in all the required filed that you want and click the **Save Settings** button.

![membership is expired trigger](/integrations/restrict-content-pro-integration-with-fluentcrm/Membership-is-Expired-trigger-6.webp)

So, this is the integration process of Kadence Memberships with FluentCRM.
