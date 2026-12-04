---
title: "Email Campaigns"
description: "Create and send a FluentCRM email campaign step by step: compose the email, A/B test the subject, add UTM tags, choose recipients, and send or schedule it."
slug: "setting-up-campaign"
category: "email-campaign"
order: 0
---

# Email Campaigns

Once your list and forms are set, you are ready to go for creating an email campaign. You can run email campaigns to send your marketing messages to the subscribers who opted for your marketing messages. In FluentCRM, an email campaign is a bulk email marketing campaign that is sent to many contacts at once instantly or in a scheduled time defined by you. This is as easy as adding a template, adding the content, designing the template, selecting your audience group, and then sending it off to your subscribers.

**Things to do before you start an email campaign with FluentCRM**

-   Firstly make sure you have subscribers in your contact lists. If you don’t have subscribers in your contact lists, [Import Contacts into FluentCRM](/import-contacts-into-fluentcrm) or follow the [Opt-in Forms (Fluent Forms) Basic Configuration](/opt-in-forms-fluent-forms-basic-configuration) to capture leads from a Signup form.
-   Be sure to configure [FluentCRM Global Settings](/fluentcrm-global-settings) before you start sending your first email campaign.

https://www.youtube.com/watch?v=XSAmIlfMga0

https://youtu.be/F9tRe2PA37s

## 1. Create a New Campaign

From **Emails ➜ Campaigns**, you can create an email campaign by clicking on the **\+ Add Campaign** button.

![crm campaign create](/email-campaign/setting-up-campaign/crm_campaign_create-1.webp)

A popup will appear asking for an **Internal Campaign Title**. This name is for your reference only and will not be seen by subscribers. After entering the title, choose your preferred editor:

 * **Default (Gutenberg):** The v3 Gutenberg-native editor with email preview, [Email Patterns](/email-patterns), and [AI Writing](/ai-model-setup).
 * **Classic Editor:** A simple, traditional text editor.
 * **Raw HTML:** For advanced users who want to paste custom code.
 * **Visual Builder:** A drag-and-drop builder for highly designed layouts. See [Visual Builder](/fluentcrm-visual-builder).

