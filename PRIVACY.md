# PriceWatch Privacy Policy

**English** · [Türkçe](docs/tr/PRIVACY.md) · [Deutsch](docs/de/PRIVACY.md) · [Español](docs/es/PRIVACY.md) · [Français](docs/fr/PRIVACY.md) · [Русский](docs/ru/PRIVACY.md)

_Last updated: 5 December 2026_

PriceWatch is a Chrome extension that tracks product prices on web pages you choose. This policy
explains what data the extension handles and where it goes.

## The short version

- No account, no sign-in.
- No analytics, no crash reporting, no advertising, no tracking.
- PriceWatch has no server of its own. We never receive your data.
- Everything you save stays in your browser's local extension storage.

## Data stored on your device

PriceWatch stores the following in Chrome's local extension storage (`chrome.storage`) on your
computer only:

- The products you track: page address (URL), the name you gave it, the position of the price on
  the page (a CSS selector), your target price, check interval and notification choices.
- Price history for each product (up to the last 200 checks).
- Your categories and settings (language, sound, default wait time).
- If you set them up: your Telegram bot token and chat ID, your Gotify server address and token,
  and your webhook address.
- A random identifier created on install. It never leaves your device and is not used today.
- For troubleshooting, a copy of the page content from the most recent check of each product. This
  copy is temporary and is deleted when the browser closes.

This data is not synced to your Google account and is not sent to us. Uninstalling the extension
deletes it.

## Network connections

PriceWatch connects to the internet only for these purposes:

1. **The product pages you track.** To read the current price, PriceWatch loads each tracked page
   on the schedule you set. In fast mode the page is downloaded without your cookies. In full page
   mode the page is opened in a minimized browser window, exactly as if you had visited it, so the
   shop sees a normal visit from your browser, including its cookies.
2. **Notification services you configure yourself.** When a price reaches your target and you have
   enabled them, PriceWatch sends a short message (product name, price and page address) directly
   from your browser to:
   - Telegram (`api.telegram.org`), using your own bot,
   - your own Gotify server,
   - the webhook address you entered (for example Discord or Slack).

   These services are operated by third parties under their own privacy policies.

PriceWatch sends nothing anywhere else.

## Permissions

- **Access to a site** is requested one site at a time, only when you start tracking a product
  there or set up a notification service. You can revoke it at any time in Chrome's extension
  settings.
- **Scripting / active tab**: to let you pick the price on the page you are viewing, and to read the
  price in full page mode.
- **Storage, alarms**: to save your list and run checks on schedule.
- **Notifications, offscreen**: to show browser notifications and play the alert sound.
- **Context menus**: for the "Track this price" right-click item.
- **Declarative net request**: to remove the extension's `Origin` header from requests sent to the
  notification services you configured, because some servers reject requests that carry it. It is
  not used on any other traffic.

## Children

PriceWatch is not directed at children and does not knowingly handle data from children.

## Changes

If this policy changes, the new version will be published here with a new date.

## Contact

Please open an issue in this GitHub repository.
