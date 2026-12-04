---
title: "Export-Import Automations"
description: "Export a FluentCRM automation funnel as a JSON file and import it on another site, for example to move a tested workflow from staging to live."
slug: "how-to-import-export-automation-funnels-with-fluentcrm"
category: "automation-funnels"
order: 0
---

# Export-Import Automations

Want to move a high-converting automation from a staging site to your live site? Or maybe you want to share a brilliant funnel with a friend? FluentCRM makes this incredibly easy!

You can seamlessly Export and Import any automation funnel using a simple JSON file. This saves you from having to rebuild complex workflows from scratch. Here is how to do it step-by-step.

## How to Export an Automation

Exporting takes just two clicks. It will package your entire funnel structure into a small file downloaded to your computer.

1. Go to **FluentCRM → Automations** from your WordPress dashboard.
2. Find the automation funnel you want to export in your list.
3. On the far right side of that funnel, click the **Three-Dot Menu (⋮)**.
4. Click **Export**.

![Export Automation](/automation-funnels/how-to-import-export-automation-funnels-with-fluentcrm/automation-export-import-6.webp)

A JSON file containing your automation will instantly download to your device!

## How to Import an Automation

>[!Note]
> Exporting works in FluentCRM Free. Importing requires **FluentCRM Pro**. [See what's included →](/how-to-install-upgrade-and-activate-license) Without Pro, the import page shows an upgrade card instead of the upload box.

After you upload a file, FluentCRM walks you through each step of the automation so you can check it before it goes live.

### Step 1: Upload Your File
1. Go to the **Automations** dashboard.
2. Look at the top right corner of the screen, open the **More actions** dropdown and click **Import**.

![Import Automation](/automation-funnels/how-to-import-export-automation-funnels-with-fluentcrm/automation-export-import-1.webp)

3. The **Import Automation** page opens (breadcrumb **Automations > Import Automation**). Drag and drop your saved JSON file onto the **Upload JSON File** area, or click **Browse File** to select it from your computer.

<!-- TODO(screenshots): automation-export-import-2.webp is outdated: the upload box is now a full page (Import Automation), not a pop-up. Retake. Update later. -->
![Import Automation](/automation-funnels/how-to-import-export-automation-funnels-with-fluentcrm/automation-export-import-2.webp)

### Step 2: Review the Imported Automation

Once the file uploads, FluentCRM shows the settings in sequence:

* **Trigger settings:** Rename the automation in the **Automation Name** field and review the trigger options. Click **Next**.
* **Each action or goal:** FluentCRM shows one screen per step. Review the settings and the **Internal Label**, then click **Next (n of N)**. Use **Go Back** if you made a mistake.
* **Last step:** Click **Complete Import**.

<!-- TODO(screenshots): automation-export-import-3.webp is outdated: the Information / Map Data / Setup Actions wizard no longer exists. Retake. Update later. -->
![Import Automation](/automation-funnels/how-to-import-export-automation-funnels-with-fluentcrm/automation-export-import-3.webp)

>[!Note]
> FluentCRM refuses the import with "The trigger defined in the JSON file is not available on your site." (or a similar message for an action) when the plugin or feature the trigger or action depends on is missing on your site. Install or activate it and try again.

## You're Done! (Next Steps)

Once you click **Complete Import**, you will be redirected straight to the Automation Editor with your newly imported funnel ready to go.

> **⚠️ Important:** All imported automations are brought in as a **Draft** to keep your site safe. Before going live, we highly recommend clicking through your action blocks just to ensure everything is set up perfectly. Once you are happy, toggle the switch in the top right corner to **Published**!

![Import Automation](/automation-funnels/how-to-import-export-automation-funnels-with-fluentcrm/automation-export-import-5.webp)