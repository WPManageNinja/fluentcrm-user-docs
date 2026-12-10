---
title: "Event Tracking Automation"
description: "Enable the FluentCRM Event Tracking module, then build a Tag Applied automation that uses the Add Event Tracking action to log custom events on contacts."
slug: "event-tracking-automation"
category: "event-tracking"
order: 0
---

# Event Tracking Automation

Event Tracking in FluentCRM lets you record any custom action a contact takes on your site and use that data to trigger or branch your automations. For example: you could track a "watched-demo" event each time a contact views your product demo page, then automatically send a follow-up email the moment they watch it for the second time — without any manual work.

>[!Note]
> The Event Tracking module and the tracking hook are free. The **Tag Applied** trigger and the **Add Event Tracking** action used below require **FluentCRM Pro**. [See what's included →](/how-to-install-upgrade-and-activate-license)

## Enable Event Tracking Module

First, navigate to the FluentCRM Dashboard then click on the **Addons** section from the left WordPress sidebar. Here you'll see the **Event Tracking Module**. Now click on the **Settings** button to enable event tracking activity.

A pop-up will appear. Tick **Enable Event Tracking Module** and click the **Save Settings** button.

![Event Tracking Module](/event-tracking/event-tracking-automation/enable-event-tracking-module-1.webp)

## Event Tracking With Automation

Go to your FluentCRM dashboard and navigate to **Automation**. Click on the **+ New Automation** button.

![Event Tracking Automation](/event-tracking/event-tracking-automation/new-automation-2.webp)

A popup will appear. Now select the **Tag Applied** automation trigger and press the **Continue** button to start the automation.

![Tag Applied](/event-tracking/event-tracking-automation/tag-applied-3.webp)

Now here opens a new popup. Set the Automation name and put a Description in the **Internal Description** boxes. Now select **Tags** for your FluentCRM contact base. You can add multiple Tags from your CRM contacts.

Next, select the **Run When** tag option and tick the radio button. Here you'll see two options:

   1.  Any selected tag is applied to the contact
   2.  All selected tags are applied to the contact

If you want the automation to restart for a contact who has already been through it, tick **Allow this event to restart the automation for the same contact**.

Now Click the **Save Settings** button to save it.

<!-- TODO(screenshots): tags-4.webp is outdated: it shows the old Run When labels. Retake. Update later. (The "Run the automation actions even if the contact status is not subscribed" checkbox is still on every trigger in 3.3.7.) -->
![Tags](/event-tracking/event-tracking-automation/tags-4.webp)

## Event Tracking Action

After that you will see the Automation funnel page, click on the plus button and **Add Action/Goal** for Event Actions.

![Action](/event-tracking/event-tracking-automation/add-action-5.webp)

Click the **Add Event Tracking** action blocks for your target contact.

![Add Event Tracking](/event-tracking/event-tracking-automation/event-tracking-6.webp)

Here also appears a new popup and see Add Event Tracking to Contact Profile. Now enter the **Event Tracking Key** (example: new\_event\_key) and Give an **Event Tracking Title**. These two things are **Required**.

Then enter details about this event or numeric value in the **Event Value** section. By default **Keep one record per contact for this event** is ticked: if the contact already has an event with the same key and title, FluentCRM updates its value and increases its occurrence count instead of adding a new record. Untick it to add a new record every time. Click the **Save Settings** button to save it.

![Event Tracking](/event-tracking/event-tracking-automation/event-tracking-7.webp)

Now publish the automation by enabling the toggle in the top right corner.

![Tracking Automation Enable](/event-tracking/event-tracking-automation/enable-automation-8.webp)

If you want to see your Event Tracking details, go to your FluentCRM contacts profile.

The action records the event on the contact who is running through the automation.

![10](/event-tracking/event-tracking-automation/event-tracking-9.webp)
