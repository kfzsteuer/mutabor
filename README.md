# MUTABØR – Website (Testversion)

**Live-Test:** https://kfzsteuer.github.io/mutabor/

Alles steckt in **einer Datei: `index.html`** – in VS Code öffnen und bearbeiten:

1. `<style>` oben – Design. Farben, Rundungen und Schatten in `:root` (Akzent `--ice` = Cyan aus dem Mutabør-Logo).
2. HTML in der Mitte – Seite & Texte (Hero, Über uns, Leistungen, Kontakt, Impressum, Datenschutz).
3. Erstes `<script>` – **Inhalte**: `NEXT` (nächste Events), `ARTIST_RIDER`, `ARCHIVE`, `RESIDENTS`.
4. Zweites `<script>` – Logik (Parallax-Tiefe, Profile, Archiv, Formular), normalerweise nicht anfassen.

Schrift (lokal in `fonts/`): **Syne** für alles – MUTABØR, Spruch, Überschriften, Labels und Fließtext. Slogan im Hero: „welcome to the afterlife.“

Hintergrund-Video: `video/mutabor-loop.mp4` – 37-Sekunden-Zusammenschnitt aus Unreal (Halle) und Hive Sleepless Stage (Tag/Nacht), 3,8 MB, ohne Ton. Standbild: `img/video-poster.webp`. Zum Tauschen eine eigene MP4 dort ablegen und den Dateinamen in `index.html` bei `<video id="bgVideo">` ändern.

Bilder: `img/` (Hintergründe) und `img/residents/` (Artists). Schriften: `fonts/`. Logo: `logo.png`.

Lokal ansehen: in VS Code die Erweiterung „Live Server“ installieren → Rechtsklick auf `index.html` → „Open with Live Server“.

Änderung online stellen: Datei auf GitHub ändern bzw. pushen – nach ca. 1 Minute ist sie unter dem Link oben aktuell.

**Vor dem echten Livegang:** in `index.html` die Zeile `<meta name="robots" content="noindex, nofollow">` löschen, Hoster im Datenschutz eintragen, Artist-Rider bestätigen.
