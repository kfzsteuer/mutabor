# MUTABØR – Website (Testversion)

**Live-Test:** https://kfzsteuer.github.io/mutabor/

Alles steckt in **einer Datei: `index.html`** – in VS Code öffnen und bearbeiten:

1. `<style>` oben – Design. Farben, Rundungen und Schatten in `:root` (Akzent `--ice` = Cyan aus dem Mutabør-Logo).
2. HTML in der Mitte – Seite & Texte (Hero, Über uns, Leistungen, Kontakt, Impressum, Datenschutz).
3. Erstes `<script>` – **Inhalte**: `NEXT` (nächste Events), `ARTIST_RIDER`, `ARCHIVE`, `RESIDENTS`.
4. Zweites `<script>` – Logik (Parallax-Tiefe, Profile, Archiv, Formular), normalerweise nicht anfassen.

Schriften (lokal in `fonts/`): **Saira** für MUTABØR, Spruch, Überschriften (breit) sowie Daten/Labels/Namen (schmal) – Breite über `font-stretch` (50–125 %); **Manrope** für Fließtext. Slogan im Hero: „welcome to the afterlife.“

Hintergrund-Video: `video/druckerei-loop.mp4` (Loop aus den Druckerei-Fotos mit dezentem Verzerr-Look, 0,6 MB). Zum Tauschen eine eigene MP4 dort ablegen und den Dateinamen in `index.html` bei `<video id="bgVideo">` ändern.

Bilder: `img/` (Hintergründe) und `img/residents/` (Artists). Schriften: `fonts/`. Logo: `logo.png`.

Lokal ansehen: in VS Code die Erweiterung „Live Server“ installieren → Rechtsklick auf `index.html` → „Open with Live Server“.

Änderung online stellen: Datei auf GitHub ändern bzw. pushen – nach ca. 1 Minute ist sie unter dem Link oben aktuell.

**Vor dem echten Livegang:** in `index.html` die Zeile `<meta name="robots" content="noindex, nofollow">` löschen, Hoster im Datenschutz eintragen, Artist-Rider bestätigen.
