---
title: "Export Contacts from FluentCRM"
description: "Export FluentCRM contacts to a CSV file with the fields you choose, using export limit and offset, or export only selected or filtered contacts (Pro)."
slug: "export-contacts-from-fluentcrm"
category: "grow-your-audience"
order: 0
---

# Export Contacts from FluentCRM

It is an essential feature of any platform that imports and works with data. FluentCRM also provides easy and customizable export options to Export Contacts along with their data from the dashboard.

>[!Note]
> This feature requires **FluentCRM Pro**. [See what's included →](/how-to-install-upgrade-and-activate-license)

To Export All Contacts please go to the **FluentCRM Dashboard** ➜ **Contacts** and then click on the **More Actions > Export** button from the top right corner dropdown option.

![crm contacts options](/grow-your-audience/export-contacts-from-fluentcrm/crm_contacts_options.webp)

This will open a modal with numerous data fields to choose from and you will be able to select as many fields you want to include in your export file. The custom contact fields will be available based on your settings in the [**Custom Contact Fields**.](/global-custom-contact-fields) There will be other categories of fields depending on the integrations like Woocommerce, LearnDash, EDD, etc.

![contacts fluentcrm 16](/grow-your-audience/export-contacts-from-fluentcrm/Contacts-FluentCRM-16.webp)

-   **Contact Export Limit:** If you want to export a certain amount of contacts, you need to give the value here. If you want to export all contacts, you can leave it blank.
-   **Contact Export Offset:** If you want to exclude several contacts, you can give the amount here. If you provide 5 as the value then 5 contacts from your contact list (From the top in your All Contacts List) will be excluded while exporting.

After providing/selecting all the values, just click on the **Export contacts** button and your contacts will be exported into a CSV (**Comma Separated Values**) file.

The above method will be applied to all of the contacts of the FluentCRM. Now if you want to export only specific contacts from specific criteria then please follow the [**Basic Filtering**](/contacts-dashboard/#basic-filters-pagination) and **[Advanced Filtering](/advanced-filter)** guidelines and filter them out first, then you can follow the exact above method to export the filtered contacts into a CSV file.

The export uses every filter from the [Filters Popover](/contacts-dashboard#filters-popover) too, including **Added** and **Has purchase history**, so the CSV holds the same contacts as your filtered list.

You can also select contacts on the Contacts page and click **Export** in the floating bulk bar. The dialog is then titled **Export Selected Contacts (n)**, or **Export All Filtered Contacts** when you select every match. In both cases the limit and offset fields are disabled.