# Changelog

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
