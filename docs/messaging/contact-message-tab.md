---
title: "Contact Message Tab"
description: "Use the Message tab on a FluentCRM contact profile to read SMS and WhatsApp history, change channel consent status, and send a reply or approved template."
slug: "contact-message-tab"
category: "messaging"
order: 2
---

# Contact Message Tab

Open any contact and you'll find a **Message** tab on their profile. It holds everything you've ever sent them on SMS and WhatsApp, and lets you write to them without going anywhere else.

>[!Note]
> This feature requires **FluentCRM Pro**. [See what's included →](/how-to-install-upgrade-and-activate-license)

You'd reach for the [Unified Inbox](/unified-inbox) when you're working through a queue of conversations. This tab is for the other moment — when you're already reading someone's profile and want to know what you last said to them, right there next to their tags and their purchase history.

## Opening the Tab

Go to **FluentCRM → Contacts**, open a contact, and click **Message** in the row of tabs beneath their details.

The tab appears once the [Messaging module is enabled](/messaging-overview) and at least one channel is active.

## Choosing a Channel

**SMS** and **WhatsApp** buttons sit at the top of the tab. Each channel has its own conversation, its own history, and its own consent status — switching between them switches everything below.

Only channels you've switched on appear here. On a WhatsApp-only site there's no SMS button to choose.

## Chat View

**Chat** is the default: the conversation as the contact sees it, oldest to newest, split by day.

![Contact profile Message tab in Chat view with the WhatsApp conversation, status dropdown, and No Active Session notice](/messaging/contact-message-tab/message-tab-chat-1.webp)

Messages you sent from a template carry a **TEMPLATE** badge, so you can tell a broadcast apart from something typed by hand. Each outgoing message shows its delivery state — a tick when it landed, a red icon when it didn't.

Above the conversation you'll find:

- **The contact's consent status:** A dropdown set to **Subscribed**, **Unsubscribed**, or **Pending**. Change it here when someone asks you to stop by phone or email rather than by replying — contacts who reply `STOP` on WhatsApp are unsubscribed automatically, so you'll usually find this already updated for you. See [how contacts opt themselves out](/whatsapp-activities#how-contacts-opt-themselves-out).
- **Send Template:** Send an approved template. See [WhatsApp Templates](/whatsapp-templates).
- **Refresh:** Pull the latest messages.
- **Expand:** Make the conversation taller for long histories.

>[!Note]
> A fourth status, **Bounced**, can appear on the badge but isn't in the dropdown. FluentCRM sets it when the number can't be reached, so it isn't yours to choose.

### The Session Notice

On WhatsApp, a notice below the conversation tells you what you're allowed to send right now:

> **No Active Session** — Only template messages can be sent

That's WhatsApp's 24-hour rule. When a contact messages you, a 24-hour window opens and you can reply with any free-form text. Once it closes, only an approved template gets through — so the composer gives way to **Send Template** until the contact writes again.

SMS has no such rule. You can message an SMS contact whenever you like, as long as they're subscribed.

## History View

Switch to **History** for the same messages as a table — easier to scan when you're auditing rather than reading.

![Contact profile Message tab in History view showing a table of messages with direction, status, and date columns](/messaging/contact-message-tab/message-tab-history-2.webp)

The columns depend on the channel.

On **WhatsApp**, each row shows:

- **Message:** The message body, with a **Template** tag when it came from one.
- **Direction:** **Outbound** for messages you sent, **Inbound** for the contact's replies.
- **Status:** The message's stored status in capitals, such as `SENT`, `DELIVERED`, `READ`, `FAILED`, `PENDING`, or `RECEIVED` for a contact's reply. Messages that are still queued can also show `SCHEDULED` or `PROCESSING`, and a stopped one shows `CANCELLED`.
- **Date:** When it was created.

On **SMS**, the table has more columns:

- **Message:** The message body.
- **Type:** What kind of message it is, such as a campaign or an automation send.
- **Direction:** **Outbound** or **Inbound**.
- **Source:** The campaign title when the message came from one, otherwise a dash.
- **Status:** A status badge.
- **Sending Time:** When it went out, shown as a relative time.

Use the dropdown above the table to narrow the list. On WhatsApp the options are **All Types**, **Campaign**, and **Custom**. On SMS they are **All Types**, **Campaign**, **Automation**, **Custom SMS**, and **Incoming**. It's a quick way to separate broadcasts from one-to-one conversations.

## What's Next?

- [Work through every conversation in the Unified Inbox](/unified-inbox)
- [Send a WhatsApp campaign](/whatsapp-campaign)
- [Review delivery results across all contacts](/whatsapp-activities)
