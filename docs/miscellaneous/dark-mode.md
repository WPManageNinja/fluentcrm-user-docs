---
title: "Dark Mode"
description: "Switch the FluentCRM admin to the Light, Dark, or System theme from the header icon, and see how the per-browser setting affects charts and email previews."
slug: "dark-mode"
category: "miscellaneous"
order: 0
---

# Dark Mode

FluentCRM v3 ships with a system-wide **Dark Mode** so you can work in low-light environments without straining your eyes. The preference is stored in your browser, which means each member of your team can pick the theme they prefer.

## Toggle Dark Mode

1. From any FluentCRM screen, click the theme icon (sun/moon) in the top-right header.
2. Choose **Light**, **Dark**, or **System** from the dropdown. **System** follows your operating system's light or dark setting.
3. The interface switches immediately – no save button, no page reload.
4. To switch back, open the dropdown again and choose **Light**.

## How the preference is stored

Your choice is saved in your browser's local storage, so it applies per browser rather than per WordPress user or device. If you log in from another browser or device, set the theme there again. It does **not** affect the WordPress admin colour scheme outside FluentCRM, and it does not affect what other team members see.

## Compatibility

-   **Charts and reports** automatically adapt to the dark palette so contrast and legibility stay consistent.
-   **Email previews** continue to render with the light background that subscribers will actually see in their inbox – Dark Mode only restyles the FluentCRM admin chrome.
-   **RTL support** works alongside Dark Mode. If your site uses a right-to-left language, see [RTL Support](/rtl-support).
-   **Third-party plugins** that hook into FluentCRM's admin pages may not honour Dark Mode if they ship their own CSS – this is rare but worth knowing if you notice a single panel still rendering in light theme.
