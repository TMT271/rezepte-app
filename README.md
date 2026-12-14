# Meine Rezepte

Persönliche Rezept-App fürs iPhone: Rezepte per Link, YouTube oder Foto mit KI einlesen, nach Zutaten suchen und festhalten, wann und wie oft ein Gericht gekocht wurde.

## Funktionen

- Einheitliche Rezeptansicht: Bild, Zutaten zum Abhaken, nummerierte Schritte
- Portionen anpassen, Mengen werden automatisch umgerechnet
- "Heute gekocht" mit Datum, Zähler und Terminliste
- Suche nach Zutaten (z. B. "Aubergine") und Sortierung nach "lange nicht gekocht"
- KI-Import per Link (Webseite, YouTube) oder Foto über die Claude API, mit Prüfung vor dem Speichern
- Sicherung als Datei oder Text

## Datenschutz

Rezepte und API-Schlüssel liegen nur im Browser-Speicher des Geräts. Der Schlüssel wird ausschließlich an die Anthropic API geschickt.

## Aufbau

Eine statische Web-App ohne Build-Schritt (`index.html`), installierbar über "Zum Home-Bildschirm". `vendor/` enthält das gebündelte Anthropic TypeScript SDK (v1.20.0).
