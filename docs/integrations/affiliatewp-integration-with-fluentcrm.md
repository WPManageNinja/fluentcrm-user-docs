---
title: "AffiliateWP integration with FluentCRM"
description: "With FluentCRM Pro and AffiliateWP, start automations on New Affiliate Joined and filter contacts by referrals, earnings and affiliate status."
slug: "affiliatewp-integration-with-fluentcrm"
category: "integrations"
order: 0
---

# AffiliateWP integration with FluentCRM

[**AffiliateWP**](https://affiliatewp.com/) turns any WordPress site into a fully fledged affiliate program. The [**FluentCRM**](https://fluentcrm.com/) Pro integration brings that affiliate data into your CRM, so you can automate onboarding, segment your affiliates, and filter contacts by referral activity.

This article walks you through enabling the integration and the automation trigger, segment, filters, import, and smart codes that become available.

>[!Note]
> This feature requires **FluentCRM Pro**. [See what's included →](/how-to-install-upgrade-and-activate-license)

## Connecting FluentCRM with AffiliateWP

Both plugins must be active for the integration to load.

1. Make sure **FluentCRM Pro** and **AffiliateWP** are installed and activated.
2. Go to **FluentCRM > Settings > Integrations**.
3. Confirm that **AffiliateWP** appears in the integration list with an **Active** badge.

## Automation trigger for AffiliateWP

Go to **FluentCRM > Automations**, click **+ New Automation**, and select the **AffiliateWP** category in the trigger list.

The integration adds one trigger:

-   **New Affiliate Joined** - Starts when an affiliate is approved, or registers directly with the **Active** status. Use it to kick off an onboarding sequence with promo banners, tracking links, and best-practice tips.

In the trigger settings, choose the **Subscription Status** for new contacts. Tick **Allow this event to restart the automation for the same contact** if an affiliate who becomes active again should re-enter the automation. Under **If the contact already exists**, choose what happens when the affiliate is already a contact.

## Dynamic segment for AffiliateWP

FluentCRM Pro adds a system segment called **Active Affiliates (AffiliateWP)**. It appears on the Segments page on its own, so you don't create it. Use it to target your affiliates as a single audience without maintaining a list by hand.

1. Go to **FluentCRM > Contacts > Segments**.
2. Open **Active Affiliates (AffiliateWP)**, marked **System Defined**.

The segment has no settings to adjust. It contains your subscribed contacts that have an AffiliateWP affiliate record, and it updates as your data changes. You can use it as the audience for any campaign, recurring campaign, or email sequence.

To narrow affiliates by status or earnings, use the Advanced Filter described below instead.

## Advanced Filter and automation conditions

In the contacts **Advanced Filter** and in automation conditions, FluentCRM Pro adds an **AffiliateWP** group with these options:

-   **Is Affiliate**
-   **Affiliate ID**
-   **Total Referrals**
-   **Status** (Active, Inactive, or Pending)
-   **Earnings**
-   **Unpaid Earnings**
-   **Registration Date**
-   **Last Payout Date**

## Import your affiliates

To bring existing affiliates into FluentCRM, click **Import** on the Contacts page and choose **AffiliateWP** as the source. Continue to the final step and click **Sync AffiliateWP Affiliates Now**. After the sync, you can segment affiliates with the filters above.

## Smart codes

When AffiliateWP is active, FluentCRM exposes an **AffiliateWP** group of smart codes you can use inside campaigns and emails:

-   <code>&#123;&#123;aff_wp.affiliate_id&#125;&#125;</code> - The contact's affiliate ID.
-   <code>&#123;&#123;aff_wp.status&#125;&#125;</code> - The affiliate's status.
-   <code>&#123;&#123;aff_wp.earnings&#125;&#125;</code> - Total earnings.
-   <code>&#123;&#123;aff_wp.unpaid_earnings&#125;&#125;</code> - Current unpaid balance.
-   <code>&#123;&#123;aff_wp.referrals&#125;&#125;</code> - Number of referrals.
-   <code>&#123;&#123;aff_wp.visits&#125;&#125;</code> - Number of visits.
-   <code>&#123;&#123;aff_wp.date_registered&#125;&#125;</code> - Registration date.
-   <code>&#123;&#123;aff_wp.payment_email&#125;&#125;</code> - Payment email.
-   <code>&#123;&#123;aff_wp.last_payout_amount&#125;&#125;</code> - Amount of the last payout.
-   <code>&#123;&#123;aff_wp.last_payout_date&#125;&#125;</code> - Date of the last payout.

Combine these with [Conditional Sections](/conditional-sections-in-fluentcrm-email-editor) to show different content to high performers and dormant affiliates.

## Use cases

-   **Onboarding sequence:** Trigger on **New Affiliate Joined**, send a welcome email, schedule a 3-day "first sale" tip, then tag the contact as *Onboarded*.
-   **Re-activation campaign:** Use the **AffiliateWP** Advanced Filter to find affiliates with a low **Total Referrals** count, then send a re-engagement email featuring new promo materials.
-   **Quarterly performance digest:** Build a recurring campaign that uses smart codes to deliver each affiliate's stats every quarter.
