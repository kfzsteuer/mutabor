# MUTABØR – Website (Testversion)

**Live-Test:** https://kfzsteuer.github.io/mutabor/

Alles steckt in **einer Datei: `index.html`** – in VS Code öffnen und bearbeiten:

1. `<style>` oben – Design. Farben und Abstände in `:root` (z. B. `--red`).
2. HTML in der Mitte – Seite & Texte (Hero, Über uns, Leistungen, Kontakt, Impressum, Datenschutz).
3. Erstes `<script>` – **Inhalte**: `NEXT` (nächste Events), `ARTIST_RIDER`, `ARCHIVE`, `RESIDENTS`.
4. Zweites `<script>` – Logik, normalerweise nicht anfassen.

Bilder: `img/` (Hintergründe) und `img/residents/` (Artists). Schriften: `fonts/`. Logo: `logo.png`.

Lokal ansehen: in VS Code die Erweiterung „Live Server“ installieren → Rechtsklick auf `index.html` → „Open with Live Server“.

Änderung online stellen: Datei auf GitHub ändern bzw. pushen – nach ca. 1 Minute ist sie unter dem Link oben aktuell.

**Vor dem echten Livegang:** in `index.html` die Zeile `<meta name="robots" content="noindex, nofollow">` löschen, Hoster im Datenschutz eintragen, Artist-Rider bestätigen.
