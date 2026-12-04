---
title: "RTL Support"
description: "FluentCRM loads a right-to-left layout on its own when your site language is Arabic, Hebrew, Persian, or Urdu. See what gets mirrored and the known limits."
slug: "rtl-support"
category: "miscellaneous"
order: 0
---

# RTL Support

Starting with v3, FluentCRM ships with native **right-to-left (RTL)** language support. If your WordPress site is configured in Arabic, Hebrew, Persian, Urdu, or any other RTL language, FluentCRM automatically loads its RTL stylesheet so menus, tables, modals, and the email builder all render in the correct reading direction.

## How RTL is activated

You don't need to flip a switch in FluentCRM – the plugin detects RTL automatically using WordPress's locale.

1. Go to **Settings → General** in WordPress and confirm the **Site Language** is set to an RTL language (e.g. *العربية*, *עברית*, *فارسی*, *اردو*).
2. Save the WordPress settings.
3. Reload any FluentCRM screen – the layout flips to RTL.

Internally, FluentCRM checks `is_rtl()` and loads `admin_rtl.css` on top of the standard admin stylesheet whenever the helper returns `true`.

## What gets mirrored

-   **Admin shell** – Sidebar, breadcrumbs, primary menu, and tabs are mirrored.
-   **Tables and lists** – Column order, row actions, and bulk-action bar.
-   **Forms and modals** – Labels, helper text, and buttons.
-   **Email builder** – The Gutenberg block editor follows WordPress's own RTL handling, so blocks read correctly while you compose.
-   **Reports and charts** – Tooltip alignment and legend placement.

## Tips & known limitations

-   **Emails follow the site direction.** When your site is RTL, FluentCRM's email templates add `dir="rtl"` to the email wrapper and load RTL email styles, so you don't need to set the direction yourself. Check a test email in your mail client, as clients render RTL differently.
-   **Custom theme overrides** that target FluentCRM's admin CSS can leak left-aligned spacing back in. If a panel still looks mis-aligned, check whether your theme is enqueueing CSS on the admin side.
-   **Dark Mode** works alongside RTL – see [Dark Mode](/dark-mode).

## Switching back to LTR

To switch back to a left-to-right layout, change the WordPress **Site Language** at **Settings → General** to an LTR language and save. FluentCRM will stop loading the RTL stylesheet on the next page load.
