---
title: "Primary Actions"
description: "Reference for FluentCRM primary actions: wait timers, adding or removing tags, lists, and companies, contact property updates, webhooks, and A/B splits."
slug: "primary-automation-actions"
category: "automation-funnels"
order: 0
---

# Primary Actions
FluentCRM provides several **Primary Actions** to trigger tasks automatically. Once automation is triggered, you can add the desired **Action/s** to handle advanced, repetitive, or routine tasks automatically. Besides primary actions, FluentCRM also offers a variety of action blocks that let you automate processes even when you’re away from your website.

This article will provide detailed information about all **Primary** Actions of FluentCRM **Automation**.

## All Primary Actions

>[!Note]
> Wait, Apply/Remove Company, Apply/Remove List and Apply/Remove Tag work in FluentCRM Free. **Add Notes & Activity**, **Update Contact Property**, **Outgoing Webhook**, **Split (A/B Testing)**, **Cancel Automations** and **End This Automation Here** require **FluentCRM Pro** and show as locked in Free. [See what's included →](/how-to-install-upgrade-and-activate-license)

To learn how you can use all the **Primary Actions** in your **FluentCRM**, follow the steps with screenshots below –

First, go to the **Automation** section from the **FluentCRM Navbar**, and open your **desired** **Automation** by clicking on its title.  
Or, create a new one by clicking the **+ New Automation.**

> To learn how to create a new automation funnel, read this [Documentation](/automation-editor).

For example, I opened the **Tag Applied** automation funnel to explain all the Primary Actions of FluentCRM.

Now, click the **Plus Icon** or hover over it and click the **Add Action / Goal** option to view all the **Primary Actions**.

![Click plus icon to add actions](/automation-funnels/primary-automation-actions/action-1.webp)

Now, a pop-up page will appear with all the primary Action blocks of FluentCRM to choose from. 

![All action blocks for crm](/automation-funnels/primary-automation-actions/action-2.webp)

**A detailed explanation of the Actions mentioned above is given below –** 

### 1\. Wait X Days/Hours Action

This action lets you define a time span before executing the next action. It is very helpful for adding a time gap between the actions in which it is placed. After selecting this **Action**, a tab will appear on the right-hand side with options to set up your action.

Here are the Settings of the Wait X Days/Hours action:

-   **Internal Label**: Here, a **Name** for the Action will be automatically added so you can easily find it later. You can change it that suit your needs.

-   **Internal Description**: A **description** **of the action** will also be automatically added as a Subtitle. You can also change it suit to your needs.

-   **Waiting Type**: This action has 4 types of timespan to make delays. These are:

1.  Wait by Period
2.  Wait until Date
3.  Wait by Weekday
4.  Wait by Custom Field

Once you are done, click the **Save Settings** button to save all your changes.  
You can also **Delete** the action by clicking the **Trash** **Icon** if needed.

![Wait x days/hours action](/automation-funnels/primary-automation-actions/action-3.webp)

#### A. Wait by Period

Use this option to set the waiting time between actions based on Months, Days, Hours, or Minutes.

-   **Wait Time**: Provide a **Numerical Value** based on how many Months/Days/Hours/Minutes delay you want between actions.
-   **Wait Time Unit**: Select the **Unit of Waiting Time** as **Months**, **Days**, **Hours** or **Minutes** by clicking the **Dropdown Arrow** according to your needs. 

![Wait by period](/automation-funnels/primary-automation-actions/action-4.webp)

#### B. Wait Until Date:

Use this option to set the waiting time between actions based on a specified date and time. 

-   Select Date: Date Selector to select the date from the Calendar.
-   Select Time: Time Selector to select the Time on that Date.
-   Now Button: This will let you automatically input the current Date and Time.

Once you specify the Date and Time, click the **Ok** button.

![Wait until date](/automation-funnels/primary-automation-actions/action-5.webp)

#### C. Wait by Weekday

Use this option if you want to set the waiting time between actions for a specific day at a specific time.

-   **Wait until the next selected weekday**: Check the box to select the desired **Day/s.**
-   **Time of the Day**: A time selector to choose the time for the selected **Day/s.**

![Wait by weekday](/automation-funnels/primary-automation-actions/action-6.webp)

#### D. Wait by Custom Field

With this option, you can set wait times between actions based on a **Custom Contact Field** of **Contact/s**. For instance, if you choose **Contact's next birthday** in the **Select Contact's Custom Field** dropdown, the automation will pause until that date. If the field is empty or holds a past date, the contact waits 1 minute by default.

> To learn more about **Custom Contact Fileds**, read this [Documentation](/global-custom-contact-fields).

![Wait by custom field](/automation-funnels/primary-automation-actions/action-7.webp)

### 2\. Apply Company

This action lets you select to which company the contact will be added after the automation starts.  
After selecting this **Action**, a tab will appear on the right-hand side with options to set up your action.

#### Here are the Settings of the Apply Company action:

-   **Internal Label**: Here, a **Name** for the Action will be automatically added so you can easily find it later. You can change it to suit your needs.

-   **Internal Description**: A **description** **of the action** will also be automatically added as a Subtitle. You can also change it to suit your needs.

-   **Select Company**: Select a **Company** from the dropdown list using the **Dropdown Arrow**. If you do not have any existing Company in your FluentCRM, read this [Documentation](/company-module) to create one.

Once you are done, click the **Save Settings** button to save all your changes.  
You can also **Delete** the action by clicking the **Trash** **Icon** if needed.

![Apply company](/automation-funnels/primary-automation-actions/action-8.webp)

### 3\. Apply List

This action lets you select to which list/s the contact will be added after the automation starts.  
After selecting this **Action**, a tab will appear on the right-hand side with options to set up your action.

Here are the Settings of the Apply List action:

-   **Select Lists**: Select the **List (single or multiple)**  from the dropdown list using the **Dropdown Arrow**. If you do not have any existing Contact List in your FluentCRM, you can directly create one from here by clicking the **Plus** icon. 

> To learn the use of the First Two setting options mentioned in the screenshot below, read this **[Section](/primary-automation-actions/#here-are-the-settings-of-the-apply-company-action)**.

Once you are done, click the **Save Settings** button to save all your changes.

![Apply list](/automation-funnels/primary-automation-actions/action-9.webp)

### 4\. Apply Tag

This action lets you select which tag/s will be added to the contact after the automation runs.  
After selecting this **Action**, a tab will appear on the right-hand side with options to set up your action.

Here are the Settings of the Apply Tag action:

-   **Select Tags**: Select the **Tag (single or multiple)**  from the dropdown list using the **Dropdown Arrow**. If you do not have any existing Contact List in your FluentCRM, you can directly create one from here by clicking the **Plus** icon. 

> To learn the use of the First Two setting options mentioned in the screenshot below, read this **[Section](/primary-automation-actions/#here-are-the-settings-of-the-apply-company-action)**.

Once you are done, click the **Save Settings** button to save all your changes.

![Apply tag](/automation-funnels/primary-automation-actions/action-10.webp)

### 5\. Remove From Company

This action lets you select from which company the contact will be removed after the automation starts.  
After selecting this **Action**, a tab will appear on the right-hand side with options to set up your action.

Here are the Settings of the Remove From Company action:

-   **Select Company**: Select a **Company** from the dropdown list using the **Dropdown Arrow**. If you do not have any existing Company in your FluentCRM, read this [Documentation](/company-module) to create one.

> To learn the use of the First Two setting options mentioned in the screenshot below, read this **[Section](/primary-automation-actions/#here-are-the-settings-of-the-apply-company-action)**.

Once you are done, click the **Save Settings** button to save all your changes.

![Remove from company](/automation-funnels/primary-automation-actions/action-11.webp)

### 6\. Remove From List

This action lets you select from which list/s the contact will be removed after the automation starts.  
After selecting this **Action**, a tab will appear on the right-hand side with options to set up your action.

Here are the Settings of the Remove From List action:

-   **Select Lists**: Select the **List (single or multiple)**  from the dropdown list using the **Dropdown Arrow**. If you do not have any existing Contact List in your FluentCRM, you can directly create one from here by clicking the **Plus** icon. 

> To learn the use of the First Two setting options mentioned in the screenshot below, read this **[Section](/primary-automation-actions/#here-are-the-settings-of-the-apply-company-action)**.

Once you are done, click the **Save Settings** button to save all your changes.

![Remove list](/automation-funnels/primary-automation-actions/action-12.webp)

### 7\. Remove From Tag

This action lets you select which tag/s will be removed from the contact after the automation starts.  
After selecting this **Action**, a tab will appear on the right-hand side with options to set up your action.

Here are the Settings of the Remove From Tags action:

-   **Select Tags**: Select the **Tag (single or multiple)**  from the dropdown list using the **Dropdown Arrow**. If you do not have any existing Contact List in your FluentCRM, you can directly create one from here by clicking the **Plus** icon. 

> To learn the use of the First Two setting options mentioned in the screenshot below, read this **[Section](/primary-automation-actions/#here-are-the-settings-of-the-apply-company-action)**.

Once you are done, click the **Save Settings** button to save all your changes.

![Remove from tag](/automation-funnels/primary-automation-actions/action-13.webp)

### 8\. Add Notes & Activity

>[!Note]
> This action requires **FluentCRM Pro**. [See what's included →](/how-to-install-upgrade-and-activate-license)

This action lets you add notes or activities to the contact profile after the automation starts.   
After selecting this **Action**, a tab will appear on the right-hand side with options to set up your action.

Here are the Settings of the Add Notes & Activity action:

-   **Select Activity Type**: Select the activity type from the dropdown list using the **Dropdown Arrow** that you want to run within this automation funnel. For, example, I selected the Note activity. You can select Call, Email, Meeting, etc. as per your needs.

-   **Activity Title**: Enter a Title for the activity so that you can find it easily later. Here, you can use the **SmartCodes** by clicking the **Three-dot-icon**.

-   **Description**: Here, you can add a description for your note. You can also use the **SmartCodes** here by clicking the **Three-dot-icon**.

> To learn the use of the First Two setting options mentioned in the screenshot below, read this **[Section](/primary-automation-actions/#here-are-the-settings-of-the-apply-company-action)**.

Once you are done, click the **Save Settings** button to save all your changes.

![Add notes & activities](/automation-funnels/primary-automation-actions/action-14.webp)

### 9\. Update Contact Property

>[!Note]
> This action requires **FluentCRM Pro**. [See what's included →](/how-to-install-upgrade-and-activate-license)

This action lets you update custom fields or a few main properties of contact after the automation starts.  
After selecting this **Action**, a tab will appear on the right-hand side with options to set up your action.

Here are the Settings of the Update Contact Property action:

-   **Set up the contact properties you want to update:** With this option, you can select the contact **Contact Property** and the proper **Property Value** from the dropdown list by clicking the **Dropdown Arrow**. You can add as many properties as you want by clicking the **+Add More** button, and delete any existing property by clicking the **Trash Icon**.

> To learn the use of the First Two setting options mentioned in the screenshot below, read this **[Section](/primary-automation-actions/#here-are-the-settings-of-the-apply-company-action)**.

Once you are done, click the **Save Settings** button to save all your changes.

![Update contact property](/automation-funnels/primary-automation-actions/action-16.webp)

### 10\. Outgoing Webhook

>[!Note]
> This action requires **FluentCRM Pro**. [See what's included →](/how-to-install-upgrade-and-activate-license)

This action lets you send data to an external server via the GET or POST Method after the automation starts.  
After selecting this **Action**, a tab will appear on the right-hand side with options to set up your action.

Once you are done, click the **Save Settings** button to save all your changes.  
You can also test your webhook by clicking the **Send Test Webhook** button.  

![Outgoing WebHook](/automation-funnels/primary-automation-actions/action-outgoing.webp)

**The Settings of the Outgoing Webhook action mentioned above are explained below:**

-   **Internal Label & Description**: To learn the use of these settings options, read this Section.

-   **Data Send Method**: Select your data send method either **Post** or **Get** by checking the desired box.

-   **Remote URL**: Here, provide a valid **URL** to where you want to send the data.

-   **Request Format**: Select your request format either **JSON** or **Form** by checking the desired box.

-   **Request Body**: The request body of the webhook is the data to be sent to the remote source. You can choose either **Full Contact Data (Raw)** or **Custom Data** as the request body. If you select **Custom data,** you will get the **Request Body Data** option to map the data for custom sending data type using the below fields. 

1.  **Data Key**: The key mapped to the remote source will accept the sent data value.
2.  **Data Value**: The value from FluentCRM you are going to send to the remote source against the Data Key. You can use the **SmartCodes** by clicking the **Three-dot-icon**.

Also, you can add as many **Request Body Data** as you want by clicking the **+Add More** button, and delete any existing body data by clicking the  
**Trash Icon**.

-   **Request Header**: Use the **With Headers** option if you want to map data for request headers. This is particularly helpful when you need to add additional headers, such as authentication, which may be required by the receiving provider.

For instance, authentication can be implemented using Basic OAuth.  
An example of these additional headers is shown in the screenshot below:

If you don’t want to add headers, simply check the **No Headers** box.

-   **Send data as a background process**: The checkbox reads **Send data as a background process (enable this if you have many tasks)** and is checked by default. Leave it checked when you have many tasks running. Uncheck it if you want the webhook data sent immediately.

### 11\. Split (A/B Testing)

>[!Note]
> This action requires **FluentCRM Pro**. [See what's included →](/how-to-install-upgrade-and-activate-license)

This action lets you evenly split the contacts or choose how to distribute them after the automation starts.  
After selecting this **Action**, a tab will appear on the right-hand side with options to set up your action.

Here are the Settings of the Split (A/B Testing) action:

-   **Contacts assigned to path A (%)**: Set the **percentage** of **Path A** to distribute contacts for testing conditions and benchmarking to find the most effective approach.

-   **Contacts assigned to path B (%)**: Set the **percentage** of **Path B** to distribute contacts for testing conditions and benchmarking to find the most effective approach.

> To learn the use of the First Two setting options mentioned in the screenshot below, read this **[Section](/primary-automation-actions/#here-are-the-settings-of-the-apply-company-action)**.

Once you are done, click the **Save Settings** button to save all your changes.

![Split (A/B testing)](/automation-funnels/primary-automation-actions/action-18.webp)

### 12\. Cancel Automations

>[!Note]
> This action requires **FluentCRM Pro**. [See what's included →](/how-to-install-upgrade-and-activate-license)

This action lets you select which automations will be canceled from the contacts after the automation starts.  
After selecting this **Action**, a tab will appear on the right-hand side with options to set up your action.

Here are the Settings of the Cancel Automations action:

-   **Select Automations that you want to cancel**: Select the other **Automation/s** you want to cancel reaching this point for the contact.

> To learn the use of the First Two setting options mentioned in the screenshot below, read this **[Section](/primary-automation-actions/#here-are-the-settings-of-the-apply-company-action)**.

Once you are done, click the **Save Settings** button to save all your changes.

![Cancel automations](/automation-funnels/primary-automation-actions/action-19.webp)

### 13\. End This Automation Here

>[!Note]
> This action requires **FluentCRM Pro**. [See what's included →](/how-to-install-upgrade-and-activate-license)

After choosing this action, this automation will be marked as completed at this point for contacts.  
After selecting this **Action**, a tab will appear on the right-hand side with options to set up your action.

Here are the Settings of the End This Automation Here action:

-   **Internal Label**: Here, a **Name** for the Action will be automatically added so you can easily find it later. You can change it to suit your needs.
-   **Internal Description**: A **description** **of the action** will also be automatically added as a Subtitle. You can also change it to suit your needs.

Once you are done, click the **Save Settings** button to save all your changes.

![End this funnel here](/automation-funnels/primary-automation-actions/action-20.webp)
