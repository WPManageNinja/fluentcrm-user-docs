---
title: "Ecommerce Conditionals"
description: "A reference of FluentCRM ecommerce conditionals for WooCommerce, EDD, and FluentCart, such as total order count, purchased products, and used coupons."
slug: "ecommerce-conditionals"
category: "automation-funnels"
order: 0
---

# Ecommerce Conditionals
FluentCRM provides several **[Conditionals](/conditional-automation-actions)** for **E-commerce Platforms** like **WooCommerce**, **Easy Digital Downloads**, **FluentCart**, and **AffiliateWP**, allowing you to create conditional checks and take alternative [Actions](/primary-automation-actions) based on those set conditions.

This article will provide detailed information about all **E-commerce** **Conditional Actions** of **FluentCRM Automation**. 

> **Remember**, to use these **E-Commerce Conditionals** you must install and activate all the **E-commerce Plugins** in your website. Additionally, learn the detailed integration process of [WooCommerce](/woocommerce-automation-with-fluentcrm) and [Easy Digital Downloads](/easy-digital-downloads-integration-with-fluentcrm) with FluentCRM.

## All E-commerce Conditionals

To learn how you can use all the **E-commerce Conditionals** in your FluentCRM, follow the steps with screenshots below –

First, go to the **Automation** section from the **FluentCRM Navbar**, and open your **desired** **Automation** by clicking on its title. Or, create a new one by clicking the **+ New Automation.** 

> To learn the process of creating a new automation funnel, read this [Documentation](/automation-editor).

For example, I opened the **List Applied** automation funnel to explain all the **E-commerce Conditionals**.

![Open a desired automation or create new one](/automation-funnels/ecommerce-conditionals/automation-1.webp)

Now, click the **Plus Icon** or hover over it and click the **Conditional Action** option to view all the **E-commerce Conditionals**.

![Click the plus icon or conditional action option](/automation-funnels/ecommerce-conditionals/automation-2.webp)

>[!Note]
> The **Check Condition** block requires **FluentCRM Pro**. [See what's included →](/how-to-install-upgrade-and-activate-license)

Then, the **Check Condition** settings slide in from the right side of the screen.  
The explanation of the following settings is given below:

-   **Internal Label**: Here, a **Name** for the Action will be automatically added so you can easily find it later. You can change it that suit your needs.

-   **Internal Description**: A **description** **of the action** will also be automatically added as a Subtitle. You can also change it suit to your needs.

-   **Add Property**: To add a new condition/s, always click this **Add Property** button. And, to delete any existing condition, always click the **Trash Icon**.

-   **\+ OR Button**: To add condition/s against any existing condition/s, always click the **+ OR** button. Then, the process of adding conditions here is also the same.

Once you are done, click the **Save Settings** button to save all your changes.  
You can also **Delete** the action by clicking the **Trash** **Icon** if needed.

<!-- TODO(screenshots): automation-7.webp is outdated: the Check Condition settings now open in a drawer from the right, with an Internal Label field and an Add Property button. Retake. Update later. -->
![Check condition page with settings options 4.08.39 pm](/automation-funnels/ecommerce-conditionals/automation-7.webp)

Once you click the **Add Property** button, you will get all the **E-commerce Properties** to set the **Parameter** based on the selected property. These are:

1.  WooCommerce
2.  Current WooCommerce order
3.  EDD (Easy Digital Downloads)
4.  FluentCart
5.  AffiliateWP

> To learn the full process of creating a conditional action, read this full [Documentation](/conditional-automation-actions)

**A detailed explanation of the Properties mentioned above is given below –** 

#### 1\. WooCommerce

Here you will get a wide range of **Options** based on the **WooCommerce** property to set the desired **Parameter** for your condition. These are: 

-   Purchased Products
-   Purchased Product Variations
-   Total Order Count
-   Total Order Value
-   Country
-   Is guest?
-   First Order Date
-   Last Order Date
-   Purchased Categories
-   Purchased Tags
-   Used Coupons
-   Specific Product Purchase Times
-   Is a customer?

![WoCommerce property](/automation-funnels/ecommerce-conditionals/automation-3.webp)

#### 2\. Current WooCommerce order

>  **Remember**, the **Current WooCommerce order** property appears only when the automation's trigger is a WooCommerce order or subscription trigger. To learn more about WooCommerce Trigger, read this [Documentation](/fluentcrm-ecommerce-triggers/#woocommerce-triggers).

Here you will get a wide range of **Options** based on the **Current WooCommerce order** property to set the desired **Parameter** for your condition. These are:

-   Total Order Value
-   Products in Order
-   Purchased From Categories
-   Country
-   Shipping Method
-   Payment Gateway
-   Order Status

![Woo current order property](/automation-funnels/ecommerce-conditionals/automation-4.webp)

#### 3\. EDD (Easy Digital Downloads)

Until your EDD customers are synced, the group reads **EDD (Sync Required)** and every option except **Purchased Products** is disabled.

Here you will get a wide range of **Options** based on the **EDD** property to set the desired **Parameter** for your condition. These are:

-   Purchased Products
-   Total Order Count
-   Total Order Value
-   Last Order Date
-   First Order Date
-   Purchased Categories
-   Purchased Tags
-   Used Coupons
-   Is a customer?
-   Valid License *(needs EDD Software Licensing)*
-   Active Subscription *(needs EDD Recurring Payments)*

![Edd property](/automation-funnels/ecommerce-conditionals/automation-5.webp)

#### 4\. FluentCart

Here you will get a set of **FluentCart** options to define your conditional **Parameter**. These are:

- Is a customer?
- Lifetime Value
- Average Order Value
- First Order Date
- Last Order Date
- Products
- Product Variations
- Product Categories
- Used Coupons

With the FluentCart license module turned on, you also get **Active Licenses**, **Active Variation Licenses**, **Expired Licenses**, **Expired Variation Licenses**, and **Has any active license?**.

Use these conditions to segment contacts by purchase status, total spend, average spending behavior, and customer recency.

![FluentCart property](/automation-funnels/ecommerce-conditionals/automation-6.webp)
