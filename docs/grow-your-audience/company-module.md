---
title: "Company Module"
description: "Enable the FluentCRM Company Module to group contacts under company records, fetch logos from a website URL, and import or export companies by CSV."
slug: "company-module"
category: "grow-your-audience"
order: 0
---

# Company Module

In FluentCRM, the Company Module feature organizes contacts to one or more company records. In this company record, you can see company information and the contacts you have added under the company. This article will guide you through the process of using this feature.

You can assign one or more contacts to a company record. FluentCRM can also automatically retrieve a company logo by using just its website URL.

### Enable Company Module

Go to **Addons** in the FluentCRM sidebar to open the **Advanced Features** page. Find **Company Module** and click its **Settings** button.

The **Company Module Settings** popup has two options:

-   **Enable Company Module for Contacts:** Turn this on to add **Companies** to the **Contacts** dropdown in the FluentCRM navbar.
-   **Try to get company logo automatically from the given website url:** Turn this on and FluentCRM tries to fetch the company logo from the website URL you enter.

After that, click the **Save Settings** button to apply your changes.

![enabling company module from advanced feature config](/grow-your-audience/company-module/Enabling-Company-Module-from-Advanced-feature-config-scaled.webp)

## Adding Companies

After you enable the Company Module, click **Contacts** in the FluentCRM navbar and select **Companies** from the dropdown. The **Companies** page lists each company with its **Company Owner**, **Industry**, **Type**, **Contacts**, and **Employees**.

>[!Note]
> The **Companies** option appears in the **Contacts** dropdown only after you enable the Company Module.

![companies option under contacts section](/grow-your-audience/company-module/Companies-option-under-Contacts-section-scaled.webp)

To add company details, simply click the **\+ Add Company** button and a pop-up will appear where you can enter the company details. 

You can also import company details from a CSV file by clicking the **More Actions > Import** button.  
Or, conveniently export company details to a CSV file by clicking the **More Actions > Export** button.

>[!Note]
> Importing and exporting companies requires **FluentCRM Pro**. [See what's included →](/how-to-install-upgrade-and-activate-license) Without Pro, **Import** shows a **Pro Feature** prompt, and **Export** does not produce a file.

![add company, import, and export button](/grow-your-audience/company-module/Add-company-Import-and-Export-button-scaled.webp)

After providing all the necessary information, click the **Create Company** button.

![create company popup page](/grow-your-audience/company-module/Create-company-popup-page.webp)

>[!Note]
> When the Company Module is enabled, new contacts created through a Fluent Forms submission are also synced with their company, so you don't have to assign them by hand.

Once you add the company, you will see two tabs, **Contacts** and **Notes & Activities**. Custom fields sit in a **Custom Data** panel in the company sidebar.

> **Contacts** is for adding and organizing the contacts under a single company. **Notes & Activities** and **Custom Data** hold the essential information for the company.

-   Contacts
-   Notes & Activities
-   Custom Data

### Contacts 

Now, you can easily add contacts for the added companies. To learn how to add contacts, follow the screenshots below – 

Click the **Add Contact** button, and the **Add Contact & Assign** dialog will appear. 

![+ contacts button](/grow-your-audience/company-module/Contacts-button-scaled.webp)

Here, you can use the **Add Existing** or **Create New** tab to add existing contacts or create new ones for the company from the pop-up window.

![add existing or create new button](/grow-your-audience/company-module/Add-Existing-or-Create-New-button-scaled.webp)

### Notes & Activities

You can also add notes and activities for the company using the “**Notes & Activities**” section. 

> [!Note]
> The data for the **Notes & Activities under Companies** are **independent from** the **Individual Contacts' Notes & Activities** data.

Click on the **Add Notes** button to add notes for the company and a pop-up will appear. 

![add new button under notes & activities](/grow-your-audience/company-module/Add-New-button-under-Notes-Activities-scaled.webp)

Here, you can add notes for the company from the pop-up window.

![create note popup page](/grow-your-audience/company-module/Create-note-popup-page-scaled.webp)

### Custom Data

FluentCRM doesn’t have any designated field for adding additional data to your company details. But you can do it easily with the **Custom Field** feature of FluentCRM.

> [!Note]
> The data for the **Custom Fields under** **Companies** are **independent from** the **Individual Contacts’ Custom Fields** data.

In the **Custom Data** panel in the left sidebar, click the **Configure** button, and a pop-up page will appear on the right-hand side.

![custom field button](/grow-your-audience/company-module/Custom-Field-button-scaled.webp)

Now, click the **Add Field** button to add the new field for your company.

![custom field popup page](/grow-your-audience/company-module/Custom-Field-popup-page-scaled.webp)

Then, choose the **Field Type** from the dropdown menu that suits your needs and click the **Add** button and a popup page will appear.

You will get the following Field Types from the Dropdown List to add the desired Information:

-   **Single Line Text**: Used for adding one-liner entries.
-   **Multi-Line Text**: Used for adding descriptive information.
-   **Numeric Fields**: Used for adding numerical inputs.
-   **Select Choice**: Used for selecting one input as a choice from multiple values.
-   **Multiple Select Choice**: Used for selecting multiple inputs as choices.
-   **Radio Choice**: Used for adding radio button choices.
-   **Checkboxes**: Used for adding multiple/single tick inputs.
-   **Date**: Used for adding date information from the calendar.
-   **Date and Time**: Used for adding the exact time with the date information.

![add new custom field popup page](/grow-your-audience/company-module/Add-new-custom-field-popup-page.webp)

After selecting the Field Type, configure all the additional information according to your necessity.

> For example, here, I am choosing the **Single Line Text** field type for adding the custom field. You can choose anyone according to your needs.

You will get the following additional fields for almost each field type –

-   **Labels**: Used to name the field for general users in the FluentCRM interface.
-   **Slug (Optional)**: Slugs can be used to call up custom fields in code.
-   **Field Group (optional)**: This option is for adding sub-fields under a main field. For example, under the Address field, you can add sub-fields like City, Postcode, and Country. 

Once you are done, click the **Add** button and your custom field will be added.

> You can add as many custom fields as you want according to your needs by following the same process.

![final popup page for adding custom field](/grow-your-audience/company-module/Final-popup-page-for-adding-custom-field.webp)

## Filter Companies

Once your companies carry custom field data, you can filter the **Companies** list by it. For example, you might show only companies in one region or with more than a set number of seats.

1.  On the **Companies** page, click the **Filter** icon beside the search box. Choose **Primary Field** to filter by **Industry** or **Company Type**, or **Custom Field** to filter by any company custom field.

    ![Screenshot of the Companies filter menu with Primary Field and Custom Field options](/grow-your-audience/company-module/company-filter-custom-field.webp)

2.  Pick the field, choose a condition such as **Contains**, enter a value, and click **Apply**. The conditions and the value box change with the field type, so a date field gives you a date picker and a select field gives you its options. Checkbox selections apply as soon as you tick them.

    ![Screenshot of a custom field filter set to Region contains Europe with the Apply button](/grow-your-audience/company-module/company-filter-custom-field-condition.webp)

Each filter appears as a chip above the list, which you can click to edit or remove. When you add filters on more than one field, a company must match all of them. When you select several options for the same field, a company that matches any one of them is included.

You can combine a primary filter with custom field filters, then select the matching companies and use a bulk action. If you choose to select every matching company, FluentCRM applies the action only to companies that match your filters.
