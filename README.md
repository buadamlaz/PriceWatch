<p align="center">
  <img src="assets/logo/pricewatch-logo-256.png" width="128" alt="PriceWatch logo">
</p>

<h1 align="center">PriceWatch</h1>

<p align="center">
  <b>Set your price. We'll watch it.</b><br>
  Track prices on any online store. Set a target, get notified when it drops.<br>
  No account. No ads. No tracking.
</p>

<p align="center">
  <b>English</b> · <a href="docs/tr/README.md">Türkçe</a> · <a href="docs/de/README.md">Deutsch</a> · <a href="docs/es/README.md">Español</a> · <a href="docs/fr/README.md">Français</a> · <a href="docs/ru/README.md">Русский</a><br>
  <a href="PRIVACY.md">Privacy Policy</a>
</p>

<p align="center">
  <a href="https://chromewebstore.google.com/detail/pricewatch/neabiodpgpebbbjllfcecgjhenglaemb"><img src="https://img.shields.io/badge/Add%20to%20Chrome-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Add to Chrome" height="40"></a>
</p>

## What is PriceWatch?

PriceWatch is a Chrome extension that watches product prices for you. Right-click a price on any
shop, set the price you are willing to pay, and PriceWatch checks the page in the background. When
the price falls to your target, you hear about it straight away.

It works on any site, not just a fixed list of supported stores: you point at the price, PriceWatch
remembers where it is.

## Highlights

- 🎯 **Works on any online store.** Right-click a price, pick it, done. Split prices
  (like `100` + `,84` in separate parts) are recognised automatically.
- ⚡ **Two scan modes.** A fast mode for ordinary pages and a full page load for shops that build
  their prices with JavaScript. Auto-detect picks the right one for you.
- ⏱️ **Your schedule.** Check every few minutes or every few hours, per product.
- 🔔 **Notifications your way.** A red counter on the toolbar icon for every drop you have not seen yet, plus browser notification, sound (9 to choose from),
  your own Telegram bot, Gotify, or a webhook (Discord, Slack and others).
- 📈 **Price history.** A chart of every check, plus the percentage change since the last one.
- 🗂️ **Categories.** Group products into categories and sub-categories; search across everything.
- 🔒 **Private by design.** No account, no analytics, no server of our own. Your list stays in
  your browser.
- 🌓 **Light or dark.** Follows your browser by default; switch any time with the sun/moon toggle.
- 🌍 **6 languages.** English, Türkçe, Deutsch, Español, Français, Русский.

## How it works

1. Open a product page and right-click the price → **Track this price**.
2. Click the price element to confirm it.
3. Set a target price and how often to check. Save.
4. PriceWatch checks the page on schedule and notifies you when the price reaches your target.

The first time you track a product on a new site, Chrome asks you to allow PriceWatch to read that
site. PriceWatch never asks for access to all sites at once.

## Screenshots

**Your trackers at a glance**: current price, target, change and next check.

![Tracker list](assets/screenshots/en/1-trackers.png)

**Price history for every product**, here in dark mode.

![Product detail with price chart](assets/screenshots/en/2-detail-dark.png)

**Adding a product**: right-click the price on the page, then set your target. The currency and number format are detected for you.

![Add price tracker](assets/screenshots/en/3-add-tracker.png)

**Settings**: language, notification sound, Telegram, Gotify and webhooks.

![Settings](assets/screenshots/en/4-settings-dark.png)

<sub>Screenshots use sample data.</sub>

## Notification channels

| Channel | What you need |
|---|---|
| Browser notification | Nothing |
| Sound | Nothing (pick one of 9 sounds in Settings) |
| Toolbar counter | Nothing. Always on: counts the drops you have not seen and resets when you open PriceWatch |
| Telegram | Your own bot token and chat ID (from @BotFather) |
| Gotify | Your Gotify server URL and an application token |
| Webhook | Any URL that accepts a JSON POST. Discord and Slack webhooks work as-is |

## Privacy

PriceWatch has no user accounts, no analytics, no ads and no server of its own. It connects only to
the product pages you choose to track and, if you set them up, to your own Telegram bot, Gotify
server or webhook. Your products, price history and settings never leave your browser.

Read the full [Privacy Policy](PRIVACY.md).

## Release notes

See [CHANGELOG.md](CHANGELOG.md).

## Contact

Questions, ideas or bug reports? Please open an issue in this repository.
