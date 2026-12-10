---
title: "WooCommerce Subscription Triggers"
description: "Set up the five WooCommerce Subscriptions triggers in FluentCRM Pro to act when a subscription activates, renews, fails to renew, is cancelled, or expires."
slug: "woocommerce-subscription-triggers"
category: "automation-funnels"
order: 0
---

# WooCommerce Subscription Triggers

FluentCRM Pro includes five **Triggers** for **WooCommerce Subscriptions**, so you can start an automation when a subscription starts, renews, fails to renew, is cancelled, or expires.

## Requirements

These triggers are built into **FluentCRM Pro**. There is no separate FluentCRM add-on to install. They appear once the **[WooCommerce Subscriptions](https://woocommerce.com/products/woocommerce-subscriptions/)** extension is installed and active on your site, alongside WooCommerce itself.

>[!Note]
> This feature requires **FluentCRM Pro**. [See what's included →](/how-to-install-upgrade-and-activate-license)

>[!Warning]
> WooCommerce Subscriptions is a paid extension sold by WooCommerce. If it isn't active, the subscription triggers don't appear in the automation editor.

## WooCommerce Subscription Triggers in FluentCRM

With WooCommerce Subscriptions active, go to the **Automation** section from the **FluentCRM Navbar**, and click on the **\+ New Automation** button. 

<!-- TODO(screenshots): automation-2.webp is outdated if it shows the old button label; the button now reads New Automation. Update later. -->
![existing or new automatiton in fluent crm](/automation-funnels/woocommerce-subscription-triggers/automation-2.webp)

Once you click **New Automation**, the **Create an Automation** dialog opens on the trigger picker. (To start from a ready-made funnel, click **Pre-built Templates** instead.) Click **WooCommerce** in the left sidebar and you will find five subscription triggers alongside the WooCommerce order triggers:

-   Subscription activated
-   Renewal Payment Received
-   WooCommerce Subscription Canceled
-   Renewal Payment Failed
-   Renewal Subscription Expired

Once you select your desired Subscription Trigger, click **Continue** to create the automation and open the editor. 

<!-- TODO(screenshots): woo-subscription-triggers-3.webp is outdated if it shows the old create dialog and trigger names; retake the WooCommerce category. Update later. -->
![automations woocomerce](/automation-funnels/woocommerce-subscription-triggers/woo-subscription-triggers-3.webp)

**A detailed explanation of the Triggers mentioned above is given below –** 

### Subscription activated

This automation funnel will start once a WooCommerce subscription starts or changes to active. Once you select this trigger, a pop-up will appear with options to manage your funnel.

#### **A brief explanation of the options in the screenshot is given below:**

-   **Automation Name**: Provide a **Name** for the **Automation** so that you may find it later easily.
-   **Internal Description**: Write a description that will be used as a **Subtitle** in the **Block** **Diagram** in the [Automation Editor](/automation-editor/#automation-editor).
-   **Contact Status**: Choose the status for the customer's contact if they aren't in FluentCRM yet. Selecting **Pending** sends a double opt-in email to new contacts. To learn more, see [Contact Status](/fluentcrm-contacts-status).
-   **Target Products**: Select the **Products** for which this automation will run. Otherwise, **leave** this field **Blank** if you want this funnel **to** **run for all products**.
-   **Allow this event to restart the automation for the same contact**: Check this option if you want the **automation to run multiple times** for the contact that triggers the automation. It sits under the **Conditions** heading.
-   **Also restart when a paused subscription is resumed**: Applies only when the restart checkbox is on. It restarts the automation when an on-hold subscription goes back to active without a renewal payment. Renewals and recovered payments never restart it.

Once you are done, click the **Save Settings** button to save all your changes.

### Renewal Payment Received

This automation funnel will start when a recurring payment is received for a subscription.  
After selecting this trigger, a pop-up will appear with the same options as the Subscription Activated Trigger Options for managing your funnel.

Once you are done, click the **Save Settings** button to save all your changes.

### WooCommerce Subscription Canceled

This funnel will start when a WooCommerce Subscription is canceled. After selecting this trigger, a pop-up will appear with the same options as above, except the extra **Also restart when a paused subscription is resumed** checkbox, which only Subscription activated has.

Once you are done, click the **Save Settings** button to save all your changes.

### Renewal Payment Failed

This automation funnel will start when a payment is failed for a subscription.  
After selecting this trigger, a pop-up will appear with the same options as the Subscription Activated Trigger Options for managing your funnel.

Once you are done, click the **Save Settings** button to save all your changes.

### Renewal Subscription Expired

This automation funnel will start when a subscription expires.  
After selecting this trigger, a pop-up will appear with the same options as the Subscription Activated Trigger Options for managing your funnel.

Once you are done, click the **Save Settings** button to save all your changes.
