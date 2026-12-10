---
title: "Primary Automation Triggers"
description: "Every primary trigger that can start a FluentCRM automation, from list and tag changes and birthdays to Fluent Forms submissions and WordPress sign-ups."
slug: "fluentcrm-automation-triggers"
category: "automation-funnels"
order: 0
---

# Primary Automation Triggers

FluentCRM offers several **Primary Triggers** that let you start an automation funnel based on your user’s behavior. Besides primary triggers, there are plenty of other **Triggers** available in **FluentCRM** that you can use to create automation funnels for automating your workflows according to your requirements. 

This article will provide detailed information about all **Primary** **Triggers** of **FluentCRM Automation**.

https://www.youtube.com/watch?v=mmSU-Wo6YOs&t

>[!Note]
> Every trigger on this page requires **FluentCRM Pro**, except **New Form Submission (Fluent Forms)** and **New User Sign Up**, which are included in the free plugin. [See what's included →](/how-to-install-upgrade-and-activate-license)

## Primary Triggers of FluentCRM

To learn how you can use all the primary Triggers of your FluentCRM, follow the steps with screenshots below – 

First, go to the **Automation** section from the **FluentCRM Navbar**, and click **\+ New Automation.** 

> To learn the detailed process of creating a new automation funnel, read this [Documentation](/automation-editor).

![New Automation button](/automation-funnels/fluentcrm-automation-triggers/automation-trigger-1.webp)

Now, a **Create an Automation** dialog opens on the trigger picker. To start from a ready-made funnel instead, click **Pre-built Templates**. To build your own, click the **trigger** you want to start with.

The left sidebar lists **All** plus one entry per trigger category, sorted alphabetically (for example **CRM**, **Fluent Forms**, **WooCommerce**, and **WordPress Triggers**). The primary triggers sit in these categories:

1.  **CRM**
2.  **Fluent Forms**
3.  **WordPress Triggers**

Once you select your desired **Trigger**, click **Continue**. FluentCRM creates the automation as a draft, titles it `<trigger name> (Created at YYYY-MM-DD)`, and opens the [Automation Editor](/automation-editor). You can rename it later with the **Automation Name** field in the trigger settings.

<!-- TODO(screenshots): automation-trigger-2.webp is outdated: the trigger names changed (List Applied is now Contact Added to List, Company Applied is now Contact Added to Company) and the dialog title is now Create an Automation. Retake the CRM category. Update later. -->
![CRM triggers](/automation-funnels/fluentcrm-automation-triggers/automation-trigger-2.webp)

## 1\. CRM Triggers

Here is a detailed look at each trigger in the **CRM** category: 

### Contact Added to List

This automation funnel will start once a contact is added to the selected lists.  
Once you select this trigger, a tab will appear on the right-hand side with options to set your trigger.

#### Settings of the Contact Added to List Trigger

-   **Automation Name**: Provide a **Name** for the **Automation** so that you may find it later easily.

-   **Internal Description**: Write a description that will be used as a **Subtitle** in the **Block** **Diagram** in the [Automation Editor](/automation-editor).

-   **Select Lists**: Select the **Lists (single or multiple)** using the dropdown arrow for which you want to trigger this automation funnel. If you do not have any existing Contact List in your FluentCRM, you can directly create one from here by clicking the **Plus** icon.

-   **Run When**: Select whether the contact needs to belong to one list or all of the lists you’ve selected.

-   **Run the automation actions even if the contact status is not subscribed**: Check this option if you want to run the automation even when the contact's status is not subscribed. Every trigger has this checkbox. Emails still go only to contacts with the **Subscribed** or **Transactional** status, so email actions skip the others while the rest of the actions run.

Below the trigger fields, a **Conditions** heading holds one more option:

-   **Allow this event to restart the automation for the same contact**: Check this to restart the automation for a contact who is already in it. If you leave it unchecked, FluentCRM skips that contact.

Once you are done, click the **Save Settings** button to save all your changes.

### List Removed

This automation funnel will start once the selected lists have been removed from a contact.  
Once you select this trigger, a tab will appear on the right-hand side with options to set your trigger.

> To learn the use of all the settings mentioned in the screenshot below, read this [Section](/fluentcrm-automation-triggers/#settings-of-the-contact-added-to-list-trigger).

Once you are done, click the **Save Settings** button to save all your changes.


### Tag Applied

This automation funnel will start once the selected tags have been applied to a contact.  
Once you select this trigger, a tab will appear on the right-hand side with options to set your trigger.

Here, are the Settings of Tag Applied Trigger

-   **Select Tags**: Select the **Tags (single or multiple)** using the dropdown arrow for which you want to trigger this automation funnel. If you do not have any existing Tags in your FluentCRM, you can directly create one from here by clicking the **Plus** icon.

> To learn the use of all the settings mentioned in the screenshot below, read this [Section](/fluentcrm-automation-triggers/#settings-of-the-contact-added-to-list-trigger).

Once you are done, click the **Save Settings** button to save all your changes.

### Tag Removed

This automation funnel will start once the selected Tags have been removed from a contact.  
Once you select this trigger, a tab will appear on the right-hand side with options to set your trigger.

> To learn the use of all the settings mentioned in the screenshot below, read this [Section](/fluentcrm-automation-triggers/#settings-of-the-contact-added-to-list-trigger).

Once you are done, click the **Save Settings** button to save all your changes.


### Contact’s Birthday

This automation funnel will be initiated on the day of the contact's birthday. With this funnel, you can send each of your subscribed contacts a custom birthday email or promotional offer on their birthday. Additionally, birthday marketing is a powerful technique to enhance customer experience and increase revenue.

By default, this trigger runs only for contacts with the **Subscribed** status. To run it for contacts with any status, check **Run the automation actions even if the contact status is not subscribed** in the trigger settings. It always removes the contact from the automation and starts it again, so the contact runs through it every year.

### Contact Created

This automation funnel will start once a new contact will be added. To learn the detailed process of adding contacts, read this [Documentation](/manage-contacts/#adding-new-contacts). By default, it starts only for contacts whose status is **subscribed** or **pending**. To start it for contacts with any status, check **Run the automation actions even if the contact status is not subscribed** in the trigger settings.

Once you select this trigger, a tab will appear on the right-hand side with options to set your trigger.

> To learn the use of all the settings mentioned in the screenshot below, read this [Section](/fluentcrm-automation-triggers/#settings-of-the-contact-added-to-list-trigger).

Once you are done, click the **Save Settings** button to save all your changes.

### Contact Added to Company

This automation funnel will start once a contact is added to the selected companies.  
Once you select this trigger, a tab will appear on the right-hand side with options to set your trigger.

Here, are the Settings of the Contact Added to Company Trigger

-   **Select Companies**: Select the **Company (single or multiple)** using the dropdown arrow for which you want to trigger this automation funnel. If you do not have any existing Company in your FluentCRM, read this [Documentation](/company-module) to create one.

-   **Run When**: Select whether the contact needs to belong to one **Company** or all of the **Companies** you’ve selected.

> To learn the use of all the settings mentioned in the screenshot below, read this [Section](/fluentcrm-automation-triggers/#settings-of-the-contact-added-to-list-trigger).

Once you are done, click the **Save Settings** button to save all your changes.


### Company Removed

This automation funnel will start once the selected companies have been removed from a contact  
Once you select this trigger, a tab will appear on the right-hand side with options to set your trigger.

It has the **Select Companies** field only. It has no restart checkbox: a contact who is already in the automation is skipped.

Once you are done, click the **Save Settings** button to save all your changes.

### Tracking Event Recorded

This automation funnel will start when a tracking event is recorded for a contact. The trigger appears only when the **event tracking** experimental feature is turned on.

## 2\. Fluent Forms Trigger

### New Form Submission (Fluent Forms)

This automation funnel will start once a new form is submitted in Fluent Forms.  
Once you select this trigger, a tab will appear on the right-hand side with options to set your trigger.

> **Remember**, to use this trigger you must install and activate the [FluentForms](http://fluentforms.com) plugin in your website. Plus, if you want to learn how to integrate **FluentForms** with **FluentCRM**, read this [Documentation](/wp-fluent-forms-integration-with-fluentcrm).

Here are the Settings of the New Form Submission trigger

-   **Automation Name**: Provide a **Name** for the **Automation** so that you may find it later easily.

-   **Internal Description**: Write a description that will be used as a **Subtitle** in the **Block** **Diagram** in the [Automation Editor](/automation-editor).

-   **Select your form**: Select the desired **Form** using the dropdown arrow for which you want to trigger this automation funnel. 

-   **Map Primary Data**: The field will be available for mapping with the Form’s corresponding field. The left-hand side is **FluentCRM** fields and the right-hand side is user-submitted data from the selected **Fluent Form**. Click the **Dropdown Arrow** to see all the mappable field items.

-   **Map Other Data**: Use this option if you want to add your **FluentCRM** fields beside the primary fields. Here, you can also select the **Value** according to the **FluentCRM** fields using the **Dropdown** arrow. Add as many **Other Fields** as you need by clicking the **+Add More** button and delete any field by clicking the **Trash** Icon.

-   **Subscription Status**: Choose **Subscribed** or **Pending** for the contact that submits the form. **Pending** sends a double opt-in email to new contacts. See [FluentCRM Contacts Status](/fluentcrm-contacts-status).

-   **Run the automation actions even if the contact status is not subscribed**: Check this option if you want to run the automation even when the contact's status is not subscribed.

-   **Conditions**: Two options control what happens for a contact who already exists or already submitted the form.
    -   **If the contact already exists**: Choose **Update if Exists** to update the contact's data, or **Skip this automation if the contact already exists**.
    -   **Run this automation only once per contact. If unchecked, it will overwrite the existing flow**: On by default. When it is on, a contact who is already in the automation is not started again. When you turn it off, FluentCRM removes the contact's existing run and starts a new one.

Once you are done, click the **Save Settings** button to save all your changes.

## 3\. WordPress Triggers

Two primary **Triggers** appear under **WordPress Triggers** in the left sidebar. **New User Sign Up** is included in the free plugin. **User Login** requires **FluentCRM Pro**. These are: 

-   New User Sign Up
-   User Login

<!-- TODO(screenshots): automation-trigger-3.webp is outdated: it predates the redesigned Create an Automation dialog. Retake the WordPress Triggers category. Update later. -->
![Wordpress triggers](/automation-funnels/fluentcrm-automation-triggers/automation-trigger-3.webp)

**A detailed explanation of the WordPress Triggers mentioned above is given below –**

### New User Sign-Up

This automation funnel will start once a new user signs up for your WordPress Site.  
Once you select this trigger, a tab will appear on the right-hand side with options to set your trigger.

Here, are the Settings of the New User Sign-Up Trigger

-   **Subscription Status**: Change the subscription status using the dropdown list for the contact that submits the form according to [FluentCRM Contacts Status](/fluentcrm-contacts-status).

-   **If the contact already exists**: Choose **Update if Exists** to update the contact's data, or **Skip this automation if the contact already exists**. Updating does not restart the automation: a contact who is already in it is skipped.

-   **Targeted User Roles**: Select which user roles registration will trigger this automation Funnel. Leave blank to run for all user roles.

Once you are done, click the **Save Settings** button to save all your changes.

### User Login

>[!Note]
> This trigger requires **FluentCRM Pro**. [See what's included →](/how-to-install-upgrade-and-activate-license)

This automation funnel will start once a user logs into your WordPress Site.  
Once you select this trigger, a tab will appear on the right-hand side with options to set your trigger.

It has the same **Subscription Status**, **If the contact already exists**, and **Targeted User Roles** options as New User Sign Up, plus the **Allow this event to restart the automation for the same contact** checkbox, which is on by default.

Once you are done, click the **Save Settings** button to save all your changes.
