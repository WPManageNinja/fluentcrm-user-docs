---
title: "Easy Digital Downloads Integration with FluentCRM"
description: "Set up an EDD New Order Success automation in FluentCRM, target products and first or repeat purchases, and view Easy Digital Downloads data on contacts."
slug: "easy-digital-downloads-integration-with-fluentcrm"
category: "integrations"
order: 0
---

# Easy Digital Downloads Integration with FluentCRM

**Easy Digitals Downloads** is a leading e-commerce solution for selling digital products such as software, ebooks, pdfs, apps, etc. **FluentCRM’s** Easy Digital Downloads integration will help you develop perfectly data-based automation.

Just follow this simple guide to learn how to integrate Easy Digital Downloads with FluentCRM.

>[!Note]
> This feature requires **FluentCRM Pro**. [See what's included →](/how-to-install-upgrade-and-activate-license)

>[!Note]
> The integration loads only on Easy Digital Downloads 3.0 or newer.

## Setting Up an EDD Automation Funnel

Go to your FluentCRM dashboard and click on the **+ New Automation** button to add a new automation funnel. 

![New Automation](/integrations/easy-digital-downloads-integration-with-fluentcrm/new-automation-1.webp)

Here you will see a pop-up window appear. Then select the **Category** as Easy Digital Downloads & click the **EDD - New Order Success** trigger, to start this Funnel once an order is completed. Lastly, click on the **Continue** button.

![Automation Funnel](/integrations/easy-digital-downloads-integration-with-fluentcrm/automation-funnel-2.webp)

## Funnel Configuration & Target Conditions

Enter a descriptive **Automation Name** and **Decription** for your funnel (e.g., "EDD Customer Onboarding"). Next, choose your **Subscription Status** from the dropdown menu. In the conditions section, you can specify what will happen if the subscriber already exists in the database. Select for which products this automation will run using the **Target Products** option. 

You can also keep it blank to run it on any product purchase. Then with the **Target Product Categories,** you can select for which product category the automation will run. 

Then, choose the **Purchase Type,** there are three options to choose from: 

 * **Any type of purchase**
 * **Only for first purchase** 
 * **From second purchase**

Lastly, click the **Save Settings** button.

<!-- TODO(screenshots): automation-funnel-3.webp is outdated: the Purchase Type option shows From 2nd Purchase; code label is From second purchase. Retake. Update later. -->
![Target Condition](/integrations/easy-digital-downloads-integration-with-fluentcrm/automation-funnel-3.webp)

**Action Block**

Action blocks are tasks that you want to trigger from your side. On the Automation Funnel page, click on the plus icon. You will then find that a pop-up appears with a set of action blocks to choose from. It's suggested that you select the **Wait X Days/Hours** block first. This can be used to wait before executing the action for a given time period.

![Action Block](/integrations/easy-digital-downloads-integration-with-fluentcrm/action-block-4.webp)

Next, you can select **Send Custom Email** to your subscriber's email address or use a custom email address. You can add the Internal Label, Send Email to, Email Subject, Email Pre-Header & Email Body to this block. You can also send a test email by clicking the **Send a test email** button. Lastly, click the **Save Settings** button.

![Sends a Custom Email](/integrations/easy-digital-downloads-integration-with-fluentcrm/send-a-custom-email-5.webp)

You can use the **Apply List** action to choose which list will be added to the contact. Simply select the desired lists and save your settings afterward.

![Applyb List](/integrations/easy-digital-downloads-integration-with-fluentcrm/apply-list-6.webp)

You can also **Send Campaign Email** to send an email from your current campaign if you want. Other action blocks, such as **Cancel Sequence Emails, Cancel Automations, Apply Tag, Remove From List** & **Remove From Tag**, are available to use for your automation.

![Send Campaign Email](/integrations/easy-digital-downloads-integration-with-fluentcrm/schedule-campaign-email-7.webp)
![Action Block](/integrations/easy-digital-downloads-integration-with-fluentcrm/action-block-8.webp)

**Benchmark/Trigger Block**

These are the goal or trigger items that your user is going to do & you can measure or add these steps to this funnel. And only when the action blocks are completed can these benchmarks be triggered. 

![Goals](/integrations/easy-digital-downloads-integration-with-fluentcrm/goals-9.webp)

To open a pop-up to choose the benchmarks, click on the plus icon(+). At first, you can choose **New Order Success**. When an order's status changes to completed in EDD, this goal runs. You can add an internal label, choose target products, target product categories, a Purchase Type & Benchmark Type in this block.

<!-- TODO(screenshots): order-received-in-woocommerce-10.webp is outdated: it shows the WooCommerce goal (Order Received in WooCommerce). Retake with the EDD goal New Order Success (Purchase Type option reads From second purchase). Update later. -->
![Trigger Block](/integrations/easy-digital-downloads-integration-with-fluentcrm/order-received-in-woocommerce-10.webp)

Then select the **Link Click** block that runs after a subscriber has clicked on the link provided. Before saving them, make sure to customize the settings.

![Link Click](/integrations/easy-digital-downloads-integration-with-fluentcrm/link-click-11.webp)

If you want to add more then you can use trigger blocks like:

 * **Contact Added to List:** This will run when selected lists will be applied to a contact. 
 * **Tag Applied:** This will run when selected Tags will be applied to a contact.
 * **Tag Removed:** It will run when selected Tags will be removed from a contact.
 * **List Removed:** It will run when selected lists will get removed from a contact.
 * **Link Click:** This will run when a contact clicks a specific tracked link in your email.

This is how the final output of the Easy Digital Downloads automation funnel looks like:

![Automation](/integrations/easy-digital-downloads-integration-with-fluentcrm/automation-12.webp)

## View Customer Profile for EDD

Go to your CRM contact and click on the Purchase History to show the EDD purchase story of that contact. Purchase history is sorted by **Order, Date, and Total** for **EDD**. This lets you easily view the most recent orders or track top-spending customers.

![View Customer](/integrations/easy-digital-downloads-integration-with-fluentcrm/view-customer-13.webp)