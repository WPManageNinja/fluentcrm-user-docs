---
title: "FluentCart Abandon Cart Automation"
description: "Recover lost FluentCart sales with the FluentCRM Cart Abandoned trigger, including tracking settings, the recovery flow, and differences from WooCommerce."
slug: "fluentcart-abandon-cart-automation"
category: "automation-funnels"
order: 0
---

# FluentCart Abandon Cart Automation

With FluentCRM, you can recover lost sales from [**FluentCart**](https://fluentcart.com/) just like you would from WooCommerce – with a built-in **Cart Abandoned** trigger, audience segmentation through tags and lists, and personalised email sequences. The FluentCart driver ships with **FluentCRM core** (free), so no extra add-on is required.

This article walks you through configuring the FluentCart abandoned-cart settings, building the recovery automation, and tracking results.

Make sure **FluentCart** and **FluentCRM** are installed and activated before you continue.

## Enable Abandoned Cart in global settings

Before you build **FluentCart** abandoned-cart automations, turn on abandoned-cart tracking in FluentCRM:

1. In the WordPress admin, open **FluentCRM → Settings → Abandoned Cart Settings**.
2. Turn **on** the **Enable Abandoned Cart Module** toggle.
3. In the **FluentCart** section, check **Enable Abandoned cart feature for FluentCart**.
4. Choose which order statuses should mark a cart as **recovered** (for example **Processing** and **Completed**, depending on your store).
5. Click **Save** (top right).

For every option on this screen, see [Abandoned Cart Settings](/abandoned-cart-settings).

![Abandoned Cart Settings](/automation-funnels/fluentcart-abandon-cart-automation/enable-abandoned-cart-1.webp)

## How FluentCart Abandoned-cart Tracking Works

Once the FluentCart driver is enabled:

1. A visitor adds one or more products to their FluentCart cart and provides their email address on the checkout page. FluentCRM tracks FluentCart carts only on the checkout page and captures the checkout form data; there is no popup capture.
2. If they leave without completing checkout, FluentCRM marks the cart as **Abandoned** after the configured cut-off time.
3. FluentCRM applies any **Lists** or **Tags** you mapped in Abandoned Cart Settings.
4. Your **Cart Abandoned - FluentCart** automation kicks in and sends recovery emails.
5. If the customer completes the order, FluentCRM marks the cart as **Recovered** and (optionally) removes the temporary lists/tags.

## Build the Recovery Automation

Go to **FluentCRM → Automations** and click **New Automation**.

For this walkthrough, pick the trigger yourself instead of loading a template from **Pre-built Templates**.

### Step 1 – Choose the FluentCart trigger

In the **Create an Automation** window, select **FluentCart** from the trigger sidebar, choose the **Cart Abandoned - FluentCart** trigger and click **Continue**. FluentCRM creates the automation and opens the editor, where you can set the title in the **Automation Name** field.


![Build the Recovery Automatiion](/automation-funnels/fluentcart-abandon-cart-automation/abandoned-cart-template-2.webp)

### Step 2 – Configure trigger settings

A side panel opens with the automation settings:

-   **Priority** – Used when more than one automation could match the same cart. Higher numbers are evaluated first.
-   **Run the Automation Action Even if Contact Status is Not in Subscribed Status** – Toggle on to send recovery emails even to non-subscribed contacts (recommended for cart recovery, since you have a legitimate-interest basis for the email).
-   **Skip this automation if the contact is already active in it** – Keeps a single contact from running through the same recovery flow twice.
-   **Only Run this Automation for Subscribed Contact** – The opposite of the toggle above – use it if you want to be conservative.

Click **Add Property** if you want to constrain the automation to specific products, cart values, or customer tags. The **Cart Data** group lets you check **Cart Total**, **Cart Items Count**, **Cart Items** and **Cart Items Categories**.

>[!Note]
> Conditions on this trigger require **FluentCRM Pro**. [See what's included →](/how-to-install-upgrade-and-activate-license) Without Pro, the conditions area shows "FluentCRM Pro plugin is required to use the conditional logic for this trigger." The trigger itself works in FluentCRM Free.

Click **Save Settings**.


![Configure Trigger](/automation-funnels/fluentcart-abandon-cart-automation/cart-abandoned-3.webp)

### Step 3 – Design the recovery flow

Drop in **Wait** steps and **Send Email Action** steps to build a sequence like:

| Step | Purpose |
|---|---|
| Wait 1 hour | Don't be pushy – give the customer time to come back on their own. |
| Send Email | Friendly reminder, with a one-click checkout link. Use the `##ab_cart_fluent_cart.recovery_url##` smart code (**Cart Recovery URL**). |
| Wait 23 hours | Cool-off before the next nudge. |
| Send Email | Add a discount or social proof. |
| Wait 2 days | Final pause. |
| Send Email | Last reminder before the cart is marked **Lost**. |

Use [Smart Codes](/smartcodes-in-fluentcrm-email-editor) to drop product names, totals, and the recovery link into your emails.

### Step 4 – Activate

Once the flow looks right, switch the automation to **Published** with the toggle in the top-right header (it reads **Draft** or **Published**).

![Automation Enable](/automation-funnels/fluentcart-abandon-cart-automation/published-automation-4.webp)


## Track recovery performance

The **Abandoned Cart Report** at **FluentCRM → Reports → Abandoned Carts** breaks down both WooCommerce and FluentCart performance:

-   Total carts captured, recovered, and lost.
-   Recovery rate (%) per driver.
-   Top recovery campaigns and their attributed revenue.

See [Abandoned Cart Report](/abandoned-cart-report) for a full walkthrough.

## Differences from the WooCommerce flow

If you've used the WooCommerce abandoned cart flow before, the FluentCart version is almost identical with two small differences:

-   The trigger lives under the **FluentCart** category in the trigger sidebar (not WooCommerce).
-   The **Mark as Recovered** condition uses FluentCart order statuses (**Completed**, **Processing**, **On Hold**; **Completed** and **Processing** are selected by default) rather than WooCommerce statuses. You can configure this in [Abandoned Cart Settings](/abandoned-cart-settings).

## Related reading

-   [Abandon Cart Automation (WooCommerce)](/abandon-cart-automation)
-   [Abandoned Cart Settings](/abandoned-cart-settings)
-   [FluentCart Integration with FluentCRM](/fluentcart-integration-with-fluentcrm)
