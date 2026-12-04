---
title: "Add and Manage All Contacts"
description: "Add contacts to FluentCRM by hand, assign or create a company inline, and use the floating bulk bar to change tags, lists and status for many contacts."
slug: "manage-contacts"
category: "grow-your-audience"
order: 0
---

# Add and Manage All Contacts

FluentCRM's [Contacts Dashboard](/contacts-dashboard/#Contacts-Dashboard) is your central view for all contact activity. This page covers how to **add contacts manually** and how to **manage contacts in bulk**.

## Adding New Contacts

First, go to **All Contacts** from the **Contacts** section of the **FluentCRM Navbar**.

![All contacts option from contacts section](/grow-your-audience/manage-contacts/All-contacts-option-from-Contacts-section-scaled.webp)

Now, click on the **\+ Add Contact** button on the top right corner of the dashboard to add a new contact manually.

> Here you can see the full **All Contacts Dashboard**. To learn more detail use about it, read this [Documentation](/contacts-dashboard/#Contacts-Dashboard).

![+ add contacts button](/grow-your-audience/manage-contacts/Add-Contacts-button-scaled.webp)

A panel slides open on the right with the following sections:

-   **Basic Info:** Prefix, First Name, Last Name, Email, Phone, Date of Birth, and **Company / Business** (shown only when the [Company module](/company-module) is on).
-   **Add Address Info:** Tick this checkbox to show Address Line 1, Address Line 2, City, State, Postal Code, and Country.
-   **Add Custom Data:** Tick this checkbox to show the custom contact fields you have configured in FluentCRM. It appears only when custom fields exist. See [Custom Contact Fields](/global-custom-contact-fields).
-   **Identifiers:** Lists, Tags, and the required **Customer Status** field. See [contact statuses](/fluentcrm-contacts-status). When you pick **Pending**, an **Enable double opt-in email confirmation** checkbox appears.

Once you have filled in the details, click **Create Contact** to save, or **Create & Add Another** to save and immediately open a blank form for the next contact.

### Assigning or Creating a Company

The **Company / Business** field in Basic Info is a live-search selector. Type to find an existing company from your Companies list.

If the company doesn't exist yet, click the plus button beside the selector (titled **Create Company**). A **Create Company** drawer slides in with the full company creation form. Fill in the company details and save — the new company is created and automatically selected for the contact you are adding, without leaving the form.

>[!Note]
> The **Create Company** button is visible only to users with permission to manage companies in FluentCRM.

![add new contact page](/grow-your-audience/manage-contacts/Add-new-contact-page.webp)

## Managing Contacts In Single or Bulk

FluentCRM also provides an easy way to apply various actions against single or multiple contacts upon selection. To learn how to **manage a single contact or multiple contacts in bulk**, follow the steps with the screenshots below –

> **New in v3:** When one or more contacts are selected, a **bulk-action floating bar** appears at the bottom of the screen with the most-used actions ready to apply – it stays in view as you scroll, so you don't need to return to the top of the page after picking your contacts. You can also paginate up to **600 contacts per page** from the pagination dropdown for very large lists.

First, **select** the contact or contacts you want to manage. A floating bar appears at the bottom of the screen with **Tags**, **Lists** and **Status** buttons (keyboard shortcuts **T**, **L** and **S**), plus **Export**, **More** and **Delete selected**.

The actions are explained below:

-   **Tags:** Open the panel and use the **Add** / **Remove** toggle to attach tags to, or remove them from, the selected contacts.
-   **Lists:** Same panel and toggle, for lists.
-   **Status:** Pick a status and apply it to the selected contacts.
-   **Export:** Export the selected contacts. Requires **FluentCRM Pro**. See [Export Contacts](/export-contacts-from-fluentcrm).
-   **Delete selected:** Delete the selected contacts.

The **More** menu holds these actions:

-   **Add to email sequence:** Add the contacts to an email sequence.
-   **Add to automation:** Add the contacts to an automation.
-   **Add to company** and **Remove from company:** Assign contacts to a company or remove them. These appear when the Company module is on.
-   **Change contact type:** Change the type (for example, lead or customer).
-   **Update custom field:** Set a custom field value for all selected contacts.
-   **Send double opt-in email:** Send the double opt-in confirmation email to the selected contacts.

>[!Note]
> **Add to email sequence** and **Add to automation** require **FluentCRM Pro**. [See what's included →](/how-to-install-upgrade-and-activate-license) Without Pro they carry a **Pro** badge and show *This action needs FluentCRM Pro.*

> You can also [Import](/import-contacts-into-fluentcrm) contacts from the Contacts page.

<!-- TODO(screenshots): Select-Bulk-Action-dropdown-field-scaled.webp is outdated: it shows the old Select Action dropdown; retake the floating bulk bar with the More menu open. Update later. -->
![select bulk action dropdown field](/grow-your-audience/manage-contacts/Select-Bulk-Action-dropdown-field-scaled.webp)
