---
title: "General & Dynamic Segments"
description: "Organize FluentCRM contacts with lists, tags and companies, and use Pro dynamic segments that update automatically, such as WooCommerce customers."
slug: "segment-your-audience"
category: "grow-your-audience"
order: 0
---

# General & Dynamic Segments

FluentCRM is a powerful email marketing & automation application that enables its users to market through emails, run automation based on various triggers, and perform different actions. To do this, FluentCRM admins may need to segment the contacts to identify the contacts later while filtering them out and performing bulk actions, selecting them in the campaign setup, or also assigning the specific contacts in automation as below screenshots.

In FluentCRM, segmentation is divided into two primary methods: **General Segments** (Lists and Tags) and **Dynamic Segments**. This article will guide you through the process of using these features to organize your audience.


![contacts fluentcrm 13](/grow-your-audience/segment-your-audience/Contacts-FluentCRM-13.webp)

## General Segments: Lists & Tags

The most fundamental way to segment contacts in FluentCRM is by using Lists and Tags. These are static markers you apply to contacts based on their source or behavior.

### 1. **Lists:** 

Lists are used for broad categorization. For example, you might have lists for "Newsletter Subscribers" or "VIP Customers."

 * Navigate to **Contacts ➜ Lists** to manage them.
 * You can view the total number of contacts and their subscription status at a glance.

 ![lists fluentcrm l](/grow-your-audience/segment-your-audience/Lists-FluentCRM-l.webp)

### 2. **Tags:** 

Tags offer granular internal labeling. A contact can belong to one list but have multiple tags like "Clicked Promo," "Abandoned Cart," or "Webinar Attendee."

 * Navigate to **Contacts ➜ Tags** to create or edit your labels.

![Tags](/grow-your-audience/segment-your-audience/Tags-FluentCRM.webp)

### 3. **Company Segments**

If you have enabled the **[Company Module](/company-module)**, you can segment your audience based on their organizational affiliation. This is essential for B2B marketing.

 * Navigate to **Contacts ➜ Companies**.

This segment allows you to group contacts under a specific business entity.

You can filter contacts by their assigned company, allowing you to send targeted campaigns to everyone working at a specific organization.

![Companies](/grow-your-audience/segment-your-audience/Companies-FluentCRM.webp)

## Dynamic Segments

Dynamic Segments are advanced, real-time filters. Unlike Lists, Tags, or Companies, which are static, Dynamic Segments update automatically as soon as a contact meets your specified criteria.

In FluentCRM v3, **Dynamic Segments** has its own dedicated menu item under **Contacts → Segments** alongside Lists, Tags, and Companies, making it easier to find and manage.

>[!Note]
> Dynamic Segments, both Custom Segments and the built-in types, require **FluentCRM Pro**. [See what's included →](/how-to-install-upgrade-and-activate-license) Without Pro, the **Segments** screen shows an upgrade prompt.

### Built-in Dynamic Segment types (Pro)

In addition to **Custom Segments** (which you build with the filter UI), FluentCRM Pro adds purpose-built segment types that update automatically as integration data changes:

-   **WordPress Users** – subscribed contacts who are also WordPress users.
-   **WooCommerce Customers** – subscribed contacts who are WooCommerce customers.
-   **WooCommerce Active Subscription Customers** – subscribed contacts with an active WooCommerce subscription.
-   **Easy Digital Downloads Customers** – subscribed contacts who are Easy Digital Downloads customers with a purchase.
-   **Paid Memberships Pro Members** – subscribed contacts who are Paid Memberships Pro members.
-   **Active Affiliates (AffiliateWP)** – subscribed contacts who are active AffiliateWP affiliates.

These types have no settings to configure. Each one lists only contacts with the **Subscribed** status.

#### Creating a Dynamic Segment

Go to **Contacts ➜ Segments** and click **+ Create Custom Segment** (or pick one of the built-in types above).

![dynamic segments fluentcrm](/grow-your-audience/segment-your-audience/Dynamic-Segments-FluentCRM.webp)

1. **Name This Custom Segment:** Give your segment a descriptive title.
2. **Filter Logic:** Use AND/OR logic to build complex rules.
3. **Available Filtering Categories:** Contact Data: Filter by email, status, date added, or last activity.
  * **Company Data:** Filter by **Company**, **Company - Industry** or **Company - Type**.
  * **Custom Fields:** Use any custom data points you have created.
  * **Email Activities:** Target contacts who opened or clicked specific links.
  * **WooCommerce/LMS Integrations:** Filter by purchase history, total spend, or course progress.

If you do not put any conditions, all of your contacts available in the FluentCRM will be selected for the Dynamic Segment.

Once you are done with the **Data Selection** and **Conditions** please click on **Create Custom Segment** button on the top right corner. 

![new dynamic segment fluentcrm](/grow-your-audience/segment-your-audience/New-Dynamic-Segment-FluentCRM.webp)

That's all about segmenting contacts in FluentCRM. Dynamic Segments is a powerful feature that selects contacts automatically as your data changes. To get the most out of it, check the [**Advanced Filtering**](/advanced-filter) guide to build precise conditions for your segments.

![Dynamic Segment](/grow-your-audience/segment-your-audience/final-segment.webp)