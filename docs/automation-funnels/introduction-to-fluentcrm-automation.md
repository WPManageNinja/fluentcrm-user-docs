---
title: "Introduction to FluentCRM Automation"
description: "Start here for FluentCRM automation basics: how triggers, actions, and goals fit together, plus a tour of the Automations dashboard and activity log."
slug: "introduction-to-fluentcrm-automation"
category: "automation-funnels"
order: 0
---

# Introduction to FluentCRM Automation

Imagine having a marketing assistant who works 24/7—welcoming new subscribers, recovering abandoned carts, and sending the right emails at exactly the right time. That is exactly what FluentCRM Automations do for your WordPress site.

An Automation Funnel is a smart, background workflow. When a user takes a specific action (like buying a product or joining a list), FluentCRM automatically triggers a sequence of tasks (like sending emails or updating user profiles) without any manual work from you.

This guide will give you a complete tour of the Automation Dashboard and explain the core building blocks you need to get started.

## The Building Blocks of Automation

Before you build your first funnel, it helps to understand the four basic elements that make up every automation in FluentCRM:

* **Triggers ("When this happens..."):** The starting line. An automation remains completely paused until a Trigger fires. Examples: A user submits a form, a tag is applied, or an order is completed.
* **Actions ("...Do this"):** The tasks FluentCRM performs after the trigger fires. Examples: Send a Welcome Email, Wait 3 Days, or Add to a VIP List.
* **Goals / Benchmarks ("Jump ahead if..."):** These are smart shortcuts. If a user achieves a Goal (like buying the product you are promoting) while they are in the middle of an email sequence, FluentCRM will instantly pull them out of that sequence and move them to the next step so they don't get irrelevant emails.
* **Conditionals ("Check if..."):** These are the crossroads of your funnel. They split your audience down different paths based on their data. Example: If the user is from Canada, send Email A. If they are from the US, send Email B.

## A Tour of the Automations Dashboard

FluentCRM features a clean, modern command center for all your workflows. To access it, simply click on **Automations** in the top navigation bar of your FluentCRM dashboard.

The top of the screen has two links, **Automations** and **All Activities**. Labels and import live in the **More actions** dropdown next to the **New Automation** button.

<!-- TODO(screenshots): automation-1.webp is outdated: the screen has Automations / All Activities links and a More actions dropdown, not Funnels/Activities/Manage Labels tabs. Retake. Update later. -->
![Automation Dashboard](/automation-funnels/introduction-to-fluentcrm-automation/automation-1.webp)

### 1. The Automations List (Your Main Workspace)

This is your default view. It lists every automation funnel you have created.

* **Search & Filter:** Use the search bar (**Search by title or trigger key**) to find a funnel by its name or trigger. Click the filter icon to narrow the list by **List**, **Tag**, **Label** or **Status**.
* **Stats:** The **Stats** column shows the total number of contacts in the funnel, plus a timer badge for contacts that are still in progress.
* **Pause/Run:** Use the toggle in this column to turn a funnel on (Published) or off (Draft).
* **Row menu:** Click the **Three Dots (⋮)** to open **Reports** (published funnels only), **Duplicate**, **Apply Labels**, **Export** or **Delete**. Click the funnel's title to open it in the editor. You can also open the funnel's reports from the count in the **Stats** column.

### 2. All Activities (Live Tracking)

Ever wonder what FluentCRM is doing behind the scenes right now? **All Activities** is your live control room.

* It provides a running log of the automated actions happening on your site.
* You can see which contact is being processed, which action is running (for example, waiting for a delay or sending an email), and its current status.
* Use the **Status** dropdown to show **All**, **Active**, **Completed**, **Canceled** or **Pending** activities.

### 3. Manage Labels (Stay Organized)

As your business grows, you might end up with dozens of automations. Labels keep your dashboard clutter-free.

* Open the **More actions** dropdown and click **Manage Labels**. In the drawer that opens, click **Create New Label** to create a category (for example, "Lead Generation" or "LMS Courses") and give it a color.
* Once created, you can attach these labels to your funnels on the main dashboard to keep everything organized.

## How to Create a New Automation

Ready to build? Starting a new automated workflow takes a few clicks.

1.  Click the **New Automation** button in the top right corner of the dashboard.
2.  The **Create an Automation** window opens on the trigger list. Search for a trigger in the **Search triggers** box, or browse the groups (CRM, WooCommerce, WordPress, and so on), pick one and click **Continue**.
3.  Prefer a ready-made workflow? Click **Pre-built Templates** at the bottom of the sidebar, browse the templates and click one to load it.

> **Pro Tip:** Even if you use a pre-built template, you can always add, delete, or modify the steps inside the visual Automation Editor to perfectly match your business needs.

## Video Walkthroughs

If you prefer to learn by watching, these videos cover the key parts of building automations in FluentCRM:

### FluentCRM Automation Overview

https://youtu.be/XfhtNmXh7Bs?si=uMlI5jvUiNHZzmvs

### Building Your First Automation Funnel

https://youtu.be/AS9os42uozk?si=D3_yynSbNZgrUz2n

### Using Conditional Actions

https://youtu.be/wPFdx5vXfSA?si=tRZ-V0zmpDHQyHVl

### WooCommerce Automation Walkthrough

https://youtu.be/Q35Yzm-bMpA?si=wtBAAFwNl4Uijhkp

### Email Sequence Inside an Automation

https://youtu.be/n_efMvc2e08?si=jXAkA2df7VIgWFTi
