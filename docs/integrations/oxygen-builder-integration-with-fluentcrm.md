---
title: "Oxygen Builder Integration With FluentCRM"
description: "Show or hide Oxygen Builder sections with FluentCRM conditions based on a logged-in user's contact tag, contact status, or whether a contact exists at all."
slug: "oxygen-builder-integration-with-fluentcrm"
category: "integrations"
order: 0
---

# Oxygen Builder Integration With FluentCRM
Integrating FluentCRM with Oxygen Builder allows the creation of conditional content sections based on CRM data, enhancing personalized user experiences. This integration lets you display different content to users based on their CRM status, tags, and contact existence.

FluentCRM conditions match only the contact linked to the logged-in WordPress user. A visitor who isn't logged in counts as having no contact, even if they arrived by clicking a link in one of your emails. FluentCRM skips the email-click cookie on purpose, because a full-page cache could otherwise show one visitor's personalized content to everyone.

Make sure Oxygen Builder and FluentCRM are installed and activated in your WordPress site. 

Let’s get started integrating Oxygen Builder with FluentCRM.

## FluentCRM Conditionals in Oxygen Builder

To set the Condition navigate to the WordPress dashboard and choose any articles or pages where you wish to apply your FluentCRM Condition. Use the Oxygen Builder to edit your post or page. 

Navigate to the Condition settings of Oxygen Builder by clicking on the **Condition Icon** button. Here you’ll see show/hide elements and condition types. Also, see the **In-Editor Behavior** section to set the view of the section as you want. 

You can choose any type between **And/Or** click the **Set Condition**.

![Oxygen Builder condition setups](/integrations/oxygen-builder-integration-with-fluentcrm/Oxyzen-builder-condition-setups-scaled.webp)

A pop-up will appear. Now click the **Add your first condition** button to set the conditions. 

![add your first conditions](/integrations/oxygen-builder-integration-with-fluentcrm/Add-your-First-Conditions.webp)

After that, you can choose the FluentCRM Conditions from the **Choose Condition** dropdown field. Scroll down and you’ll see three Conditions in the **FluentCRM** group, based on FluentCRM contact segmentation.

 * **FluentCRM - Contact Tag:** Works based on the tags that exist (**exist**) or don’t exist (**not exist**) on the logged-in contact.
 * **FluentCRM - Contact Status:** Compares the contact status using **=** or **!=**. The values are **subscribed**, **pending**, and **unsubscribed**.
 * **FluentCRM - Contact Exist:** Checks whether the logged-in user has a contact in FluentCRM (**yes** or **no**).

![choose condition](/integrations/oxygen-builder-integration-with-fluentcrm/Choose-condition.webp)

You can also add multiple Conditions to filter more targeted audiences.

![conditions setup full](/integrations/oxygen-builder-integration-with-fluentcrm/Conditions-Setup-full.webp)
