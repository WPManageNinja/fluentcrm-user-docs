---
title: "Conditional Sections in Email Editor"
description: "Show or hide part of a FluentCRM email based on a contact's tags with the Conditional Section block, using the 'show if in' or 'show if not in' tag rules."
slug: "conditional-sections-in-fluentcrm-email-editor"
category: "email-campaign"
order: 0
---

# Conditional Sections in Email Editor

FluentCRM’s **Conditional Section** block is a powerful tool for advanced personalization. Instead of creating multiple separate emails for different audiences, you can design a single email that "shifts" its content based on who is reading it. This ensures that every subscriber only sees the information that is relevant to them.

>[!Note]
> This feature requires **FluentCRM Pro**. Without it, the block shows **Conditional Section requires FluentCRM Pro.** and its tag field is disabled. [See what's included →](/how-to-install-upgrade-and-activate-license)

https://youtu.be/zYIXoMgLlxM

## Add a Conditional Section

In the **Email Editor**, click the **+ (Plus)** icon or type "/conditional" to find and insert the **Conditional Section** block.

Once the block is added, you will see a highlighted area (yellow in the editor) where you can **Type / to choose a block**. You can place any standard block like text, images, or buttons inside this section.

## Configuring Visibility Settings

When the Conditional Section is selected, the **Block** settings sidebar on the right shows a **Conditional Settings** panel. The rules apply as soon as you pick tags; there is no toggle to switch on.

**Condition Type:** Choose how you want the tags to trigger the content:
  * **Show if in selected tags:** The content will only be visible to subscribers who have the tags you specify.
  * **Show if not in selected tags:** The content will be hidden from anyone who has the selected tags but shown to everyone else.

**Tags:** Select one or multiple tags from your database. For example, you might select an "Affiliate" tag to show a special bonus offer only to your partners. To know more about Tags please check the [**Segmentation Guide.**](/segment-your-audience/#Tags)

Once you sent the email as an Email Campaign, you will then be able to see the actual email that was generated and delivered to the recipients.

<!-- TODO(screenshots): crm_email_editor_conditional_block.png is outdated: it shows the Conditional Visibility toggle for a Paragraph block and the old Email Pre-Header label. Retake with the Conditional Section selected (Conditional Settings panel). Update later. -->
![crm email editor conditional block](/email-campaign/conditional-sections-in-fluentcrm-email-editor/crm_email_editor_conditional_block.png)

>[!Note]
> The **Conditional Visibility** panel with an **Enable conditional visibility** toggle belongs to every other block. Use it to show or hide a single block by tags without wrapping it in a Conditional Section. It also requires **FluentCRM Pro**; without it the panel shows **Conditional visibility requires FluentCRM Pro.**

Remember that, The Conditional Sections do not support nesting. You can place any number of blocks inside a Conditional Section, from any of the [Text](/content-blocks-in-fluentcrm-email-editor/#Text-Content-Blocks), [Media](/content-blocks-in-fluentcrm-email-editor/#Media-Content-Blocks), [Design](/content-blocks-in-fluentcrm-email-editor/#Design-Content-Blocks), or [Widget Blocks](/content-blocks-in-fluentcrm-email-editor/#Widgets-Content-Blocks).