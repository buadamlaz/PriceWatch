# PriceWatch Datenschutzerklärung

[English](../../PRIVACY.md) · [Türkçe](../tr/PRIVACY.md) · **Deutsch** · [Español](../es/PRIVACY.md) · [Français](../fr/PRIVACY.md) · [Русский](../ru/PRIVACY.md)

_Zuletzt aktualisiert: 5. Dezember 2026_

PriceWatch ist eine Chrome-Erweiterung, die Produktpreise auf Webseiten verfolgt, die du auswählst.
Diese Erklärung beschreibt, welche Daten die Erweiterung verarbeitet und wohin sie gelangen.

_Maßgeblich ist die [englische Fassung](../../PRIVACY.md); diese Übersetzung dient der Information._

## Kurz gesagt

- Kein Konto, keine Anmeldung.
- Keine Analyse, keine Absturzberichte, keine Werbung, kein Tracking.
- PriceWatch hat keinen eigenen Server. Wir erhalten deine Daten nie.
- Alles, was du speicherst, bleibt im lokalen Erweiterungsspeicher deines Browsers.

## Auf deinem Gerät gespeicherte Daten

PriceWatch speichert Folgendes ausschließlich im lokalen Chrome-Erweiterungsspeicher
(`chrome.storage`) auf deinem Computer:

- Die Produkte, die du verfolgst: Seitenadresse (URL), der Name, den du vergeben hast, die Position
  des Preises auf der Seite (ein CSS-Selektor), dein Zielpreis, das Prüfintervall und deine
  Benachrichtigungseinstellungen.
- Den Preisverlauf jedes Produkts (bis zu den letzten 200 Prüfungen).
- Deine Kategorien und Einstellungen (Sprache, Ton, Standard-Wartezeit).
- Falls eingerichtet: dein Telegram-Bot-Token und deine Chat-ID, die Adresse und das Token deines
  Gotify-Servers sowie deine Webhook-Adresse.
- Eine zufällige Kennung, die bei der Installation erzeugt wird. Sie verlässt nie dein Gerät und
  wird derzeit nicht verwendet.
- Zur Fehlersuche eine Kopie des Seiteninhalts der letzten Prüfung jedes Produkts. Diese Kopie ist
  vorübergehend und wird beim Schließen des Browsers gelöscht.

Diese Daten werden nicht mit deinem Google-Konto synchronisiert und nicht an uns gesendet. Beim
Deinstallieren der Erweiterung werden sie gelöscht.

## Netzwerkverbindungen

PriceWatch verbindet sich nur zu diesen Zwecken mit dem Internet:

1. **Die Produktseiten, die du verfolgst.** Um den aktuellen Preis zu lesen, lädt PriceWatch jede
   verfolgte Seite nach deinem Zeitplan. Im schnellen Modus wird die Seite ohne deine Cookies
   heruntergeladen. Im Vollseiten-Modus wird die Seite in einem minimierten Browserfenster geöffnet,
   genau als hättest du sie besucht; der Shop sieht also einen normalen Besuch aus deinem Browser,
   einschließlich seiner Cookies.
2. **Benachrichtigungsdienste, die du selbst einrichtest.** Wenn ein Preis dein Ziel erreicht und du
   sie aktiviert hast, sendet PriceWatch eine kurze Nachricht (Produktname, Preis und Seitenadresse)
   direkt aus deinem Browser an:
   - Telegram (`api.telegram.org`) über deinen eigenen Bot,
   - deinen eigenen Gotify-Server,
   - die von dir eingegebene Webhook-Adresse (zum Beispiel Discord oder Slack).

   Diese Dienste werden von Dritten nach deren eigenen Datenschutzbestimmungen betrieben.

PriceWatch sendet nichts an andere Stellen.

## Berechtigungen

- **Zugriff auf eine Website** wird jeweils nur für eine Website angefragt, und nur wenn du dort ein
  Produkt verfolgst oder einen Benachrichtigungsdienst einrichtest. Du kannst ihn jederzeit in den
  Erweiterungseinstellungen von Chrome widerrufen.
- **Scripting / aktiver Tab**: damit du den Preis auf der gerade angezeigten Seite auswählen kannst
  und um den Preis im Vollseiten-Modus zu lesen.
- **Speicher, Alarme**: um deine Liste zu speichern und Prüfungen nach Zeitplan auszuführen.
- **Benachrichtigungen, Offscreen**: um Browser-Benachrichtigungen anzuzeigen und den Hinweiston
  abzuspielen.
- **Kontextmenüs**: für den Rechtsklick-Eintrag „Diesen Preis verfolgen“.
- **Declarative Net Request**: um den `Origin`-Header der Erweiterung aus Anfragen an die von dir
  eingerichteten Benachrichtigungsdienste zu entfernen, weil manche Server Anfragen mit diesem
  Header ablehnen. Für anderen Datenverkehr wird es nicht verwendet.

## Kinder

PriceWatch richtet sich nicht an Kinder und verarbeitet wissentlich keine Daten von Kindern.

## Änderungen

Wenn sich diese Erklärung ändert, wird die neue Fassung hier mit neuem Datum veröffentlicht.

## Kontakt

Bitte eröffne ein Issue in diesem GitHub-Repository.
