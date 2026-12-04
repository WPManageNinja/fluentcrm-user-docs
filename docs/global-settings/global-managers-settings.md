---
title: "Managers"
description: "Give WordPress users FluentCRM manager access and pick each one's permissions, from viewing or deleting contacts to sending emails and editing automations."
slug: "global-managers-settings"
category: "global-settings"
order: 0
---

# Managers

>[!Note]
> This feature requires **FluentCRM Pro**. [See what's included →](/how-to-install-upgrade-and-activate-license) Without Pro, the **CRM Managers** screen shows a promo card instead of the managers table.

Efficient management leads to better productivity, which in turn helps increase the overall welfare of the business. Alongside Administrators, Managers are responsible for overseeing the FluentCRM dashboard. In this tutorial, we will learn how to add Managers and define their specific permissions.

FluentCRM Managers are WordPress users who are granted specific access levels by a WordPress Administrator. Users with any role—even a standard Subscriber—can be designated as a Manager.

 **Prerequisite:** Before starting, ensure you have the email address of the WordPress user you wish to authorize as a Manager.

![crm add manger users list 1](/global-settings/global-managers-settings/crm_add_manger_users_list-1.webp)

## Adding a New Manager & Defining Permissions

First, navigate to **FluentCRM Dashboard ➜ Settings ➜ CRM Managers**. Click the **Add Manager** button. The dialog is titled **Add New Manager**.

![crm add manager](/global-settings/global-managers-settings/crm_add_manager.webp)

In the popup window, input the user's email in the **User Email** field. Select the specific permissions you wish to grant from the list below.

![crm create manager](/global-settings/global-managers-settings/crm_create_manager.webp)

Available Permissions:

 * **CRM Dashboard:** Grants access to the FluentCRM dashboard. This allows the Manager to see statistics and reports.

>[!Note]
>If you want a Subscriber-level user to access the /wp-admin/ area directly (which some plugins like WooCommerce may block), you may need to escalate their WordPress role to Contributor.

 * **View contacts:** Allows the Manager to view all contacts and their profile details without the ability to edit or delete them.
 * **Add, update and import contacts:** Lets the Manager create, update, and import contacts.
 * **Delete contacts:** Lets the Manager delete contacts. This is a separate permission.
 * **Export contacts:** Lets the Manager export contacts. This is a separate permission.
 * **Create and update tags, lists, companies and segments:** Allows the Manager to create, edit, and update lists, tags, companies, and segments.
 * **Delete tags, lists, companies and segments:** Lets the Manager delete them. This is a separate permission.
 * **View emails:** The Manager can view Email Campaigns, Sequences, and all email activities, but cannot send or resend them.
 * **Write and send emails:** Grants the ability to create, duplicate, send, or resend Email Campaigns and Sequences.
 * **Manage email templates:** Allows the Manager to create and manage global Email Templates.
 * **Delete emails:** Lets the Manager delete emails. This is a separate permission.
 * **Manage Forms:** Grants access to manage Fluent Forms that are connected to FluentCRM.
 * **View automations:** Allows the Manager to view automation funnels and their performance reports.
 * **Create and edit automations:** Grants permission to create and edit automation workflows.
 * **Delete automations:** Lets the Manager delete automations. This is a separate permission.
 * **Manage CRM Settings:** Allows the Manager to access the **Global Settings** of FluentCRM.

>[!Note]
> The permissions that change or delete data depend on a view permission (for example, **Delete contacts** needs **View contacts**), so tick the matching view permission as well.

![crm managers list](/global-settings/global-managers-settings/crm_managers_list.webp)

When you are done with adding the new manager you will see them listed as CRM Managers along with their assigned permissions. 

>[!Note]
>All the permissions are set or allowed or accessed globally. For example, a manager will have access to all the lists, tags, and contacts depending on the permission granted.

