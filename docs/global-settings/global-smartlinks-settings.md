---
title: "Smart Links"
description: "Create FluentCRM Smart Links that redirect to a target URL while adding or removing tags and lists, track who clicked, and log contacts in automatically."
slug: "global-smartlinks-settings"
category: "global-settings"
order: 0
---

# Smart Links

>[!Note]
> This feature requires **FluentCRM Pro**. [See what's included →](/how-to-install-upgrade-and-activate-license)

If you have ever used affiliate link tracking or URL redirects, you are already familiar with how this works. Smart Links allow you to redirect users to a target URL while simultaneously triggering FluentCRM actions. When a subscriber clicks a **Smart Link**, whether it's in an email, on your site, or shared directly—FluentCRM can automatically apply or remove tags and lists in the background.

https://www.youtube.com/watch?v=kFwbBS1Fzos&t

## Configuration

On a fresh FluentCRM installation, you can get started by navigating to the **Smart Links** dashboard and clicking **Start Using SmartLinks** or the **Add Smart Link** button.

![SmartLinks](/global-settings/global-smartlinks-settings/Smart-Links.webp)

A drawer titled **Create a New Smart Link** opens with several configuration options:

 * **Link Title:**	An internal name so you can easily identify the link later.
 * **Target Full URL:**	The destination where users will be redirected.
 * **Apply Tags when clicked (optional)** and **Apply Lists when clicked (optional):** Tags or lists that will be added to the contact upon clicking.
 * **Remove Tags when clicked (optional)** and **Remove Lists when clicked (optional):** Tags or lists that will be removed from the contact upon clicking.
 * **Enable Auto Login:** Enables automatic WordPress login for users clicking from emails.
 * **Notes:** (Optional) Any internal notes regarding the purpose of this link.

Once configured, click **Create Smart Link**. FluentCRM will generate a unique URL for you to use.

![smart links fluentcrm 1](/global-settings/global-smartlinks-settings/Smart-Links-FluentCRM-1.webp)

## Managing & Tracking Smart Links

You can revisit the Smart Links Dashboard at any time to manage your links. From here, you can:

 * **Copy the URL:** Use the copy button to grab the generated link for use in your campaigns.
 * **Edit or Delete:** Modify the redirect target or actions, or remove the link entirely.
 * **View Statistics:** Click the expand arrow in the first column, to the left of the **Title**, to open the stats for a link.

**Contact Clicks** indicate clicks from identified/logged-in users, while Public User Clicks count anonymous or non-logged-in traffic.

![settings fluentcrm link copy 1](/global-settings/global-smartlinks-settings/Settings-FluentCRM-link-copy-1.webp)

## Clicks from Email Security Scanners

Many inboxes, Microsoft 365 and Outlook among them, run every link in a new email through a security scanner before the reader sees it. Since FluentCRM 3.3.7, a scanner's visit doesn't apply or remove tags and lists, and doesn't log anyone in. Only a real reader's click runs the link's actions.

Most readers notice nothing: they land on the target URL as before. FluentCRM checks the visitor first, and when the visit looks like it may come from a scanner, the reader sees a short page with a **Continue** button. One click on **Continue** runs the actions and opens the target URL. This can happen, for example, when someone clicks two links in the same email within a few seconds.

>[!Note]
> A scanner's visit still counts as a click and an open in your reports, like any other tracked link. It just can't change the contact.

## Auto Login with Smart Links

The **Enable Auto Login** option is a powerful way to streamline the user experience. When enabled, clicking a **Smart Link** from an email will automatically log the user into their WordPress account before redirecting them. To ensure security and privacy, please note:

 * **Permissions:** Users with high-level permissions (those with publish_posts capabilities, like Admins or Editors) will not be auto-logged in. Since FluentCRM 3.3.7, this also applies to anyone with FluentCRM manager permissions, whatever their WordPress role, so a forwarded email can't sign someone into a CRM manager's account.
 * **Email Specific:** For auto-login to work, the link must be clicked from a FluentCRM email campaign, as each link is uniquely signed for that specific contact.

![settings fluentcrm auto login](/global-settings/global-smartlinks-settings/Settings-FluentCRM-Auto-Login.webp)


That’s all you need to get started with Smart Links! You can now place these URLs anywhere to start automating your contact segmentation based on user behavior.