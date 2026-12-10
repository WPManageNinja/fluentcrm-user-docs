---
title: "Email Templates"
description: "Create reusable designs under Emails > Email Templates in FluentCRM, send a test email, and import an external HTML template to use in campaigns."
slug: "email-templates"
category: "email-campaign"
order: 0
---

# Email Templates

Creating a reusable design is the best way to maintain a consistent brand voice while saving time. From **Emails ➜ Email Templates**, you can build a library of designs to use across Campaigns, Sequences, and Automations.

## Creating a New Email Template

https://www.youtube.com/watch?v=LfY6o1esuCE&t=9s

When you start a new template, you will see several key fields to help organize and design your message:

 * **Template Title:** This is an internal name used as an identifier so you can easily find the template later.
 * **Email Subject:** The primary line your recipients will see in their inbox. You can use the SmartCode icon {} to personalize this for each contact.
 * **Preview text:** A short summary that appears next to the subject line in most email apps. It’s a great way to provide extra context and boost open rates.
 * **Email Body:** Use the [block editor](/compose-email-in-fluentcrm) or the [visual builder](/fluentcrm-visual-builder) (requires **FluentCRM Pro**) to compose your content. You can add text, images, and buttons to create a professional look.

![crm email compose template](/email-campaign/email-templates/email-template-1.webp)


## Sending a Test Email

Before using a template in a live campaign, it is important to see how it looks in a real inbox.

Click the **Send a test email** button at the top right of the editor. A popup will appear. Type the custom email address where you want to receive the test. If you leave it blank, it will default to your current user email. After that, click **Send**.

Once the email is sent, a success notice appears in the top right corner: **Test email sent to [address]. Smartcodes may not be replaced in the test email.**

![crm email template send test email](/email-campaign/email-templates/crm_email_template_send_test_email-2.webp)


## Importing External HTML Templates

If you have a pre-designed email template from another source, you can import it into FluentCRM:

1. Go to **Emails ➜ Email Templates** and create a new template using the **RAW HTML** type.
2. **Upload your images** to your WordPress Media Library and copy their URLs.
3. **Open your HTML** file in a text editor and replace the old image paths with your new WordPress media URLs.
4. **Copy the updated code** and **paste** it into the FluentCRM source box.

>[!WARNING]
>Do not switch the template type after pasting your code, or you may lose your custom formatting.

Now, Click the **Eye icon** to preview the design, then Save and send a test email to verify the layout.

That’s it! Your template is now ready to use. When you compose a campaign or automation email, open the editor's three-dot menu and choose **Browse Templates**. In the **Select Template** dialog, switch between **My Templates** and **CRM Templates**, then click **Use template** on the row you want. Importing a ready-made design from **CRM Templates** requires **FluentCRM Pro**. [See what's included →](/how-to-install-upgrade-and-activate-license)

