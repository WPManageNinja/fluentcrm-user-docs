---
title: "Goals or Benchmark Actions"
description: "Add goals to a FluentCRM automation, set each as an optional or required point, and track link clicks, tag or list changes, and store orders as benchmarks."
slug: "goals-or-benchmark-actions"
category: "automation-funnels"
order: 0
---

# Goals or Benchmark Actions

[FluentCRM](https://fluentcrm.com/) provides several **Goals or Benchmark Actions** to set your goals higher by measuring different aspects, actions, or steps you take in the automation. You can add these Goals / Benchmark actions as secondary additional triggers to any automation at any point and measure these steps to change the behavior of the marketing approach, and tasks, or update your concepts.

For example, You can set a benchmark from your campaign emails by tracking when a user clicks a link or makes a purchase, and then taking actions such as adding them to a new list, applying a tag, or sending a new email sequence.

https://www.youtube.com/watch?v=kxfEHdplr7s&t=

This article will provide detailed information about all the **Goals or Benchmark** [Actions](/primary-automation-actions) of [FluentCRM](https://fluentcrm.com/) **Automation**. 

## All Goals/Benchmark Actions

First, go to the **Automation** section from the **FluentCRM Navbar**, and open your **desired** **Automation** by clicking on its title. Or, create a new one by clicking the **+ New Automation.** 

> To learn the process of creating a new automation funnel, read this [Documentation](/automation-editor).

For example, I opened the **Contact Added to List** automation funnel to explain all the **Goals/Benchmark** actions.

![Open desired automation or create new one](/automation-funnels/goals-or-benchmark-actions/Open-desired-Automation-or-Create-new-one-scaled-1.webp)

Now, click the **Plus Icon**, or just hover over it and click the **Add Action / Goal** option to get all the **Goals/Benchmark Actions**.

![Click plus icon to add actions](/automation-funnels/goals-or-benchmark-actions/add-Actions-scaled-2.webp)

Now, a pop-up page will appear with all the **Goals / Benchmark Action** blocks of **FluentCRM** to choose from.

![All goals or benchmark options](/automation-funnels/goals-or-benchmark-actions/All-Goals-or-Benchmark-Options-3.webp)


### 1\. Order Received in WooCommerce

>[!Note]
> This goal requires **FluentCRM Pro**. [See what's included →](/how-to-install-upgrade-and-activate-license)

This action will run once a new order is placed as processing in WooCommerce. To have this option in your automation, you need to set up WooCommerce on your site before starting the process. After selecting this **Action**, a tab will appear on the right-hand side with options to set up your action.

#### Settings of the Order Received in WooCommerce action:

-   **Internal Label**: Here, a **Name** for the Action will be automatically added so you can easily find it later. You can change it according to your needs.

-   **Internal Description**: A **description** **of the action** will also be automatically added as a Subtitle. You can also change it according to your needs.

-   **Target Products**: This will list all the available products in your store. Select the targeted product you want to track whether purchased or not from this funnel. Leave it blank to run the action for any product purchased.

-   **OR Target Product Categories**: Or, select which **Product Category** (**Single** or **Multiple**) will trigger this automation Funnel. Leave blank to run for all product categories. **Remember**, this trigger will run if a contact matches any one condition in either **Target Products** or **Target Product Categories**.

-   **Purchase Type**: There are three purchase types available for this benchmark action. These are: 
     1.  **Any type of Purchase**: This will include all types of purchases such as first order, second order, or any time the order is placed.
     2.  **Only for First Purchase**: Select this option to apply the benchmark for a first-time buyer. 
     3.  **From 2nd Purchase**: Choose this option for a returning buyer. This option applies to all purchases except the first one made by the contact for the specified product or product category.

-   **Benchmark type**: Choose **[Optional point] Continue without waiting for this goal** to let contacts keep moving through the automation, or **[Required point] Wait for this goal before continuing to the next action** to hold contacts at this step until they meet the goal.

-   **Contacts can enter the automation directly at this point. If enabled, any contact who meets this goal will enter here.** This checkbox has no separate field label. Check it so any contact who meets the goal can enter the automation at this point.

Once you are done, click the **Save Settings** button to save all your changes. You can also **Delete** the action by clicking the **Trash** **Icon** if needed.

![Oder received in WooCommerce](/automation-funnels/goals-or-benchmark-actions/Order-Recieved-in-WooCommerce-4.webp)

### 2\. New Order Success in EDD

>[!Note]
> This goal requires **FluentCRM Pro**. [See what's included →](/how-to-install-upgrade-and-activate-license)

This automation funnel will start once a new order is placed as completed in EDD. To have this option in your automation, you need to set up Easy Digital Downloads on your site before starting the process.

After selecting this **Action**, a tab will appear on the right-hand side with options to set up your action.

> The settings options of this **New Order Success in EDD** benchmark action work the same way as the **Order Received in WooCommerce** action. To learn how to use all the settings, read this [**Section**](/goals-or-benchmark-actions/#settings-of-the-order-received-in-woocommerce-action).

### 3\. Contact Added to List

This automation funnel will start once the selected lists have been applied to a contact. After selecting this **Action**, a tab will appear on the right-hand side with options to set up your action.

#### Settings of the Contact Added to List action:

-   **Internal Label**: Here, a **Name** for the Action will be automatically added so you can easily find it later. You can change it according to your needs.

-   **Internal Description**: A **description** **of the action** will also be automatically added as a Subtitle. You can also change it according to your needs.

-   **Select Lists**: Select the **Lists (single or multiple)** using the dropdown arrow for which you want to trigger this automation funnel. If you do not have any existing Contact List in your FluentCRM, you can directly create one from here by clicking the **Plus** icon.

-   **Run When**: Choose **contact added to any of the selected lists** or **contact added to all of the selected lists**.

-   **Benchmark type**: Choose **[Optional point] Continue without waiting for this goal** to let contacts keep moving through the automation, or **[Required point] Wait for this goal before continuing to the next action** to hold contacts at this step until they meet the goal.

-   **Contacts can enter the automation directly at this point. If enabled, any contact who meets this goal will enter here.** This checkbox has no separate field label. Check it so any contact who meets the goal can enter the automation at this point.

Once you are done, click the **Save Settings** button to save all your changes.  
You can also **Delete** the action by clicking the **Trash** **Icon** if needed.

![List applied goals](/automation-funnels/goals-or-benchmark-actions/List-Applied-goals-5.webp)

### 4\. List Removed

This automation funnel will start once the selected lists have been removed from a contact. After selecting this **Action**, a tab will appear on the right-hand side with options to set up your action.

> The settings options of this **List Removed** benchmark action work the same way as the **Contact Added to List** action. To learn how to use all the settings, read this [**Section**](/goals-or-benchmark-actions/#settings-of-the-contact-added-to-list-action).

### 5\. Tag Applied

This automation funnel will start once the selected tags have been applied to a contact. After selecting this **Action**, a tab will appear on the right-hand side with options to set up your action.

Here are the Settings of the Tag Applied action:

-   **Select Tags**: Select the **Tags (single or multiple)** using the dropdown arrow for which you want to trigger this automation funnel. If you do not have any existing Tags in your FluentCRM, you can directly create one from here by clicking the **Plus** icon in the right corner of the field.

> To learn the use of all the other settings mentioned in the screenshot below, read this [**Section**](/goals-or-benchmark-actions/#settings-of-the-contact-added-to-list-action).

Once you are done, click the **Save Settings** button to save all your changes.

![Tag applied](/automation-funnels/goals-or-benchmark-actions/Tag-Applied-6.webp)

### 6\. Tag Removed

This automation funnel will start once the selected Tags have been removed from a contact.  
After selecting this **Action**, a tab will appear on the right-hand side with options to set up your action.

> The settings options of this **Tag Removed** benchmark action work the same way as the **Contact Added to List** action. To learn how to use all the settings, read this [**Section**](/goals-or-benchmark-actions/#settings-of-the-contact-added-to-list-action).

### 7\. Link Click

This automation funnel will start once a subscriber clicks on this provided link. After selecting this **Action**, a tab will appear on the right-hand side with options to set up your action.

> **Remember**, to use this action, you need to have [FluentCRM Pro Plugin](/how-to-install-upgrade-and-activate-license) installed and activated in your WordPress Site.

Here are the Settings of the Link Click action:

-   **Copy This Link**: FluentCRM will provide a link that you need to use to trigger this benchmark action. If you do not see the link immediately please save the action and it will generate a link for you. Please remember that this works similarly to [Smart Links](/global-smartlinks-settings).

-   **Redirect To**: Place the destination URL where you want the user to be redirected after clicking the link.

>[!Note]
> Email security scanners that open links before the reader does can't complete this goal. Now and then, a reader sees a short page with a **Continue** button before the redirect. One click on it completes the goal. See [Clicks from Email Security Scanners](/global-smartlinks-settings#clicks-from-email-security-scanners).

>  To learn the use of all the other settings mentioned in the screenshot below, read this [**Section**](/goals-or-benchmark-actions/#settings-of-the-contact-added-to-list-action).

Once you are done, click the **Save Settings** button to save all your changes.

![Link click](/automation-funnels/goals-or-benchmark-actions/Link-Click-7.webp)

### 8\. Email Sequence Completed

>[!Note]
> This goal requires **FluentCRM Pro**. [See what's included →](/how-to-install-upgrade-and-activate-license)

This automation funnel will run once a selected email sequence is completed for a contact. After selecting this **Action**, a tab will appear on the right-hand side with options to set up your action.

Here are the Settings of the Email Sequence Completed action:

-   **Select Email Sequences**: Select the [Email Sequence](/email-sequence) (Single or Multiple) from the dropdown that needs to be completed to trigger this benchmark action.

> To learn the use of all the settings mentioned in the screenshot below, read this [**Section**](/goals-or-benchmark-actions/#settings-of-the-contact-added-to-list-action).

Once you are done, click the **Save Settings** button to save all your changes.

![Email sequence completed](/automation-funnels/goals-or-benchmark-actions/Email-Sequence-Completed-8.webp)

### 9\. Order Paid (Payment/Subscription) in FluentCart

This goal runs when a new order is paid in FluentCart. It works with FluentCRM Free. Choose **Target Products** or **Or Target Product Categories** (leave both blank to run for any purchase). **Benchmark type** and the contact-entry checkbox work as described in [Contact Added to List](/goals-or-benchmark-actions/#settings-of-the-contact-added-to-list-action).

### 10\. Order Received in SureCart

>[!Note]
> This goal requires **FluentCRM Pro**. [See what's included →](/how-to-install-upgrade-and-activate-license)

This goal runs when a new SureCart order is placed with the Processing status. Select **Target Products** (leave blank for any product). The other settings work as described in [Contact Added to List](/goals-or-benchmark-actions/#settings-of-the-contact-added-to-list-action).

### 11\. [EDD] Recurring Subscription Active

>[!Note]
> This goal requires **FluentCRM Pro**. [See what's included →](/how-to-install-upgrade-and-activate-license)

This goal runs when an Easy Digital Downloads recurring subscription becomes active. Select **Target Products** (leave blank for any product). The other settings work as described in [Contact Added to List](/goals-or-benchmark-actions/#settings-of-the-contact-added-to-list-action).
