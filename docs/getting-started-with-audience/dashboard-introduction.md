---
title: "Introduction to FluentCRM Dashboard"
description: "A tour of the FluentCRM dashboard covering the stat cards, Contact Growth chart, sales and email performance widgets, quick links, and recent activity."
slug: "dashboard-introduction"
category: "getting-started-with-audience"
order: 0
---

# The FluentCRM Dashboard

The FluentCRM Dashboard serves as the central command center for your email marketing and customer relationship management activities. It provides a real-time, high-level overview of your marketing health, subscriber growth, and campaign performance.

## Overview of the FluentCRM Dashboard

The dashboard is designed to provide actionable insights at a glance, allowing you to monitor the most critical aspects of your marketing funnels without digging through complex menus.

### 1. Welcome line and key metrics

At the top of the dashboard you’ll see a personalized greeting (for example, **Good morning** with your name) and a short **Welcome to FluentCRM** line. Directly under that, four stat cards summarize your current standing. A fifth card, **Pending Emails**, appears whenever any campaign emails are pending, scheduled or processing.

* **Active Contacts:** The total number of unique, subscribed individuals currently in your database.
* **Campaigns:** The total number of broadcast email campaigns you have created.
* **Emails Sent:** The cumulative number of individual emails delivered to your contacts.
* **Active Automations:** The number of automated marketing funnels currently “Live” and processing contacts.

### 2. Contact Growth chart

The card title is a dropdown that reads **Contact Growth** by default. Open it to switch the chart to **Email Sending Stats**, **Email Open Stats** or **Email Link Click Stats**. A **date range** control in the header (for example, a start–end span within a month) limits the data shown.

The notes below describe the **Contact Growth** view.

* **Two series:** **By Date** (typically the orange line) shows sign-ups or activity per day; **Cumulative** (typically the purple line) shows running total growth. You can use the chart legend to focus on one or both.
* **Dual vertical axes:** The left axis usually scales daily or per-date values; the right axis scales the cumulative total, so both curves stay readable on one chart.
* **Tooltips:** Hover a point on the chart to see exact **By Date** and **Cumulative** numbers for that period.

### 3. Right sidebar

The column on the right stacks several widgets.

#### Sales summary

When your site is connected to a store or revenue tracking, you may see a **Sales** block with figures such as sales today and this month, plus **Earnings** for today, the current month, and all time. If you do not use that integration, this block may be hidden or empty.

>[!Note]
> The WooCommerce and Easy Digital Downloads sales figures require **FluentCRM Pro**. [See what's included →](/how-to-install-upgrade-and-activate-license)

#### Email Performance

Use the period button in the widget header to choose **30 Days** (the default), **60 Days**, **90 Days** or **All Time**. This widget summarizes deliverability and engagement for the period you pick, often as **color-coded progress bars**:

* **Sent:** Total emails sent and share of the total.
* **Delivered:** Messages accepted by recipients’ mail servers (distinct from “Sent” when some sends do not complete delivery).
* **Opened:** Average or share opened—useful for subject line and content relevance.
* **Clicked:** Engagement on links and CTAs in your emails.
* **Bounced:** Failed deliveries; keeping this low helps protect sender reputation.

#### Quick Links

Shortcuts to common screens: **Contact Segments**, **Recurring Campaigns**, **Email Sequences**, **MCP for AI Agents**, **Documentation** and **Video Tutorials (Free)**.

>[!Note]
> **Recurring Campaigns** and **Email Sequences** require **FluentCRM Pro**. [See what's included →](/how-to-install-upgrade-and-activate-license) Without Pro, those links open a **Pro Feature** prompt.

#### Getting Started

Until you finish all five tasks, a **Getting Started** checklist sits in the sidebar with a progress count (for example, 2 of 5 done). The tasks are **Create a Tag**, **Import Contacts**, **Create a Campaign**, **Create an Automation** and **Create a Form**.

#### Email Delivery

An **Email Delivery** card offers a **Set Up FluentSMTP** button for configuring how your site sends email.

<!-- TODO(screenshots): fluentcrm-dashboard.webp is outdated: chart card title reads Subscribers Growth (now Contact Growth), button reads View All (now View all), no Getting Started checklist or Email Delivery card. Update later. -->
![FluentCRM Dashboard](/getting-started-with-audience/dashboard-introduction/fluentcrm-dashboard.webp)

## Recent Activity Sections

The lower part of the dashboard surfaces your latest marketing activity.

### Recent Campaigns

See your five latest sent (archived) campaigns with quick stats (such as sent, opened, and clicked counts where shown) and **Open rate**. Drafts and scheduled campaigns do not appear here. Use **View all** to open the full campaign list.

### Recent Contacts

A quick-view list of the five newest contacts with the **Subscribed** status. It shows their name and email address.

### Active Automations

This list highlights automations that are running, such as abandoned-cart flows or triggers when someone joins a list or tag. Use it as a shortcut into the automation builder when you need to adjust a live funnel.
