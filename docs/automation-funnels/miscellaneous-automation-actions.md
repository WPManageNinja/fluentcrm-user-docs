---
title: "Miscellaneous Actions"
description: "Open a Fluent Support ticket for a contact straight from a FluentCRM automation using the Create Support Ticket action, with notes on each setting."
slug: "miscellaneous-automation-actions"
category: "automation-funnels"
order: 0
---

# Miscellaneous Actions

[FluentCRM](https://fluentcrm.com/) includes multiple automation action groups such as [Primary](/primary-automation-actions), [WordPress](/wordpress-automation-actions), [Email](/automation-email-actions), [WooCommerce](/woocommerce-automation-actions), [LMS](/lms-automation-actions), [Goals or Benchmarks](/goals-or-benchmark-actions), and [Conditional](/conditional-automation-actions).  
In addition to those, it also provides **Miscellaneous Actions** like **Fluent Support** integration.

This guide explains how to use the **Fluent Support Action** inside FluentCRM automations.

> To use the Fluent Support action, you must install and activate the **Fluent Support** plugin on your WordPress site.  
> You can follow these installation guides for [Fluent Support Free](https://fluentsupport.com/docs/how-to-install-activate-fluent-support/) and [Fluent Support Pro](https://fluentsupport.com/docs/upgrade-to-fluent-support-pro-add-on/).

## Fluent Support Action 

First, go to the **Automation** section from the **FluentCRM Navbar**, and open your **desired** **Automation** by clicking on its title. Or, create a new one by clicking the **+ New Automation.** 

> To learn how to create a new automation funnel, read this [Documentation](/automation-editor).

For example, I opened the **List Applied** automation funnel to explain all the **Actions** in **CRM**.

![Open desired automation or create new one](/automation-funnels/miscellaneous-automation-actions/Open-desired-Automation-or-Create-new-one-4-scaled-1.webp)

Now, click the **Plus Icon,** or just hover over it and click the **Add Action / Goal** option to open the action blocks. The **Fluent Support** group sits at the bottom of the list. Type `support` in the search box to jump straight to it.

![Click plus icon to add actions](/automation-funnels/miscellaneous-automation-actions/add-Actions-3-scaled-2.webp)

The **Create Support Ticket** block appears under **Fluent Support**. Click it to add the action.

![Fluent support action](/automation-funnels/miscellaneous-automation-actions/Fluent-Support-Action-3.webp)

### Create Support Ticket

This action lets you Add a support ticket for contact.  
After selecting this **Action**, a tab will appear on the right-hand side with options to set up your action.

Here, are the Settings of the Create Support Ticket Action

-   **Internal Label**: A name for the action is added automatically so you can find it later. Change it if you like.

-   **Internal Description**: Write a description that will be used as a **Subtitle** in the **Block** **Diagram** in the [Automation Editor](/automation-editor).

-   **Ticket Title** (required): Add the **Title** for the ticket so you can easily find it in **Fluent Support Tickets** section. You can also use [SmartCodes](/smartcodes-in-fluentcrm-email-editor) by clicking the **Three-dot-icon**.

-   **Ticket Description** (required): Add a **Description** or **Ticket Body** (i.e., content you want to add in the ticket). Here, also you can use the [SmartCodes](/smartcodes-in-fluentcrm-email-editor) by clicking the **Add SmartCodes** dropdown arrow.

-   **Default Business Inbox**: Using this option, you can set the default business inbox where the ticket will be created. To learn more about the **Business Inbox** field, read this [Documentation](https://fluentsupport.com/docs/business-inbox/) of Fluent Support.

-   **Default Assigned Agent**: This allows to assign support agent for the tickets that will be created in Fluent Support. To learn more about the **Support Agent/Staff** field, read this [Documentation](https://fluentsupport.com/docs/adding-support-staffs-agents/) of Fluent Support.

-   **Priority (Admin)**: Choose **Normal**, **Medium**, or **Critical**. Only support agents see this priority. To learn more about the **Priority (Admin)** field, read this [Documentation](https://fluentsupport.com/docs/filtering-sorting-searching-tickets/) of Fluent Support.

Once you are done, click the **Save Settings** button to save all your changes.  
You can also **Delete** the action by clicking the **Trash** **Icon** if needed.

>[!Note]
> If the ticket title or description is empty when the action runs, FluentCRM skips the step and the contact moves on to the next one. If the contact isn't a FluentSupport customer yet, FluentSupport creates the customer for the ticket.

![Create support ticket](/automation-funnels/miscellaneous-automation-actions/Create-Support-Ticket-4.webp)
