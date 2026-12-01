---
title: "FluentCRM Onboarding Wizard"
description: "Step through the FluentCRM setup wizard to configure your business profile, create contact segment lists and tags, and complete your installation in just four quick steps."
slug: "fluentcrm-onboarding-wizard"
category: "getting-started-with-audience"
order: 1
---

# FluentCRM Onboarding Wizard

When you activate FluentCRM for the first time, a **Setup Wizard** launches automatically. It walks you through four short steps so your CRM is ready to use right away. You can click **Skip All** at any point and return to configure these options later from the **Settings** menu. Steps 2 and 3 only accept **Next** when you have entered at least one list or tag (see below), so use **Skip All** if you want to bypass them.

## Step 1: Welcome to FluentCRM

The first step, headed **Welcome to FluentCRM 👋**, collects the basic identity information that FluentCRM uses in outgoing emails and compliance footers.

- **Business Name:** Enter the name of your company or brand (e.g., *MyBusiness Inc.*).
- **Logo:** Click **Upload** to add your business logo. This appears in email templates that include a logo placeholder.
- **Full business address:** Provide your full mailing address (street, city, state, zip, country). A physical address is required by anti-spam laws such as CAN-SPAM and GDPR for commercial emails.

When you are done, click **Next** to save and proceed. A confirmation toast (*Business settings have been saved*) appears to confirm the data was stored.

>[!Note]
>This setup is completely optional. It only takes two minutes, but you can skip and come back to customize these options in the **Settings** menu at any time.

![FluentCRM Onboarding Wizard — Step 1, Business Profile](/getting-started-with-audience/fluentcrm-onboarding-wizard/onboarding-step-1.webp)

## Step 2: Contact Lists

Lists are broad groupings that help you segment your audience — for example, *VIP Customers*, *Product Users*, or *WordPress Users*.

Each list has two fields:

| Field | Description |
|---|---|
| **[List name](/manage-contacts)** | A human-readable label for the list (e.g., *Newsletter Subscribers*). |
| **Slug** | A unique, URL-friendly identifier auto-generated from the name, or entered manually. |

- Click **+ Add More** to create additional lists beyond the two default rows.
- Use the trash icon on any row to remove a list before saving.

**Next** needs at least one row with both a name and a slug. Otherwise FluentCRM shows *Please add at least one list*. Click **Next** when you are ready to move on, or **Go Back** to revisit the previous step.

![FluentCRM Onboarding Wizard — Step 2, Contact Segment Lists](/getting-started-with-audience/fluentcrm-onboarding-wizard/onboarding-step-2.webp)

## Step 3: Contact Tags

Tags work similarly to lists but allow more granular filtering. Where a list might group everyone who purchased a product, a tag could identify *Product-X User*, *Influencer*, or *Beta Tester* within that group.

Each tag also has a **Tag Name** and a **Slug** column. The same controls apply:

- Click **+ Add More** to create as many tags as you need.
- Click the trash icon to remove any tag before saving.

As with lists, **Next** needs at least one row with both a name and a slug, or FluentCRM shows *Please add at least one tag*.

> **Pro Tip:** You can always create more lists and tags later from **FluentCRM → Contacts → Tags** and **FluentCRM → Contacts → Lists**. Use this step to set up your most commonly used segments so they are available from day one.

Click **Next** to continue or **Go Back** to edit your lists.

![FluentCRM Onboarding Wizard — Step 3, Contact Tags](/getting-started-with-audience/fluentcrm-onboarding-wizard/onboarding-step-3.webp)

## Step 4: Almost Done

The final step, headed **Almost Done 👍**, brings together a few optional but recommended actions before you complete the installation.

### Recommended Plugins

- **All-in-One CRM Features**: This is FluentCRM itself, already installed and marked *Already Installed*.
- **Sell directly from your CRM**: Install **FluentCart** to sell products, subscriptions and digital downloads. This item appears only when FluentCart is not installed and you can install plugins. Its checkbox is pre-selected.
- **Capture leads with forms**: Install the **Fluent Forms** plugin to add lead-capture forms to your site and automatically sync new submissions as CRM contacts. The checkbox is pre-selected; uncheck it if you prefer to install Fluent Forms separately.

### Usage Data (Optional)

The **Help us make FluentCRM better** section asks for permission to share non-sensitive diagnostic data. **Share Essentials** is a checkbox that is unchecked by default. If you leave it unchecked, clicking **Complete Installation** opens a modal titled **Let's build a better CRM**:

> *"Share diagnostic and usage data to help improve FluentCRM."*

The modal notes that no contact or campaign data is collected. It also states that FluentCRM collects software and site information, including your site administrator email address, and that contact records and campaign contents are not included.

Click **Yes, count me in** to opt in, or **No thanks** to decline. Either button finishes the installation. There is no setting to change this choice later.

![FluentCRM Onboarding Wizard — Step 4, Finish Up](/getting-started-with-audience/fluentcrm-onboarding-wizard/onboarding-step-4.webp)

### Your Email Address

Enter an email address to receive FluentCRM marketing tips and advanced usage guides. This is entirely optional.

<!-- TODO(screenshots): onboarding-step-4-modal.webp is outdated: modal text/box now read "Share diagnostic and usage data to help improve FluentCRM." and "No contact or campaign data collected"; button is "Yes, count me in". Update later. -->
![FluentCRM Onboarding Wizard — Step 4, Usage Data Modal](/getting-started-with-audience/fluentcrm-onboarding-wizard/onboarding-step-4-modal.webp)

Click **Complete Installation** to finish the wizard.

## You're All Set

Once you click **Complete Installation**, FluentCRM displays a confirmation modal: **You're All Set 🥳**

From here you can jump straight into two common first actions:

- **Create a contact**: Add your first contact manually to start building your database.
- **Create a campaign**: Design and send your first broadcast email.

Click **Go to My Dashboard** to dismiss the modal and land on the main FluentCRM Dashboard, where the **Getting Started** checklist on the right sidebar tracks your progress (e.g., *Create a Tag*, *Import Contacts*, *Create a Campaign*).

![FluentCRM Onboarding Complete — You're All Set](/getting-started-with-audience/fluentcrm-onboarding-wizard/onboarding-complete.webp)

## What's Next?

With the wizard complete, here are the recommended next steps:

- [Configure your SMTP and email sending settings](/smtp-bounce-handlers-settings) to ensure reliable email delivery.
- [Import your existing contacts](/migrating-into-fluentcrm) if you are migrating from another platform.
- [Explore the Dashboard](/dashboard-introduction) to familiarize yourself with FluentCRM's reporting and navigation.
