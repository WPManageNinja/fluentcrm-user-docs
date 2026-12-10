---
title: "Migrating into FluentCRM from ActiveCampaign"
description: "Import ActiveCampaign contacts, lists, and custom fields into FluentCRM using your API URL and key, with an option to bring over only active subscribers."
slug: "migrating-into-fluentcrm-from-activecampaign"
category: "migrating-from-other-platforms"
order: 0
---

# Migrating from ActiveCampaign to FluentCRM

Moving your marketing operations from ActiveCampaign to FluentCRM is made simple with our direct API integration. This allows you to securely transfer your contacts, lists, and tags without the need for manual CSV exports.

Follow this guide to complete your migration in just a few minutes.

## Step 1: Retrieve Your ActiveCampaign API Keys

Before starting the process in FluentCRM, you need to grant permission for the two systems to communicate by gathering your API credentials.

1.  Log in to your **ActiveCampaign** account.
2.  Click the **Settings** (gear icon) located in the bottom-left/top-right corner.
3.  Navigate to the **Developer** tab in the sidebar.
4.  Under API Access, copy both the **API URL** and the **API Key**.

![Active Campaign](/migrating-from-other-platforms/migrating-into-fluentcrm-from-activecampaign/active-camp-1.webp)

## Step 2: Initiate the Connection in FluentCRM

Once you have your keys, head over to your WordPress dashboard to start the import.

1.  Go to **FluentCRM → Contacts** and click the **Import** button at the top right.

![Active Campaign](/migrating-from-other-platforms/migrating-into-fluentcrm-from-activecampaign/active-camp-2.webp)

2.  In the pop-up window, select **Import from Other Providers** and click **Next**.

![Active Campaign](/migrating-from-other-platforms/migrating-into-fluentcrm-from-activecampaign/active-camp-3.webp)

3.  Choose **ActiveCampaign** from the list of available services and click **Next: Connect**.

![Active Campaign](/migrating-from-other-platforms/migrating-into-fluentcrm-from-activecampaign/active-camp-4.webp)

4.  Paste your **API Access URL** and **API Access Key** into the designated fields, then click **Continue to Map Data**.

![Active Campaign](/migrating-from-other-platforms/migrating-into-fluentcrm-from-activecampaign/active-camp-5.webp)

5.  **Map Your Lists and Contact Fields**

Now, you need to tell FluentCRM how to organize the data it is pulling from ActiveCampaign.

* **Map Lists:** Select which ActiveCampaign lists you want to bring over. You can toggle the **Auto Create List?** switch to have FluentCRM automatically recreate your list structure.
* **Map Contact Fields:** Match your ActiveCampaign fields (like "Preferred Language") to your FluentCRM custom fields. If there is data you no longer need, you can simply choose to **Skip** that field.
* **Default Tags & Lists:** Use **Assigned List in FluentCRM (optional)** to add every imported contact to one list. **Default Tag (optional)** applies a tag only to contacts that have no mapped tags in ActiveCampaign.

> **💡 Tip:** We recommend checking the box *"Import only active subscribers from ActiveCampaign"*. This ensures you only bring over engaged users and keeps your email deliverability healthy.

When your mapping is ready, click **Continue to Review and Import**.

![Active Campaign](/migrating-from-other-platforms/migrating-into-fluentcrm-from-activecampaign/active-camp-6.webp)

## Step 4: Review and Confirm

The final step is to verify your selections before the data transfer begins.

1.  Click **Continue to Review and Import**.
2.  A summary will show exactly how many lists and contacts are about to be moved.
3.  Click **Confirm Import**.
4.  Once the progress bar reaches 100%, you will see a success message confirming the migration is complete.
