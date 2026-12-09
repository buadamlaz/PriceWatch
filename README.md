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
  <a href="https://chromewebstore.google.com/detail/pricewatch/neabiodpgpebbbjllfcecgjhenglaemb"><img src="assets/badges/chrome-web-store-en.png" width="238" alt="Available in the Chrome Web Store"></a>
</p>

## What is PriceWatch?

PriceWatch is a Chrome extension that watches product prices for you. Right-click a price on any
shop, set the price you are willing to pay, and PriceWatch checks the page in the background. When
the price falls to your target, you hear about it straight away.

It works on any site, not just a fixed list of supported stores: you point at the price, PriceWatch
remembers where it is.

## Highlights

- 🎯 **Works on any online store.** Right-click a price, pick it, done. Split prices (like `100` + `,84` in separate parts) are recognised automatically.
- 📋 **A watchlist that shows what changed.** Summary cards (tracked, dropped in the last 24 hours, needs attention), filters, sorting and a mini price chart on every row.
- 🧺 **Work on many at once.** Select products to pause, check, move or delete them together, or drag a product onto a category.
- 📈 **A page for every product.** Current, lowest and highest price, a chart for 7 days, 30 days or all time, and a buying tip.
- 💰 **Set a target in one click.** The price read from the page is shown large; one click sets your alert 5, 10, 15 or 20 % below it.
- ⏱️ **Your schedule.** Every 15 minutes, every few hours, once a day or your own interval, per product. A fast and a full page scan mode, picked for you.
- 🔔 **Notifications your way.** A red counter on the toolbar icon, browser notification, sound (12 to choose from), your own Telegram bot, Gotify, or a webhook (Discord, Slack and others).
- 💾 **Backup and restore.** All trackers, price history, categories and settings in one JSON file. Replace or merge when you load it back.
- 🔒 **Private by design.** No account, no analytics, no server of our own. Your list stays in your browser.
- 🌓 **Light, dark or auto.** 🌍 **6 languages:** English, Türkçe, Deutsch, Español, Français, Русский.

## How it works

1. Open a product page and right-click the price → **Track this price**.
2. Click the price element to confirm it.
3. Set a target price and how often to check. Save.
4. PriceWatch checks the page on schedule and notifies you when the price reaches your target.

The first time you track a product on a new site, Chrome asks you to allow PriceWatch to read that
site. PriceWatch never asks for access to all sites at once.

## Screenshots

**Watchlist**: every product's price, its latest change and a mini chart; filter, sort, select several at once.

<table>
  <tr>
    <th width="50%">Light</th>
    <th width="50%">Dark</th>
  </tr>
  <tr>
    <td><img src="assets/screenshots/en/1-trackers.png" alt="Watchlist (Light)"></td>
    <td><img src="assets/screenshots/en/1-trackers-dark.png" alt="Watchlist (Dark)"></td>
  </tr>
</table>

**Product page**: price chart, lowest and highest price, tracking settings and a buying tip.

<table>
  <tr>
    <th width="50%">Light</th>
    <th width="50%">Dark</th>
  </tr>
  <tr>
    <td><img src="assets/screenshots/en/2-detail.png" alt="Product page (Light)"></td>
    <td><img src="assets/screenshots/en/2-detail-dark.png" alt="Product page (Dark)"></td>
  </tr>
</table>

**Adding a product**: the price read from the page, quick targets, check frequency and notifications on one screen.

<table>
  <tr>
    <th width="50%">Light</th>
    <th width="50%">Dark</th>
  </tr>
  <tr>
    <td><img src="assets/screenshots/en/3-add-tracker.png" alt="Add a price tracker (Light)"></td>
    <td><img src="assets/screenshots/en/3-add-tracker-dark.png" alt="Add a price tracker (Dark)"></td>
  </tr>
</table>

**Settings**: language, sound, default channels, backup and restore, Telegram, Gotify and webhooks.

<table>
  <tr>
    <th width="50%">Light</th>
    <th width="50%">Dark</th>
  </tr>
  <tr>
    <td><img src="assets/screenshots/en/4-settings.png" alt="Settings (Light)"></td>
    <td><img src="assets/screenshots/en/4-settings-dark.png" alt="Settings (Dark)"></td>
  </tr>
</table>

<sub>Screenshots use sample data.</sub>

## Notification channels

| Channel | What you need |
|---|---|
| Browser notification | Nothing |
| Sound | Nothing (pick one of 12 sounds in Settings) |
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
