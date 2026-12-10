---
title: "Double Opt-in Settings"
description: "Customize the FluentCRM double opt-in email subject, preview text, and body, then decide what happens after confirmation, including redirect by tag."
slug: "global-double-opt-in-settings"
category: "global-settings"
order: 0
---

# Double Opt-in Settings

The Double Opt-in feature in FluentCRM acts as an essential verification layer to ensure every email address in your list belongs to a real, verified user. When enabled, contacts added via form submissions, automation funnels, or eCommerce checkouts will receive a confirmation email. They will remain in Pending status until they click the confirmation link.

To configure these settings, go to **FluentCRM ➜ Settings ➜ Email Settings ➜ Double Opt-in Settings**.

## Email Configuration (Subject & Preview Text)

Customize how the confirmation email appears in your subscriber's inbox:

 * **Email Subject:** Give an appropriate subject for the email to the recipient.
 * **Preview text:** This is the short summary text that follows the subject line when an email is viewed in the inbox. Use this to provide additional context and improve open rates.

![crm double opt in email body](/global-settings/global-double-opt-in-settings/crm_double_opt_in_email_body.webp)


## Email Body & Design

 * **Email Body:** Write the email body for the double opt-in email. You can customize the default text using the SmartCode dropdown to create a personalized experience.
 * **Activation Link (Mandatory):** You must include the activation trigger so users can confirm.
    * For Plain Text Email, use: #activate_link#
    * For HTML Email with a button, use: &#123;&#123;crm.activate_button|Confirm Subscription&#125;&#125;

 * **Design Template:** Select the email **Design Template**. You can choose from four options: **Simple Boxed**, **Plain Centered**, **Plain Left**, or **Classic Editor**.


![crm double opt in email body design template](/global-settings/global-double-opt-in-settings/crm_double_opt_in_email_body_design_template.webp)

## **After Confirmation Actions**

Once a user clicks the confirmation link, you can decide their destination using the following options:

1. ### **Show a message**

Select this to display a confirmation message on a simple thank-you page hosted by your site.

  * **After Confirmation Message:** A rich-text field for the message the contact sees after a successful click. There is no separate heading field, so put any heading inside this message.

![crm double opt in after confirmation show message](/global-settings/global-double-opt-in-settings/crm_double_opt_in_after_confirmation_show_message.webp)

\***Note:** If you're using Fluent Forms, leave the **Enable Double Opt-in Confirmation before the Form Data Processing** option( **Form -> Form Settings**) unchecked to send the above double opt-in email template to your contacts. If you enable both Fluent Forms and FluentCRM double opt-in, your system will send the Fluent Forms double opt-in email template to your contacts. When a contact confirms that email, FluentCRM marks them **Subscribed** right away and does not send its own confirmation email on top of it. Contacts who unsubscribed or bounced after confirming earlier are not resubscribed when you replay the form's FluentCRM feed.

2. ### **Redirect to a Page**

If you want to redirect your user to a specific URL then you can use this option to confirm the subscription and immediately automatically redirect to your desired URL, Landing Page, or anywhere you want. Enter it in the **Redirect URL** field.

#### Redirect by tag

>[!Note]
> This feature requires **FluentCRM Pro**. [See what's included →](/how-to-install-upgrade-and-activate-license)

Tick **Enable tag-based double opt-in redirect** to send contacts to different pages depending on their tags. In **Targeted Tags**, select one or more tags and set the **Redirect URL (after double opt-in confirmation)** for them. The contact goes to the URL of the first matching tag. In Free, the checkbox is disabled and labelled "requires FluentCRM Pro".

![crm double opt in after confirmation redirect](/global-settings/global-double-opt-in-settings/crm_double_opt_in_after_confirmation_redirect.webp)

Below is an example screenshot of what the Double Opt-in Emails look like in the recipient's mailbox.

![crm double opt in email](/global-settings/global-double-opt-in-settings/crm_double_opt_in_email.webp)

And when the user clicks on the **Subscription Confirmation Button** and you configure it to **show a message after confirmation** they will see a message like the below:

![crm double opt in confirmed](/global-settings/global-double-opt-in-settings/crm_double_opt_in_confirmed.webp)

That's all for Double Opt-in Confirmation Email Settings!