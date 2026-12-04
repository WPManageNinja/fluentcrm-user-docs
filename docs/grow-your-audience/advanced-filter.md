---
title: "Advanced Filter"
description: "Build contact filters in FluentCRM Pro with the Advanced Filter, combining contact, activity and integration properties using AND and OR conditions."
slug: "advanced-filter"
category: "grow-your-audience"
order: 0
---

# Advanced Filter

In FluentCRM, the **Advanced Filter** option helps you find and segment contacts using more specific conditions. This feature allows you to filter contacts based on different types of data, including both static information (such as contact details) and dynamic data that changes through contact activity or FluentCRM actions.

>[!Note]
> This feature requires **FluentCRM Pro**. [See what's included →](/how-to-install-upgrade-and-activate-license) Without Pro, the switch has no label, and turning it on opens a **Pro Feature** dialog.

You can find the **Advanced Filter** option in the [**Contacts Dashboard**](/contacts-dashboard). When you turn on the **Advanced Filter** toggle, additional filtering options will appear, similar to the example shown in the screenshot.

![contacts fluentcrm 7](/grow-your-audience/advanced-filter/Contacts-FluentCRM-7.webp)

Using these options, you can:

  * Add data fields with **AND or OR** conditions
  * **Apply filters** once you have selected your conditions
  * Remove a data field using the **Delete** (recycle bin) icon
  * **Clear filters** to remove all applied filters if needed

To begin creating a filter, click the **+ Add Property** button. This will display several groups of data fields that you can use to build your filtering conditions. We will explore these groups one by one in the following sections.

## General Properties

There are 3 types of general properties. 2 of them are contact properties and 1 other property is based on the activities inside the FluentCRM.

### Contact

The available data properties and their short descriptions are:

1.  **General Properties:** This is a general searchable filter that will let you filter by **Email**, **First Name**, **Last Name**, **Address Line 1** & **2**, **Postal Code**, **City**, **State**, **Country**, **Phone**, and **Status** with this single parameter.
2.  **First Name:** First Name of the contact.
3.  **Last Name:** Last Name of the contact.
4.  **Email:** Email address of the contact. It is the minimum required field to add a contact in FluentCRM.
5.  **Address Line 1:** The primary address field and also the minimum or default field to store the address information of the contact.
6.  **Address Line 2:** Alternative field to store additional address information.
7.  **City:** City of the contact.
8.  **State:** State of the contact.
9.  **Postal Code:** Postal Code information of the contact.
10.  **Country:** Country of the contact.
11.  **Phone:** Phone or Mobile Number that may contain or not contain the country code depending on how you added the information.
12.  **WP User ID:** The WordPress User ID of the contact if the contact is present in the WordPress user list.
13.  **Name Prefix(Title):** Mr, Mrs, and Ms depending on the person’s designation.
14.  **Source:** The source of the contact like Woocommerce, Fluent Forms, or other sources. You can also update or add source information while [importing the user](/import-contacts-into-fluentcrm/#Importing-Contacts-from-CSV-File). If you are using a [CSV file to import](/import-contacts-into-fluentcrm/#Importing-Contacts-from-CSV-File) please add a source column in the CSV file.
15.  **Last Activity:** The Last Activity field in FluentCRM provides a consolidated view of WordPress user logins and interactions with email campaigns, such as email click activities.
16.  **Created At:** The date and time when the user was created in the FluentCRM.
17.  **Date of Birth:** The contact's date of birth (a date filter).

![contacts fluentcrm 1 1](/grow-your-audience/advanced-filter/Contacts-FluentCRM-1-1.webp)

### Contact Segment

The available data properties and their short descriptions are:

1.  **Status:** [**Subscription Status**](/fluentcrm-contacts-status) of the contact.
2.  **Type:** The contact type of the user is either **Customer** or **Lead**.
3.  **Tags:** Tags that are available in the FluentCRM.
4.  **Lists:** Lists that are available in the FluentCRM.
5.  **WP User Role:** The WordPress user role of the contact. Make sure your users are synced with your FluentCRM contacts.

When the [Company module](/company-module) is on, this group also offers **Company**, **Company - Industry** and **Company - Type**.

![contacts segment](/grow-your-audience/advanced-filter/Contacts-segment.webp)

### Contact Activities

The available data properties and their short descriptions are:

1.  **Last Email Sent:** The last date of the email sent to contacts.
2.  **Last Email Opened:** The last date when the contacts opened any email sent to them.
3.  **Last Email Clicked:** The last date when the contacts clicked any links from emails sent to them.
4.  **Campaign Email -:** Pick a campaign, then choose one of these conditions:
    * **link clicked:** Contacts who clicked a link in that campaign's email.
    * **did not click:** Contacts who didn’t click a link in it.
    * **opened:** Contacts who opened it.
    * **did not open yet:** Contacts who haven't opened it.
    * **in (email sent):** Contacts to whom you sent it.
    * **not in (regardless of status):** Contacts you didn’t send it to.

![contacts fluentcrm 2 1](/grow-your-audience/advanced-filter/Contacts-activities.webp)

## Custom Field Properties

This is a user-defined option that is configured in [**Custom Contact Fields Settings**](/global-custom-contact-fields). All the available custom contact fields will be listed in this option to let you apply to filter based on the custom contact field properties.

![contacts fluentcrm 4 1](/grow-your-audience/advanced-filter/Contacts-FluentCRM-4-1.webp)

## Integrated Properties

FluentCRM integrates with popular WordPress plugins like Woocommerce, LearnDash, LifterLMS, Easy Digital Downloads, etc. Plugin Specific Data Properties are discussed below:

### FluentCommunity

Filter your contacts based on their participation and standing within your community platform:

>[!Note]
> These filters come from **FluentCommunity Pro**, which must be active alongside FluentCRM Pro.

1. **Space Membership:** Filter contacts based on the specific Spaces they have joined within your community.
2. **Course Enrollment:** Filter and segment contacts based on the specific courses they are currently enrolled in or have access to.

![contacts fluentcrm 4 1](/grow-your-audience/advanced-filter/fluent-community.webp)

### FluentAffiliate

Manage and communicate with your partners effectively by filtering through affiliate data:

1. **Affiliate Status:** Filter contacts based on their current status as an affiliate (e.g., Active, Pending, or Cancelled).
2. **Affiliate Group:** Segment your contacts by the specific affiliate groups they have been assigned to.
3. **Total Commission:** Filter affiliates based on the total amount of commission they have earned across all referrals.
4. **Total Referral Count:** Identify contacts based on the total number of successful referrals they have generated.
5. **Last Referral Date:** Filter affiliates by the date of their most recent successful referral.

![Fluent Affiliate](/grow-your-audience/advanced-filter/fluent-affiliate.webp)

### FluentCart

If you are using FluentCart for your storefront, you can filter contacts based on their shopping journey:

1. **Total Order Count:** Filter contacts based on the total number of orders they have placed through FluentCart.
2. **Total Order Value:** Segment customers based on the total monetary value of all their completed orders.
3. **Last Order Date:** Identify contacts based on the date they most recently completed a purchase.
4. **First Order Date:** Filter contacts based on the date of their very first transaction.
5. **Purchased Products:** Filter for contacts who have bought specific items or products from your store.
6. **Purchased Categories:** Segment your audience based on the product categories they have purchased from.
7. **Used Coupons:** Identify customers who have used specific discount codes or coupons during their checkout.
8. **Purchased Product Variations:** Filter contacts based on specific attributes of their purchased products, such as size, color, or plan.

![FluentCart](/grow-your-audience/advanced-filter/fluentcart.webp)

### Woocommerce

The available data properties and their short descriptions are:

1.  **Total Order Count:** Total orders against the customer.
2.  **Total Order Value:** Total order value from different orders.
3.  **Last Order Date:** The last date when the customer ordered any product.
4.  **First Order Date:** The first date when the customer orders any product.
5.  **Purchased Products:** All the purchased products against a customer.
6.  **Purchased Categories:** All the Product Categories that are assigned to the products and available in the orders for the customer.
7.  **Purchased Tags:** Product Tags assigned to purchased products available in the orders against the customer.
8.  **Used Coupons:** Any used coupons in the purchased order against the customer.
9.  **Purchased Product Variations**: Filter contacts based on their purchased WooCommerce product variations.
10.  **Is a customer?:** Whether the contact is a WooCommerce customer.

**Picking products:** The product selectors, such as **Purchased Products**, list only **published** products, so drafts and private items don't clutter the choice. A filter you saved earlier keeps working and keeps showing its product's name, even if that product has since become a draft.

**Purchased Product Variations** loads the first 20 products, then shows a **Load more** button so you can keep browsing. If your store has more products than that, you can also type in the box to search. Your selections stay in place while you search or load more, so you can pick variations from different products in one filter.

![contacts fluentcrm](/grow-your-audience/advanced-filter/Contacts-FluentCRM-scaled.webp)

### LearnDash

The available data properties and their short descriptions are:

1.  **Last Enrollment Date:** The last date of enrollment for any courses against the contact.
2.  **First Enrollment Date:** The first date of enrollment for any courses against the contact.
3.  **Enrollment Courses:** The Courses that are available on the Enrolled List for any contact.
4.  **Enrollment Groups:** The Groups that are available on the Enrolled List for any contact.
5.  **Enrollment Categories:** The Categories that are available on the Enrolled List for any contact.
6.  **Enrollment Tags:** The Tags that are available on the Enrolled List for any contact.
7.  **Completed Lessons:** The lessons a contact has finished. See [Completed Lessons](#completed-lessons-lms-filter) below.
8.  **Is a student?:** Whether the contact is a LearnDash student.

![contacts fluentcrm 8](/grow-your-audience/advanced-filter/Contacts-FluentCRM-8.webp)

### Completed Lessons (LMS Filter)

**Completed Lessons** finds contacts by the specific lessons they have finished. It's available for **LearnDash**, **LifterLMS**, **LearnPress**, and **TutorLMS**, so you can follow up with students who reached a certain point in a course, or nudge the ones who haven't.

1. In the **Contacts** dashboard, turn on **Advanced Filter** and click **+ Add Property**.
2. Choose your LMS group, then select **Completed Lessons**.
3. Pick a condition:
   - **Includes:** Contacts who completed at least one of the selected lessons.
   - **Includes all of:** Contacts who completed every selected lesson.
   - **Does not include (in any):** Contacts who completed none of the selected lessons.
   - **Includes none of (match all):** Also contacts who completed none of the selected lessons. It returns the same contacts as **Does not include (in any)**.
4. Search for lessons by title and select one or more.
5. Click **Apply Filters**.

A few behaviors are worth knowing:

- **Results are live.** The filter reads the LMS's own completion records each time it runs. If a student's lesson is marked incomplete later, they drop out of the results without any re-sync.
- **Only lessons count.** For LearnDash, topics and quizzes don't match this filter, and neither do whole courses. Use the enrollment filters for courses.
- **The lesson list is limited to the LMS you chose.** Each search returns up to 50 lessons, newest first, so type part of the title to narrow it down. For LifterLMS the list shows lessons that belong to a course, and for TutorLMS it shows lessons that sit inside a topic and course.
- **Selections are remembered.** A saved filter keeps showing a lesson's title even if you've since moved that lesson to the trash.
- **An empty selection returns nobody.** If you add the filter but haven't chosen a lesson yet, no contacts match.
- **Contacts without a WordPress account.** Completion data lives on WordPress users, so a contact with no linked user can't have completed anything. For LearnDash, LifterLMS, and LearnPress, the two exclusion conditions include these contacts. TutorLMS exclusions don't return them.

If the option appears greyed out, that LMS isn't enabled for filtering in FluentCRM yet.

>[!Note]
> If you deactivate an LMS plugin, FluentCRM removes that plugin's saved conditions from the Contacts filter the next time you open the Contacts screen, so you don't end up with broken filter rows. Reactivating the plugin brings the option back, but the conditions removed in the meantime don't return on their own. Rebuild them if you still need them.

## Filter Conditions

All of the above **Data Properties** can be used to filter out contacts depending on the available data. There are various conditions that can be applied to those available data such as **equals**, **does not equal**, **includes**, **does not include**, **before**, **after**, etc. and they are discussed below:

### Textual Conditions

The available conditional properties that can be applied with the filter are:

 * **equals:** Matches an exact value. The property value must be exactly the text you supplied.
 * **For example,** if you input “London” then **FluentCRM** will filter the contact or contacts whose **Text-based** Contact Field is exactly “London”.
 * **Does not equal:** Give a value, for an item to be displayed in the view, its property value cannot include the precise text that was supplied. There will also be records that have no value for the property.
 * **For example,** if you input “London” **then FluentCRM** will filter the contact or contacts that don’t contain “London” against that **Text-based** Contact Field.
 * **includes:** Matches any value that contains the text you entered.
 * **E.g.:** When you enter "Regular," every value that contains "Regular" is shown.
 * **Does not include:** Doesn't include means that the word or letter you type will not be shown.
 * **E.g.:** When you enter "Regular," neither the matching results nor those that include a letter from the word "Regular" will be displayed.
 * **Empty:** Empty is for an option that shows the empty field results. **For example,** Your contact text information contains an empty area that will display the outcome of the selected contact or contacts.  
 * **Not Empty:** Not empty will show the result of that field is not empty. **E.g.:** not empty will display the information from the fields that are filled with data.

![contacts fluentcrm 9](/grow-your-audience/advanced-filter/Contacts-FluentCRM-9.webp)

### Radio Conditions

The available conditional properties that can be applied with the filter are:

**is one of:** This filter will display your inputs as choices, from which you must choose to filter your results.  
**is not one of:** Doesn’t include will not show the result of the option you selected it will show the other results you input in the field.

![contacts fluentcrm 2 ](/grow-your-audience/advanced-filter/Contacts-FluentCRM-2-2.webp)

### Date Conditions

Date properties (such as **Created At** or **Last Email Opened**) offer **before**, **after**, **on the date**, **older than (days)** and **within the last (days)**. The activity dates also offer **Never Opened** or **Never Clicked**.

### Numeric Conditions

The available conditional properties that can be applied with the filter are:

 * **Greater than:** Showing results for numbers more significant than the number you provided. **E.g.:** You have been given the number five thousand now it will show a larger number than five thousand.
 * **Less than:** Showing results for numbers less than the number you provided. **E.g.:** You have been given the number five thousand now it will show a smaller number than five thousand.
 * **Equal:** Equal will show you the outcome which is in the same number you have provided. **E.g.:** if you gave the number input five thousand the outcome only shows the contact or contacts that match this number.
 * **Does not equal:** Doesn't equal will display contacts that differ from the number you entered.
 * **Empty:** Empty is for an option that shows the empty field results.
 * **Not empty:** Not empty will show the result that the field is not empty.

![contacts fluentcrm ](/grow-your-audience/advanced-filter/Contacts-FluentCRM-3-2.webp)

### **Contact Segment - Tag**

The available conditional properties that can be applied with the filter are:

 * **includes:** It will show you the contacts that match your input tags. **For example,** if you have selected the tag “Shirt” it will show you the results of contacts that have the tag “Shirt”.
 * **does not include (in any):** Doesn’t show the result on the tag you have included on your field. **For example,** if you have selected the tag “Student” it will show you the results of contacts that don’t have the tag “Student”.
 * **includes all of:** will display the contacts for you according to the tag you entered. **For example,** if you input two tags like “Shirt” and “T-shirt” you will see the contacts that have these two tags.  
 * **includes none of (match all):** Includes only the tags you have given and will not show in the result.
 * **Empty** and **Not Empty:** Tags and Lists also offer these two conditions, to find contacts with no tags (or lists) or with at least one.

![contacts fluentcrm](/grow-your-audience/advanced-filter/Contacts-FluentCRM.webp)

### **Contact Activities - Automation Activities** 

 * **Status Complete:** Contacts whose automation has been finished and who have received emails will be filtered by the status complete.
 * **Status Active:** This will show you the result of contacts who are subscribed contacts and under the Active automation 
 * **Status Cancelled:** It will show the result of the manually canceled automation contacts.
 * **Status waiting:** The contacts who aren’t subscribers yet but are under automation.
 * **In ( Regardless of status):** In this filter, you will see the contacts of automation.
 * **Not in (Regardless of status):** With this filter, you can find out the contacts who aren’t in the automation.

### **Activities - Email Sequence**

 * **Status Completed:** Status Complete will filter the contacts of the completed email sequence and the email that has been sent to them.
 * **Status Active:** This will only show the active contacts under this email sequence.
 * **Status Cancelled:** It will show you the contacts who are not in the email sequence.
 * **In (Regardless of status):** Will show the contacts who were in an email sequence.
 * **Not in (Regardless of status):** Will show the contact or contacts who aren’t in the email sequence.

## Example Usage

The same exact filtering method can also be applied in the Email Campaign Setup as well as the below screenshot. Below is an example of using 3 different data and using **AND** with **OR** condition to demonstrate how flexible the advanced filtering of FluentCRM.

![crm campaign subscribers advanced filter](/grow-your-audience/advanced-filter/crm_campaign_subscribers_advanced_filter.webp)