---
title: "Abandoned Cart Settings"
description: "Configure FluentCRM abandoned cart tracking for WooCommerce and FluentCart, including drivers, cart timing, GDPR consent, and user roles to exclude."
slug: "abandoned-cart-settings"
category: "global-settings"
order: 0
---

# Abandoned Cart Settings

With FluentCRM, you can automate the recovery of [abandoned carts](https://fluentcrm.com/what-is-abandoned-cart/) from both **WooCommerce** and **FluentCart**. This article walks you through every setting on the Abandoned Cart Settings page – timing rules, GDPR consent, audience segmentation, and the per-driver options for WooCommerce and FluentCart. To use the feature, make sure either WooCommerce or FluentCart is installed and activated.

https://youtu.be/w_5CKt1sJv4

## Access the Abandoned Cart Settings

Go to FluentCRM and click on **Settings** from the navbar. In the left sidebar, select **Abandoned Cart Settings**.

To enable the Abandoned Cart feature, check the box labeled **Enable Abandoned Cart Module**.

![abandon cart settings fluentcrm 1](/global-settings/abandoned-cart-settings/Abandon-Cart-Settings-FluentCRM-1-scaled.webp)

### Drivers (WooCommerce / FluentCart)

In v3, abandoned-cart tracking is driver-based. FluentCRM has two drivers:

-   **WooCommerce driver** – tracks WooCommerce classic cart and block-based checkout. It comes with **FluentCRM Pro**.
-   **FluentCart driver** *(new)* – tracks FluentCart carts. Bundled with FluentCRM core (free).

If both plugins are installed, FluentCRM enables both drivers and you'll see two configuration sections on this page – one per driver. If only one of WooCommerce or FluentCart is active, only that driver's section is shown.

### WooCommerce Specific Settings

>[!Note]
> The WooCommerce driver requires **FluentCRM Pro**. [See what's included →](/how-to-install-upgrade-and-activate-license)

If you Enable Abandoned cart Feature for WooCommerce, you have access to these specific recovery and exclusion controls:

The option **Mark Cart as Recovered when WooCommerce Order Status Changes to** _Pending payment, On hold, Processing,_ and _Completed_ specifies the conditions under which an abandoned cart will be considered recovered.

The list shows your store's order statuses except refunded, failed, cancelled, and checkout-draft, so on a default store you see Pending payment, Processing, On hold, and Completed. This means that when the status of an order in WooCommerce changes to any of the listed statuses (for example Pending payment, On hold, Processing, or Completed), FluentCRM will mark the previously abandoned cart as recovered. This helps in tracking successful recoveries and stops further recovery actions for that cart.

![abandon cart settings for woocommerce](/global-settings/abandoned-cart-settings/Abandon-Cart-Settings-woocommerce.webp)

### FluentCart Specific Settings

If FluentCart is installed, a parallel section appears for the FluentCart driver. The same idea applies – pick the order statuses that should mark a captured cart as recovered.

The option **Mark Cart as Recovered when FluentCart Order Status Changes to** offers **Completed**, **Processing**, and **On Hold**. **Completed** and **Processing** are selected by default. Once a FluentCart order moves into one of the selected statuses, FluentCRM marks the corresponding abandoned cart as recovered, stops any in-flight recovery automations, and (optionally) removes the temporary abandoned-cart lists/tags.

>[!Note]
> The FluentCart driver lives in FluentCRM core – no additional add-on is required. If you want a step-by-step automation walkthrough specific to FluentCart, see [FluentCart Abandon Cart Automation](/fluentcart-abandon-cart-automation).

## **Timing Configuration** 

>[!Note]
> FluentCRM tracks a cart from the **checkout page**, once a billing email is available (prefilled for logged-in customers, typed in by guests). Adding a product to the cart without opening checkout doesn't create a cart record. See [When a cart counts as abandoned](/abandon-cart-automation#when-a-cart-counts-as-abandoned).

In the Abandoned Cart Settings you will get some options for the Abandoned Automation. 

 * **Cart Abandoned Cut-off Time:** How many minutes of inactivity before FluentCRM treats a cart as abandoned. The countdown starts from the customer's last activity on the checkout page, and a scheduled task that runs every five minutes picks up carts that have passed the cut-off, so the automation can start up to five minutes after the time you set here.
 * **Mark as Lost After:**  In abandoned cart this setting refers to the duration after which an abandoned cart is considered lost if the customer has not completed the purchase within that time frame.
 * **Cool-off Period:** The Cool-off period for abandoned cart tracking defines how many days customers who have made a purchase will be excluded from abandoned cart follow-ups. This prevents them from receiving such emails for the specified number of days after their purchase.
 * **Status for New Contacts:** In the FluentCRM plugin's abandoned settings, Status for New Contacts refers to the default status assigned to new contacts who are added to your CRM system when they abandon a cart. This status helps categorize and manage these contacts for follow-up and marketing activities.

### GDP Consent

The **GDPR Consent** option ensures compliance with GDPR by informing customers that their email and cart data will be saved and used to send abandoned cart reminders. This helps maintain transparency and obtain consent for data usage. Also, you can set a GDPR consent message for the users from here. 

![abandon cart settings fluentcrm 2](/global-settings/abandoned-cart-settings/Abandon-Cart-Settings-FluentCRM-2-scaled.webp)

### Disable Tracking for User Roles

**Disable Tracking for User Roles** allows you to exclude certain user roles from being tracked for abandoned cart activities. This means that users with specified roles (e.g., administrators, editors) will not have their cart actions monitored or recorded for abandoned cart purposes.

![abandon cart settings fluentcrm](/global-settings/abandoned-cart-settings/Abandon-Cart-Settings-FluentCRM.webp)

## Abandoned Cart Settings

The **Abandoned Cart Settings** section lets you automatically organize contacts based on their cart activity. Here, you can choose specific Lists or Tags that will be added to a contact when their cart is marked as Abandoned or Lost.

 * **Add Lists When Cart Is Abandoned:** Select the lists that will be added when a cart is marked as abandoned. These lists will be removed automatically if the customer completes the purchase.
 * **Add Tags When Cart Is Abandoned:** Choose tags that will be added to contacts when their cart becomes abandoned. These tags will also be removed automatically after a successful order.
 * **Add Lists When Cart Is Lost:** Select lists to add when a cart is marked as lost. These will be removed if the customer later completes the order.
 * **Add Tags When Cart Is Lost:** Choose tags that will be applied when a cart is considered lost and removed automatically after a successful purchase.

Each option includes a dropdown to select existing lists or tags, and a **plus (+)** button to quickly create a new one if needed.

![abandon cart settings fluentcrm 6](/global-settings/abandoned-cart-settings/Abandon-Cart-Settings-FluentCRM-6.webp)

Once all done, click the **Save** button to apply all the changes you’ve made.

>[!Note]
> **Compatibility:** The WooCommerce driver supports both the **Classic Cart** and the **block-based checkout**. The FluentCart driver supports the standard FluentCart checkout. If you only see one section on this page, confirm both plugins are installed and activated.

## Related reading

-   [Abandon Cart Automation (WooCommerce)](/abandon-cart-automation)
-   [FluentCart Abandon Cart Automation](/fluentcart-abandon-cart-automation)
-   [Abandoned Cart Report](/abandoned-cart-report)
