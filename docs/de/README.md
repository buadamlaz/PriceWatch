<p align="center">
  <img src="../../assets/logo/pricewatch-logo-256.png" width="128" alt="PriceWatch-Logo">
</p>

<h1 align="center">PriceWatch</h1>

<p align="center">
  <b>Leg deinen Preis fest. Wir behalten ihn im Blick.</b><br>
  Preise in jedem Onlineshop verfolgen. Zielpreis setzen, bei Preissenkung Bescheid bekommen.<br>
  Kein Konto. Keine Werbung. Kein Tracking.
</p>

<p align="center">
  <a href="../../README.md">English</a> · <a href="../tr/README.md">Türkçe</a> · <b>Deutsch</b> · <a href="../es/README.md">Español</a> · <a href="../fr/README.md">Français</a> · <a href="../ru/README.md">Русский</a><br>
  <a href="PRIVACY.md">Datenschutzerklärung</a>
</p>

<p align="center">
  <a href="https://chromewebstore.google.com/detail/pricewatch/neabiodpgpebbbjllfcecgjhenglaemb"><img src="https://img.shields.io/badge/Zu%20Chrome%20hinzuf%C3%BCgen-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Zu Chrome hinzufügen" height="40"></a>
</p>

## Was ist PriceWatch?

PriceWatch ist eine Chrome-Erweiterung, die Produktpreise für dich beobachtet. Klicke in einem
beliebigen Shop mit der rechten Maustaste auf einen Preis, lege fest, wie viel du zahlen möchtest,
und PriceWatch prüft die Seite im Hintergrund. Sobald der Preis dein Ziel erreicht, erfährst du es
sofort.

Es funktioniert auf jeder Website, nicht nur in einer festen Liste unterstützter Shops: Du zeigst
auf den Preis, PriceWatch merkt sich, wo er steht.

## Highlights

- 🎯 **Funktioniert in jedem Onlineshop.** Rechtsklick auf den Preis, auswählen, fertig.
  Aufgeteilte Preise (z. B. `100` + `,84` in getrennten Teilen) werden automatisch erkannt.
- ⚡ **Zwei Scan-Modi.** Ein schneller Modus für normale Seiten und ein vollständiger Seitenaufbau
  für Shops, die ihre Preise per JavaScript anzeigen. Die automatische Erkennung wählt den passenden.
- ⏱️ **Dein Zeitplan.** Prüfung alle paar Minuten oder alle paar Stunden, pro Produkt.
- 🔔 **Benachrichtigungen nach Wunsch.** Ein roter Zähler am Symbol in der Symbolleiste für jede
  Preissenkung, die du noch nicht gesehen hast, dazu Browser-Benachrichtigung, Ton (9 zur Auswahl),
  dein eigener Telegram-Bot, Gotify oder ein Webhook (Discord, Slack und andere).
- 📈 **Preisverlauf.** Ein Diagramm aller Prüfungen und die prozentuale Veränderung seit der letzten.
- 🗂️ **Kategorien.** Produkte in Kategorien und Unterkategorien ordnen; alles durchsuchen.
- 🔒 **Datenschutz von Anfang an.** Kein Konto, keine Analyse, kein eigener Server. Deine Liste
  bleibt in deinem Browser.
- 🌓 **Hell oder dunkel.** Folgt standardmäßig deinem Browser; jederzeit mit dem Sonne/Mond-Schalter
  umschaltbar.
- 🌍 **6 Sprachen.** English, Türkçe, Deutsch, Español, Français, Русский.

## So funktioniert es

1. Öffne eine Produktseite und klicke mit der rechten Maustaste auf den Preis → **Diesen Preis verfolgen**.
2. Klicke auf das Preis-Element, um es zu bestätigen.
3. Lege einen Zielpreis und die Prüfhäufigkeit fest. Speichern.
4. PriceWatch prüft die Seite nach Zeitplan und benachrichtigt dich, wenn der Preis dein Ziel erreicht.

Wenn du zum ersten Mal ein Produkt auf einer neuen Website verfolgst, fragt Chrome, ob PriceWatch
diese Website lesen darf. PriceWatch fragt nie nach Zugriff auf alle Websites auf einmal.

## Screenshots

**Alle Tracker auf einen Blick**: aktueller Preis, Ziel, Veränderung und nächste Prüfung.

![Tracker-Liste](../../assets/screenshots/de/1-trackers.png)

**Preisverlauf für jedes Produkt**, hier im dunklen Design.

![Produktdetails mit Preisdiagramm](../../assets/screenshots/de/2-detail-dark.png)

**Produkt hinzufügen**: Rechtsklick auf den Preis auf der Seite, dann das Ziel festlegen. Währung
und Zahlenformat werden für dich erkannt.

![Preis-Tracker hinzufügen](../../assets/screenshots/de/3-add-tracker.png)

**Einstellungen**: Sprache, Benachrichtigungston, Telegram, Gotify und Webhooks.

![Einstellungen](../../assets/screenshots/de/4-settings-dark.png)

<sub>Die Screenshots zeigen Beispieldaten.</sub>

## Benachrichtigungskanäle

| Kanal | Was du brauchst |
|---|---|
| Browser-Benachrichtigung | Nichts |
| Ton | Nichts (einen von 9 Tönen in den Einstellungen wählen) |
| Zähler in der Symbolleiste | Nichts. Immer aktiv: zählt die ungesehenen Preissenkungen und wird beim Öffnen von PriceWatch zurückgesetzt |
| Telegram | Eigenes Bot-Token und Chat-ID (über @BotFather) |
| Gotify | URL deines Gotify-Servers und ein Anwendungs-Token |
| Webhook | Jede URL, die einen JSON-POST annimmt. Discord- und Slack-Webhooks funktionieren direkt |

## Datenschutz

PriceWatch hat keine Benutzerkonten, keine Analyse, keine Werbung und keinen eigenen Server. Es
verbindet sich nur mit den Produktseiten, die du verfolgst, und, falls eingerichtet, mit deinem
eigenen Telegram-Bot, Gotify-Server oder Webhook. Deine Produkte, dein Preisverlauf und deine
Einstellungen verlassen nie deinen Browser.

Lies die vollständige [Datenschutzerklärung](PRIVACY.md).

## Versionshinweise

Siehe [CHANGELOG.md](../../CHANGELOG.md) (auf Englisch).

## Kontakt

Fragen, Ideen oder Fehlermeldungen? Bitte eröffne ein Issue in diesem Repository.
