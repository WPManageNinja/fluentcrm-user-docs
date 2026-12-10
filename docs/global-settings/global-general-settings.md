---
title: "General Settings"
description: "Control date format, WordPress user and contact sync, signup opt-in, role-based tag mapping, and comment and WooCommerce checkout opt-ins in FluentCRM."
slug: "global-general-settings"
category: "global-settings"
order: 0
---

# General Settings

The **General Settings** section in FluentCRM allows you to bridge the gap between your WordPress site and your CRM. It ensures that your user data is synchronized, new signups are captured, and specific actions (like commenting or purchasing) trigger contact creation.

To access these settings, navigate to **FluentCRM Dashboard ➜ Settings ➜ General Settings**.

## Date & Time Format

This setting controls how FluentCRM prints dates on its own screens. Pick the one that reads best for how you work:

- **Relative Time (e.g. 2 hours ago):** Shows how long ago something happened, or how far away it is, such as "2 hours ago" or "in 3 days". This is the default.
- **WordPress Default:** Shows the full date and time using the date and time formats from **Settings → General** in WordPress.

Views that show a date, such as a contact's [FluentCart purchase history](/additional-integrated-contact-overview#fluentcart-purchase-history), follow the option you choose here. Click **Save** after changing it.

## Auto Sync User Data and Contact Data

This feature keeps your WordPress user database and FluentCRM contact list in sync, so both stay updated with the same information.

 * **Enable sync between WordPress user data and FluentCRM contact data:** By checking this, any changes made to a WordPress user's profile (like name or email) will automatically reflect in their FluentCRM contact profile and vice versa.
 * **Delete the FluentCRM contact when the WordPress user is deleted:** If you want to keep your CRM clean, enable this to automatically remove a contact from FluentCRM when their corresponding WordPress user account is deleted.

![crm general autosync](/global-settings/global-general-settings/crm_general_autoSync.webp)

Below is an example screenshot of the WordPress users list that will be synced by this option.

![crm add manger users list 1](/global-settings/global-general-settings/crm_add_manger_users_list-1.webp)

## User Signup Optin Settings

Capture every new member of your site automatically.

 * **Create new contacts in FluentCRM when users register in WordPress:** When this is active, any person who registers on your site is instantly added as a subscriber.
 * **List & Tag Mapping:** You can assign a specific list (**Assign List**) and **Assign Tags** to these new signups. This is crucial for segmenting your audience for future automations or newsletters.

 ![crm general optin](/global-settings/global-general-settings/crm_general_optin.webp)

 * **Double Opt-in:** To maintain GDPR compliance and ensure that contacts are real and valid, you can enable **Enable double opt-in email confirmation**. When this is enabled, FluentCRM will automatically send a confirmation email to new contacts created from WordPress user signups. The user must confirm their subscription through this email before they are marked as **Subscribed**.

 You can customize the content and email body from the [Double Opt-in Settings](/global-double-opt-in-settings). Below is an example of a typical opt-in confirmation email sent to users.

![crm double opt in email](/global-settings/global-general-settings/crm_double_opt_in_email.webp)


## **WP User Role Based Tag Mapping**

>[!Note]
> This section requires **FluentCRM Pro**. [See what's included →](/how-to-install-upgrade-and-activate-license)


This is a powerful way to segment contacts based on their level of access. You can automatically add or remove tags when a user’s WordPress role changes (e.g., from Subscriber to Author).

 * **How it works:** For each role (Administrator, Editor, Customer, etc.), you can define which tags should be added and which should be removed.
 * **Example:** If a user is promoted to "Shop Manager," you can add the "Team" tag and remove the "Customer" tag automatically.

![crm general role mappings](/global-settings/global-general-settings/crm_general_role_mappings.webp)

## **Comment Form Subscription Settings**

Turn your blog commenters into email subscribers by adding a simple checkbox to your WordPress comment form.

1. **Enable Comment Form Subscription:** Check the box for **Create new contacts in FluentCRM when a visitor adds a comment**. This will display a subscription checkbox right below the comment box on your website.

2. **Configure Your Settings:** Once enabled, you can customize how the subscription works:

 * **Checkbox Label for Comment Form:** Enter the text your visitors will see next to the checkbox.
 Example: "Join our newsletter for more tips and updates!"
 * **Assign List & Assign Tags:** Select which list the contact should join and apply specific tags (like "Commenter") to help you identify their source later.
 * **Check the subscription checkbox on the comment form by default:** Check this if you want the box to be ticked by default for every visitor.
 * **Do not show the checkbox if the current user is already subscribed:** This is a "Smart Display" feature. If a visitor is already in your FluentCRM list, the checkbox will stay hidden to keep your form clutter-free.
 * **Enable double opt-in email confirmation:** Turn this on to send a verification email to the user before they are officially subscribed. This is highly recommended for GDPR compliance and list health.


![crm general comment](/global-settings/global-general-settings/crm_general_comment.webp)

Below is an example of how the Checkbox is shown to the user.

![crm general comment subscription](/global-settings/global-general-settings/crm_general_comment_subscription.webp)


## WooCommerce Checkout Subscription Field

>[!Note]
> This section requires **FluentCRM Pro**. [See what's included →](/how-to-install-upgrade-and-activate-license) It appears only when WooCommerce is active. Without Pro, FluentCRM shows an upgrade card in its place.

Turn your customers into subscribers during the checkout process. This feature adds a subscription checkbox to your WooCommerce checkout page, allowing you to capture leads while they are making a purchase.

1. **Enable Checkout Subscription:** Check the box for **Add a subscription checkbox to the WooCommerce checkout page**. This will place a signup option directly on your checkout form, making it easy for customers to join your list.

2. **Configure Your Settings:** You can fully customize how this field appears and functions:

 * **Checkout Checkbox Label:** Customize the text that appears next to the checkbox on the checkout page. Example: "Yes, I'd like to receive exclusive offers and updates via email!"
 * **Assign List & Assign Tags:** Choose which list the customer should be added to and assign specific tags (e.g., "Customer" or "Store Buyer") to track their purchase behavior.
 * **Check the checkout page checkbox by default:** If enabled, the checkbox will be automatically ticked when the customer lands on the checkout page.
 * **Do not show the checkbox if the current user is already subscribed:** This "Smart Display" feature hides the checkbox if the customer is already a contact in your FluentCRM list, ensuring a cleaner checkout experience.
 * **Automatically fill checkout fields with the current contact's details:** Pre-fills the checkout form for a known contact.
 * **Enable double opt-in email confirmation:** If active, customers will receive a confirmation email to verify their subscription before being marked as "Subscribed" in your CRM.


![crm general woocommerce checkout](/global-settings/global-general-settings/crm_general_woocommerce_checkout.webp)

Below is an example of how the Checkbox is shown to the user at checkout.

![crm checkout field](/global-settings/global-general-settings/crm_checkout_field.webp)


That's all! Enjoy FluentCRM in your Business automation and email marketing campaigns.