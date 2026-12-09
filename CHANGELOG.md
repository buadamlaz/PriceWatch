# Changelog

## 1.2.0 — 2026-12-09

A redesign of the whole dashboard, plus backups.

### Added
- **Backup and restore** (Settings): save all your trackers with their full price history, your
  categories and settings to one JSON file, and load it back on this or another computer.
  Choose to **replace** your current data or **merge** with it (products you already track are
  updated, not added twice). You can leave your Telegram, Gotify and webhook details out of the
  file. Before a restore, PriceWatch offers to download a copy of your current data first, and
  shows where the backup would send your notifications.
- **New Watchlist**: three summary cards (tracked, dropped in the last 24 hours, needs
  attention), filters (All, Dropped, Paused, Issues) with counts, sorting, and a mini chart of
  each product's recent prices.
- **Select several products** to pause, resume, check, move or delete them at once.
- **Drag a product onto a category** in the sidebar to move it. The sidebar shows how many
  products each category holds.
- **Product page**: current, lowest and highest price, a price chart for 7 days, 30 days or all
  time, the price history and a buying tip ("the lowest price recorded so far").
- **Pause and resume** right from each row of the list.
- **Quick targets** on the add form: one click sets the alert to 5, 10, 15 or 20 % below the
  current price, and the form shows how far below the current price your target is.
- **Refreshed notification sounds**: 12 to choose from, all at the same volume. New installs
  use "Phone" by default; your current choice is kept.
- A 🎉 at the end of the "Price dropped" notification.

### Changed
- **Add / edit form**: the price read from the page is now shown large at the top with the
  product name. Check frequency is one click (15 min … once a day, or custom). Technical fields
  (address, selector, number format, scan mode, wait time) are under **Advanced**.
- **Toolbar popup**: a short summary instead of a list: how many products are tracked, working,
  paused or with issues, drops in the last 24 hours (only when there are some) and the last check.
- **Settings**: Telegram, Gotify and Webhook are grouped in one card.
- Price history keeps much longer periods: a run of checks at the same price is stored once.
- Stronger contrast for green buttons, warning texts and store badges; form labels are linked to
  their fields; long titles and buttons no longer run off narrow windows.

### Fixed
- **"Check now" notifies you again** when the price is already below your target. Before, you
  were notified only once until the price went back above the target.
- Notifications now always use the language chosen in Settings (they could fall back to English).
- Changing a tracker's target notifies you again if the price is already below the new target.
- The tick in checkboxes is centred; numbers and labels in the filter buttons are aligned.
- Prices with cents always show two decimals ("1,234.50" instead of "1,234.5").

### Security
- Only `http(s)` addresses can be tracked or opened as links.
- Messages to the extension are accepted only from its own pages (the page picker may only report
  the picked price).
- The picker ignores clicks and keys simulated by the page.
- "View last capture" opens the page source as plain text.
- `@everyone` / `@here` in product names cannot ping a Discord or Slack channel.
- Backups are checked field by field before anything is saved; files that are broken, too large
  or from a newer version are refused.

## 1.1.0 — 2026-12-08

### Added
- **Drag and drop categories** in the sidebar: drop on a category to make it a subcategory,
  on its top or bottom edge to reorder, or on **All** to move it back to the top level.

### Fixed
- A category created from the add form ("+ New category…") now appears in the sidebar right away.
- The sidebar no longer shifts by a pixel while the page scrolls.

### Changed
- The list heading is now **Watchlist**.
- Settings moved to a gear button at the bottom of the sidebar, next to the theme picker.

## 1.0.1 — 2026-12-07

### Fixed
- Clicking text without a number while picking (a feature label such as "Wireless", a "Yes"
  cell) no longer saves it as the price. The picker frames such text in red, says there is no
  price there and stays open until you click the price itself.
- The add form now shows "No price found" if the picked text has no number, blocks saving and
  offers **Pick again**, which reopens the product page with the picker.
- Picking a new price while the add form was already open no longer kept showing the old pick.

### Changed
- The add / edit tracker form is split into cards in two columns (Product and Notifications on
  the left, Price target and Scanning on the right), like Settings, so it fits on one screen.
- Settings and the tracker form use the full window width; below 1100 px they switch to one column.
- Theme: **Light**, **Dark** or **Auto** (follows the browser) in the sidebar, instead of a
  two-way switch.

### Added
- **Default notification channels** in Settings → Notifications: the channels ticked there are
  ticked on every new tracker. On a new install these are browser notification and sound.
- Telegram, Gotify and Webhook cannot be ticked (in Settings or on a tracker) until they are set
  up; they show "Not set up" instead.
- All new texts in the 6 languages.

## 1.0.0 — 2026-12-06, first release

- Track the price of any product on any online store: right-click the price and pick it.
- Automatic handling of prices split into several parts (for example Amazon's whole and decimal parts).
- Currency detected from the text next to the price (€, $, ₺, £, ₽); if it cannot be detected you choose it, there is no silent default.
- Number format (1,234.56 or 1.234,56) guessed from the price you pick.
- Fast and full-page scan modes, with auto-detect.
- Per-product check interval, in minutes or hours.
- Red counter on the toolbar icon for price drops you have not seen yet; it resets when you open PriceWatch.
- Notifications: browser notification, sound (9 sounds), Telegram (your own bot),
  Gotify and webhooks (Discord, Slack and others).
- Price history chart and percentage change indicator.
- Categories and sub-categories, live search.
- Light and dark theme: follows the browser by default, with a sun/moon switch.
- 6 languages: English, Türkçe, Deutsch, Español, Français, Русский.
