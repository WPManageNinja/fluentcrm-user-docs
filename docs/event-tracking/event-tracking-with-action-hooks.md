---
title: "Event Tracking with Action Hooks"
description: "Record custom events on a contact with the fluent_crm/track_event_activity hook in a code snippet, then fetch them from the FluentCRM REST API."
slug: "event-tracking-with-action-hooks"
category: "event-tracking"
order: 0
---

# Event Tracking with Action Hooks

If you want to run Event Tracking with Action Hook then you will need a snippet plugin. Here we are using the **[FluentSnippets](https://wordpress.org/plugins/easy-code-manager/)** WordPress plugin. This hook is free. It only works while the **Event Tracking Module** is enabled in FluentCRM **Addons**. If it's off, nothing is recorded.

After that navigate the **Fluentsnippets** and click **Create Your First Snippet** or **New Snippet**.

![fluent snippets](/event-tracking/event-tracking-with-action-hooks/Fluent-Snippets-scaled.webp)

Then copy this **code** and paste it into your Snippets Php code section image below.

```
do_action('fluent_crm/track_event_activity', [
    'event_key' => 'fcrm_event_tested',
    'title'     => 'Testing FluentCRM Event',
    'value'     => 'This is my event value with plain Text',
    'email'     => 'success+3000@simulator.amazonses.com',
    'provider'  => 'woocommerce'
], true);
```

Here change your **event key**, **title**, **value**, **email**, and **provider** name as you want. `event_key` and `title` are required. `provider` is optional and defaults to `custom`. The second argument (`true`) makes the event repeatable: if the contact already has an event with the same key and title, FluentCRM replaces its value and adds 1 to its counter instead of creating a new record. Then activate this snippet.

![paste php code](/event-tracking/event-tracking-with-action-hooks/paste-php-code-2.webp)

Now to see your event tracked go to FluentCRM contact.

![rjax eventv tracking 03](/event-tracking/event-tracking-with-action-hooks/Rjax-eventv-tracking-03-scaled.webp)

## Get events of a single contact

If you want to see the event tracking of a single contact, let's see how you can do that.

API: https://your-domain.com/wp-json/fluent-crm/v2/subscribers/{ID}/tracking-events

The request must be authenticated as a user with permission to view contacts. The Event Tracking Module must be enabled, or the endpoint returns **Event Tracker is not enabled**. The response is a paginated list of events, newest first.

Then You will get a response like this:

![single contact event tracking 04](/event-tracking/event-tracking-with-action-hooks/single-contact-event-tracking-04.webp)
