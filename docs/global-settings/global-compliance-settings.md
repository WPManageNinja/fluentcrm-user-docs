---
title: "Compliance"
description: "FluentCRM privacy and GDPR options, including IP anonymization, deleting contacts with their WordPress user, one-click unsubscribe, Gravatar, and tracking."
slug: "global-compliance-settings"
category: "global-settings"
order: 0
---

# Compliance

FluentCRM helps you with data protection and other compliance issues by offering specific settings to add to your Privacy Policy. This article will guide you through the process of using the Compliance settings option in FluentCRM.

## Compliance Settings


First, go to **Settings** from the top right corner of the **FluentCRM Navbar** and click the **Compliance Settings** option. 

## Managing Compliance Settings

Once you are in the **Compliance settings** page, you will see several options to help you manage data privacy. Below is a detailed breakdown of each setting:

Each option is an **Enable** / **Disable** dropdown, except the tracking options, which also offer **Anonymous Tracking**.

#### 1. Anonymize IP addresses in activity logs

FluentCRM records IP addresses in contact activity logs. Set this option to **Enable** and FluentCRM removes the last octet of the IP address before storing it, so the logs no longer hold a full, identifiable address.

#### 2. Delete the contact when the corresponding WordPress user is deleted

Maintaining a clean database is essential for compliance. When this is set to **Enable**, FluentCRM automatically removes the contact record whenever the corresponding WordPress user is deleted from your site.

#### 3. Match WordPress users to contacts only by a confirmed email address

Some sites let users change their own email address without a confirmation email. With this set to **Enable**, FluentCRM does not use such an address to find or link the user's contact until they reset their password. Set it to **Disable** to match users by any email address they set.

#### 4. Include Contact Info in the WordPress Personal Data Export

WordPress has a built-in tool for exporting personal data upon a user's request. Enabling this setting ensures that FluentCRM contact data (like tags, lists, and activity) is included in that official WordPress data export file.

#### 5. Enable one-click unsubscribe (no feedback requested)

This feature streamlines the user experience for those wishing to opt out.

 * **If Enabled:** When a user clicks the unsubscribe link in your email, they are unsubscribed immediately without being redirected to a feedback or survey page.
 * **If Disabled:** Users may be asked to provide a reason for unsubscribing, providing you with valuable feedback for your campaigns.

#### 6. Enable Gravatar Service

Allows FluentCRM to fetch profile images from the Gravatar service based on contact email addresses. When it is on, **Use Gravatar fallback image** appears and lets you show a default Gravatar image when a contact has no profile photo.

#### 7. Email Open Tracking and Email Click Tracking

Each of these has three choices: **Enable**, **Anonymous Tracking** or **Disable**.

 * **Anonymous Tracking** for clicks counts clicks in total instead of per contact, and anonymizes the IP address saved with the contact's activity. Smart links keep working.
 * **Disable** for opens removes open rates from email reports.
 * **Disable** for clicks removes click rates from email reports. Smart links and the email revenue report also stop working.

> **Pro Tip:** Always ensure these settings align with your website's **Privacy Policy** to keep your users informed about how their data is being processed.


![compliance settings option under settings section of fluentcrm](/global-settings/global-compliance-settings/Compliance-Settings-option-under-Settings-section-of-FluentCRM-scaled.webp)