>[!Note]
> The **Visual Builder** requires **FluentCRM Pro**. Without it, the option opens a promo screen instead of the builder. [See what's included →](/how-to-install-upgrade-and-activate-license)

Click **Create Campaign** to move to the editor.

>[!Note]
> If you switch editors later on an email that already has content, FluentCRM asks you to confirm first. Choose **Keep editing** to stay on the current editor, or **Switch editor** to continue. The same confirmation applies to campaigns, automation emails, templates, and sequences.

![crm campaign name](/email-campaign/setting-up-campaign/create-campaign-2.webp)

## 2. Compose Your Email

In the editor, you can start writing your content. You can use SmartCodes (like <code>&#123;&#123;contact.first_name&#125;&#125;</code>) to personalize the message for each recipient. Please check our [**Compose Email in FluentCRM**](/compose-email-in-fluentcrm) to know a detailed guide about composing Emails in FluentCRM.

You can add images, buttons, and various text blocks to make your email engaging.

Once you are done manually composing the new **Email Content** or [Importing an existing **Email Template**](/email-templates#Importing-Email-Templates-into-FluentCRM) click the **Next** button at the top right.

![crm campaign compose overview](/email-campaign/setting-up-campaign/crm_campaign_compose_overview-3.webp)


### Import Existing Email Template

You can also use a premade or predesigned **Email Template** to use in the Email Campaign by Clicking on the **Emails > Email Templates > More Action > Import** button. To know more details about Email Templates please visit [Email Templates in FluentCRM.](/email-templates)

![crm campaign import template](/email-campaign/setting-up-campaign/crm_campaign_import_template-4.webp)

## 3. Subject & Settings

In this section, you will work on the various components of your email **Subject & Settings.** This step defines the Email Campaign settings that are mostly technical and very important parts of Email Marketing.

#### Email Subject & A/B Testing

In the Subject field, enter a subject line for your email. The subject plays a very important role in whether the email will be opened by a user or will just ignore the email.

You can tick **Enable A/B testing for email subjects** to try different subject lines. Also, you can add multiple subjects for A/B testing. This will help you determine which subject is working best for your emails by checking the A/B test result. 

You can set a **Priority (%)** for each version; the system will send the variations to a portion of your list to see which performs best.

>[!Note]
> A/B testing for subject lines requires **FluentCRM Pro**. Without it, the checkbox shows an upgrade promo instead of the subject table. [See what's included →](/how-to-install-upgrade-and-activate-license)

>[!Note]
>The available data properties are discussed in the [SmartCode in Email Editor](/smartcodes-in-fluentcrm-email-editor).

![crm campaign ab](/email-campaign/setting-up-campaign/subject-and-settings-5.webp)


#### Preview Text

The **Preview text** field holds the "hook" text that appears next to the subject line in an inbox. It is a plain text field; the SmartCode picker is only available on the subject line.


#### UTM Parameters

Click the checkbox to add UTM parameters to every URL in the email: **Campaign Source**, **Medium**, and **Campaign Name** are required, while **Campaign Term** and **Content** are optional. This allows you to see exactly which campaign drove traffic in tools like Google Analytics.

![crm campaign utm](/email-campaign/setting-up-campaign/crm_campaign_UTM-6.webp)

> **New in v3:** Once a campaign is sent, the UTM tags you applied are visible in the campaign's **Details** tab and shown next to each tracked link in the **Link Activity** report. This makes it easy to confirm what was tagged after the fact – see [Campaign Summary & Actions](/campaign-summary-actions) for the full report.

#### Send a Test Email

When you are done with all the fields of **Subject & Settings**, you can send a test email to your mailbox.

To send a test email from **Email Campaigns**, click the **Send a test email** button and input the email address where you want to receive the test email and click on the **Send** button as shown in the below screenshot.

Once the email is sent, a success notice appears in the top right corner: **Test email sent to [address]. Smartcodes may not be replaced in the test email.** Click **Continue** to proceed to the Recipients step.

![crm campaign testsend](/email-campaign/setting-up-campaign/send-a-test-email-7.webp)


### Full Overview of Subject & Settings

Once you have configured all of the above depending on your requirements, you will see the options as below. You may leave any of the options if you do not wish to use or set them. But an **Email Subject** is required.

![crm campaign subjectsettings](/email-campaign/setting-up-campaign/crm_campaign_subjectSettings-8.webp)

## 4. Selecting Recipients

Now, define exactly who should receive this campaign. You can filter your audience using three methods:

1.  By [List](/segment-your-audience#Lists) & [Tag](/segment-your-audience#Tags),
2.  By [Dynamic Segment](/segment-your-audience#Dynamic-Segments) (requires FluentCRM Pro) and
3.  By [Advanced Filter](/advanced-filter) (requires FluentCRM Pro).

#### **By List & Tag**

Choose your **List & Tag**. You can select one list and one tag from the dropdown. To use multiple Lists and tags, click the **Add More** button below the table. To remove a row, click the delete icon at the end of that row. You can also exclude contacts from the campaign based on a certain **List and Tag**.

#### **By Dynamic Segment**

>[!Note]
> This option requires **FluentCRM Pro**. Without it, the selector shows a promo. [See what's included →](/how-to-install-upgrade-and-activate-license)

You can also run the campaign by dynamic segments, for example, WooCommerce Users or LearnDash, LifterLMS users, or any other dynamic segments you created in FluentCRM. Please visit the [General & Dynamic Segments](/segment-your-audience) documentation to know more details.

#### **By Advanced Filter**

>[!Note]
> This option requires **FluentCRM Pro**. Without it, the filter builder does not appear. [See what's included →](/how-to-install-upgrade-and-activate-license)

You can select custom contacts by using [Advanced Filter](/advanced-filter) and filter the contacts accordingly. This is a wide conditional section based on various Data Properties for Contacts and Activities inside FluentCRM.

The system will show you the total number of contacts found based on your selection at the bottom of the page. Click **Continue to Review and Send**.

![crm campaign recipients](/email-campaign/setting-up-campaign/crm_campaign_recipients-9.webp)

### **Recipients Processing**

Depending on your selection or the number of contacts the recipients of the email campaign will now be processed. You may not see this screen for only a few contacts. But if the recipients are too high in the number you may see a processing window like the below screenshot. It also depends on the website server resources like CPU, and MEMORY allocated to the website.

Once you are done choosing the **Recipients**, click continue to the Review & Send step.

## 5. Review & Send

The final screen provides a full summary of your campaign. Review your Subject, Preview text, Recipient count, and Email Body one last time.

If anything needs to change you can go back and edit. If everything has been set up correctly you can start the campaign right away.

#### Tracking

The **Tracking** item shows how this campaign records **Opens** and **Clicks**. By default it follows your site-wide [Compliance Settings](/global-compliance-settings). To change it for this campaign only, click **Change**.

![Screenshot of the Review step with the Change link on the Tracking item](/email-campaign/setting-up-campaign/review-step-tracking.webp)

Pick a level for **Opens** and for **Clicks**, then click **Done**:

* **Tracked:** Records opens or clicks against each contact, so they show in the contact's activity and you can segment or automate on them.
* **Anonymous:** Counts opens or clicks as totals for the campaign without tying them to a contact. For clicks, the IP address saved with the activity is anonymized, and smart links keep working.
* **Off:** Doesn't record opens or clicks for this campaign.

![Screenshot of the Tracking options with Tracked, Anonymous, and Off for Opens and Clicks](/email-campaign/setting-up-campaign/review-step-tracking-options.webp)

>[!Note]
> A campaign can only be stricter than your site-wide setting, never looser. If your site uses anonymous tracking, for example, **Tracked** is unavailable here. FluentCRM fixes the choice when the campaign is sent or scheduled.

Normally a click on a tracked link also counts as an open. If you set **Opens** to **Anonymous** or **Off** for a campaign, clicks no longer mark the email as opened, so your open rate reflects only the opens you chose to record.

#### Send the Email Right Now

Now when you are done with all the previous settings, you can either send the campaign immediately or schedule it discussed in the later section.

![crm campaign review](/email-campaign/setting-up-campaign/send-email-10.webp)

### Schedule Campaign

You can schedule the campaign also by selecting the date and time. You will be able to schedule it **After 1 Hour**, **Tomorrow**, **After 2 days**, and **After 1 Week** as a built-in option on the left of the calendar. 

**The Send the Email Right Now** button will work as the immediate sending as the previous option. Please make sure to compare the time according to your needs with the WordPress Time settings. The hint under the date picker shows your site timezone and the current site time, for example **Times are in the site timezone (Asia/Dhaka). Current site time: …**.

Once satisfied, click **Send Emails Now (or Schedule this campaign)**.

![crm campaign schedule](/email-campaign/setting-up-campaign/schdule-this-campaign-11.webp)

#### Schedule Within a Date-Time Range

>[!Note]
> This option requires **FluentCRM Pro**. [See what's included →](/how-to-install-upgrade-and-activate-license)

Choose **Schedule emails within a specified date-time range** and pick a start and end. FluentCRM then sends the emails at random times inside that range instead of all at once.

## Campaign Delivery

Once you start sending immediately you will see a screen similar to the below screenshot. It will show you the Number of:

1.  **Pending Emails:** The number of remaining emails to be processed and sent.
2.  **Processing Emails:** The number of emails processing or in the memory to be sent.
3.  **Sent Emails:** Already sent or delivered emails to recipients.
4.  **Total Emails:** The total recipients for the campaign.

![crm campaign email sending live](/email-campaign/setting-up-campaign/crm_campaign_email_sending_live-12.webp)

### Pause Sending

If you want to pause the running campaign delivery, please click on the **Pause Sending** button.

Once all the emails are delivered you will then see the campaign summary with the statistics and some other actions. Please visit [Campaign Summary & Actions](/campaign-summary-actions) to know in-depth details that are available in the summary.

That's all for Email Campaign creation and sending. Please visit the [Campaign Summary & Actions](/campaign-summary-actions) documentation to Manage the campaigns or apply various actions to users of the campaign you sent.