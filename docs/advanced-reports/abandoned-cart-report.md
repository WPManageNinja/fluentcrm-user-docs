---
title: "Abandoned Cart Report"
description: "Measure cart recovery in FluentCRM with the Abandoned Carts report: recovered, lost, draft, and opt-out revenue, the recovery rate, and per-cart filters."
slug: "abandoned-cart-report"
category: "advanced-reports"
order: 0
---

# Abandoned Cart Report

The **[Abandoned Cart](https://fluentcrm.com/what-is-abandoned-cart/) Reports** dashboard in FluentCRM provides a clear financial overview of your store's recovery efforts. By tracking exactly how much revenue is lost, recovered, or currently in progress, you can measure the ROI of your automated recovery funnels.

>[!Note]
> This feature requires **FluentCRM Pro**. [See what's included →](/how-to-install-upgrade-and-activate-license)

To access these analytics, navigate to **Reports** in the top navbar and select **Abandoned Carts** from the left sidebar.

>[!Note]
> If **Abandoned Carts** does not appear in the **Reports** sidebar, enable the **Abandoned Cart Module** in your settings and turn on at least one store provider there. You also need permission to view automations.

## 1. Revenue Analytics Overview

The dashboard features six key metric cards that provide an immediate summary of your store's recovery performance:

* **Recovered Revenue:** The total value of orders successfully completed after an abandonment trigger.
* **Processing Revenue:** The value of carts where recovery automation is currently active and the user is still within the recovery window.
* **Lost Revenue:** The value of abandoned carts where the recovery sequence has finished without a purchase.
* **Draft Revenue:** The value of carts currently in a "Draft" state, where the customer is still actively adding items but has not yet reached the abandonment threshold.
* **Opt-out Revenue:** Revenue associated with customers who unsubscribed or opted out during the recovery sequence.
* **Recovery Rate:** Recovered carts divided by recovered plus lost carts, as a percentage. Processing, Draft, and Opt-out carts aren't counted. If you have recovered carts but no lost ones, it shows **100%**.


## 2. Real-Time Cart Tracking

Below the revenue summary, the **Abandoned Carts** table provides a granular look at every individual instance of abandonment:

* **Name/Email Search:** Quickly find a specific customer to check their cart status.
* **Automation:** Identifies which specific recovery funnel (e.g., *Cart Abandoned - FluentCart*) is currently handling the contact.
* **Cart Total:** The exact monetary value of the items left in the checkout.
* **Order Status:** Displays the current real-time status of the cart: *Draft* (customer is still on checkout, cut-off not reached), *Processing* (abandoned, recovery automation running), *Recovered*, *Lost*, *Opt-out*, or *Skipped*.
* **Time:** Shows exactly when the abandonment occurred.

>[!Tip]
> A **Skipped** cart passed the cut-off time but FluentCRM didn't start an automation for it. If the cart has a stored note, hover the info icon next to the **Skipped** status to see why, for example *No automation found for this cart based on condition match* or *Under Cool Off Period*. See [Troubleshooting: the automation doesn't start](/abandon-cart-automation#troubleshooting-the-automation-doesn-t-start) for what each reason means and how to fix it.


## 3. Data Filtering and Management

* **Date Range Picker:** In the top right corner, you can filter the entire report by specific dates (e.g., May 04 – May 11) to analyze weekly or monthly performance.
* **Cart Type Filter:** Use the **All Carts** dropdown menu to filter the list by status (*Draft Carts*, *In Progress*, *Recovered Carts*, *Lost Carts*, *Opt-Out Carts*, *Skipped Carts*), making it easy to isolate one group for review.
* **Setup Alerts:** If you do not have an active recovery sequence running, a warning banner will appear at the top of the dashboard with a quick link to set up your automation.

<!-- TODO(screenshots): Abandoned-Report-1-scaled.webp is outdated: the card reads "Optout Revenue" (now "Opt-out Revenue") and the filter reads "All carts" (now "All Carts"). Retake. Update later. -->
![abandoned report 1](/advanced-reports/abandoned-cart-report/Abandoned-Report-1-scaled.webp)


## Customer Details & Cart Insights

Scroll down to the **Abandoned Carts** table to see the individual customers who left items in their carts. Each row shows the customer's name with their email beneath, the **Automation**, the **Cart Total**, the **Order Status**, and the **Time**.

To get a deeper look at what a specific customer intended to buy:

Locate the customer in the list. Go to the **three-dot** icon on the right side of the row and click **View Cart**.

A **Cart Details** dialog opens with the products left in the cart, their quantity, and the individual prices. It also shows the billing and shipping addresses, discount, shipping, tax, order comments, and the recovery URL.


![abandoned report 2](/advanced-reports/abandoned-cart-report/Abandoned-Report-2-scaled.webp)