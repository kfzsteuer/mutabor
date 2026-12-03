# MUTABOR – Website

Testversion: https://kfzsteuer.github.io/mutabor/

## Bearbeiten

Fast alles steckt in `index.html`. Öffne sie in VS Code. Die Datei hat vier Teile:

1. **`<style>`** ganz oben ist das Aussehen: Farben, Schrift, Abstände.
2. **Der HTML-Teil** in der Mitte sind die Texte, die man auf der Seite liest.
3. **Das erste `<script>`** sind die Inhalte. Hier trägst du Sachen ein:
   - `NEXT`: das nächste Event
   - `ARCHIVE`: vergangene Events mit Line-up, Fotos und Instagram-Link
   - `RESIDENTS`: die Artists mit Foto, Text und Links
4. **Das zweite `<script>`** ganz unten sorgt dafür, dass alles funktioniert, also Archiv, Filter, Formular und Animationen. Das musst du normalerweise nicht anfassen.

## Dateien

- `img/` – Bilder, Artist-Fotos liegen in `img/residents/`, Archiv-Fotos in `img/archive/`
- `video/` – Hintergrundvideos
- `fonts/` – Schrift (Syne)
- `logo.png` – Logo

## Vor dem richtigen Start

- In `index.html` die Zeile `<meta name="robots" content="noindex, nofollow">` löschen, damit Google die Seite findet.
- Im Datenschutz den Hoster eintragen.
