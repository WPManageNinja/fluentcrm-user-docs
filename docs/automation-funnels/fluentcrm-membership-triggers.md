---
title: "Membership Triggers"
description: "Membership triggers that start FluentCRM automations when members enroll, expire, or cancel in MemberPress, Paid Memberships Pro, Kadence, or Wishlist."
slug: "fluentcrm-membership-triggers"
category: "automation-funnels"
order: 0
---

# Membership Triggers

>[!Note]
> This feature requires **FluentCRM Pro**. [See what's included →](/how-to-install-upgrade-and-activate-license)

FluentCRM provides triggers for **Membership Platforms** like **MemberPress**, **Paid Memberships Pro**, **Kadence Memberships** (formerly Restrict Content Pro), and **Wishlist Member**, allowing you to start an automation funnel based on user behavior. This article will provide detailed information about all **Membership Triggers** of **FluentCRM Automation**.

> **Remember**, to use the **Trigger** you must install and activate all the **Membership Plugins** in your website. Plus, learn the detailed integration process of [MemberPress](/memberpress-integration-with-fluentcrm), [Paid Memberships Pro](/paid-memberships-pro-integration-with-fluentcrm), and [Kadence Memberships](/restrict-content-pro-integration-with-fluentcrm) with FluentCRM.

## Membership Triggers of FluentCRM

To learn how you can use all the **Membership** **Triggers** of your **FluentCRM**, follow the steps with screenshots below – 

First, go to the **Automation** section from the **FluentCRM Navbar**, and click **\+ New Automation.** 

> To learn the detailed process of creating a new automation funnel, read this [Documentation](/automation-editor).

Now, the **Create an Automation** dialog opens on the trigger picker. If you would rather start from a ready-made funnel, click **Pre-built Templates**, then choose a template to open it in the [Automation Editor](/automation-editor) with the full funnel diagram ready. 

All the **Membership Triggers** for creating an automation funnel are organized under plugin categories **in** the left sidebar. These are: 

1.  MemberPress
2.  Paid Memberships Pro
3.  Restrict Content Pro
4.  Wishlist Member

## 1\. MemberPress Triggers

A detailed explanation of the following Triggers is given below – 

-   Membership Enrolled
-   Subscription Expired

Once you select your desired **Trigger**, click **Continue**. FluentCRM creates the automation as a draft, titles it after the trigger, and opens the editor. Rename it later with **Automation Name** in the trigger settings.

<!-- TODO(screenshots): membership-triggers-1.webp is outdated: it predates the redesigned Create an Automation dialog and current trigger labels. Retake the category list. Update later. -->
![Memberpress triggers](/automation-funnels/fluentcrm-membership-triggers/membership-triggers-1.webp)

### Membership Enrolled

This automation funnel will start once a member is added to a membership level.  
Once you select this trigger, a tab will appear on the right-hand side with options to set your trigger.

#### Settings of Membership Enrolled Trigger

-   **Automation Name**: Provide a **Name** for the **Automation** so that you may find it later easily.

-   **Internal Description**: Write a description that will be used as a **Subtitle** in the **Block** **Diagram** in the [Automation Editor](/automation-editor).

-   **Subscription Status**: Change the subscription status using the dropdown list for the contact that submits the form according to [FluentCRM Contacts Status](/fluentcrm-contacts-status).

-   **Run the automation actions even if the contact status is not subscribed**: Check this option if you want to run the automation even when the contact's status is not subscribed.

-   **Target Membership Levels**: Select which **Membership Level** (**Single** or **Multiple**) will trigger this automation Funnel. Leave blank to run for any Membership Enrollment.

-   **Allow this event to restart the automation for the same contact**: Check this to restart the automation for a contact who is already in it. Otherwise, FluentCRM skips that contact. It sits under the **Conditions** heading.

Once you are done, click the **Save Settings** button to save all your changes.

### Subscription Expired

This automation funnel will start once a subscription expires.  
Once you select this trigger, a tab will appear on the right-hand side with options to set your trigger.

> The settings options of this **Subscription Expired** trigger work the same way as the **Membership Enrolled** trigger. To learn how to use all the settings, read this [Section](/fluentcrm-membership-triggers/#settings-of-membership-enrolled-trigger).

## 2\. Paid Memberships Pro Triggers 

A detailed explanation of the following Triggers is given below – 

-   Membership Enrolled
-   Membership Level Expired
-   Membership Level Canceled

Once you select your desired **Trigger**, click **Continue**. FluentCRM creates the automation as a draft, titles it after the trigger, and opens the editor. Rename it later with **Automation Name** in the trigger settings.

<!-- TODO(screenshots): membership-triggers-3.webp is outdated: it predates the redesigned Create an Automation dialog and current trigger labels. Retake the category list. Update later. -->
![Paid membership pro triggers](/automation-funnels/fluentcrm-membership-triggers/membership-triggers-3.webp)

### Membership Enrolled

This automation funnel will start once a member is added to a membership level.  
Once you select this trigger, a tab will appear on the right-hand side with options to set your trigger.

Here, are the Settings of the Membership Enrolled Trigger

-   **If the contact already exists:** Choose **Update if Exists** to update the contact's data, or **Skip this automation if the contact already exists**. Updating does not restart the automation: a contact who is already in it is skipped unless you check **Allow this event to restart the automation for the same contact**.

> To learn the use of all the settings mentioned in the screenshot below, read this [Section](/fluentcrm-membership-triggers/#settings-of-membership-enrolled-trigger).

Once you are done, click the **Save Settings** button to save all your changes.

### Membership Level Expired

This automation funnel will start once a membership expires.  
Once you select this trigger, a tab will appear on the right-hand side with options to set your trigger.

> The settings options of this **Paid Memberships Pro’s** **Membership Level Expired** trigger work the same way as the **MemberPress’** **Membership Enrolled** trigger. To learn how to use all the settings, read this [Section](/fluentcrm-membership-triggers/#settings-of-membership-enrolled-trigger).

### Membership Level Canceled

This automation funnel will start once a membership level is canceled.  
Once you select this trigger, a tab will appear on the right-hand side with options to set your trigger.

> The settings options of this **Paid Memberships Pro’s** **Membership Level Canceled** trigger work the same way as the **MemberPress’** **Membership Enrolled** trigger. To learn how to use all the settings, read this [Section](/fluentcrm-membership-triggers/#settings-of-membership-enrolled-trigger).

## 3\. Restrict Content Pro Triggers

A detailed explanation of the following Triggers is given below – 

-   Membership Enrolled
-   Membership canceled
-   Membership expired

Once you select your desired **Trigger**, click **Continue** to create the automation and open the editor.

### Membership Enrolled 

This automation funnel will start once a member is added to a membership level.  
Once you select this trigger, a tab will appear on the right-hand side with options to set your trigger.

> The settings options of this **Restrict Content Pro’s** **Membership Enrolled** trigger work the same way as the **MemberPress’** **Membership Enrolled** trigger. To learn how to use all the settings, read this [Section](/fluentcrm-membership-triggers/#settings-of-membership-enrolled-trigger).

### Membership canceled

This automation funnel will start once a membership level is canceled.  
Once you select this trigger, a tab will appear on the right-hand side with options to set your trigger.

> The settings options of this **Restrict Content Pro’s** **Membership canceled** trigger work the same way as the **MemberPress’** **Membership Enrolled** trigger. To learn how to use all the settings, read this [Section](/fluentcrm-membership-triggers/#settings-of-membership-enrolled-trigger).

### Membership expired

This automation funnel will start once a membership expires.  
Once you select this trigger, a tab will appear on the right-hand side with options to set your trigger.

> The settings options of this **Restrict Content Pro’s** **Membership expired** trigger work the same way as the **MemberPress’** **Membership Enrolled** trigger. To learn how to use all the settings, read this [Section](/fluentcrm-membership-triggers/#settings-of-membership-enrolled-trigger).

## 4\. Wishlist Member Trigger

A detailed explanation of the following Trigger is given below – 

-   Membership Enrolled

Once you select your desired **Trigger**, click **Continue** to create the automation and open the editor.

<!-- TODO(screenshots): membership-triggers-2.webp is outdated: it predates the redesigned Create an Automation dialog and current trigger labels. Retake the category list. Update later. -->
![Wishlist member trigger](/automation-funnels/fluentcrm-membership-triggers/membership-triggers-2.webp)

### Membership Enrolled 

This automation funnel will start once a member is added to a membership level.  
Once you select this trigger, a tab will appear on the right-hand side with options to set your trigger.

> The settings options of this **Wishlist Member’s Membership Enrolled** trigger work the same way as the **MemberPress’** **Membership Enrolled** trigger. To learn how to use all the settings, read this [Section](/fluentcrm-membership-triggers/#settings-of-membership-enrolled-trigger).
