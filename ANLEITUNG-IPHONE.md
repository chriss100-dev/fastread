# FastRead auf dem iPhone nutzen

## Warum die Datei in „Dateien“ nicht funktioniert

Tippt man eine HTML-Datei in der Dateien-App an, zeigt iOS nur eine **Vorschau (Quick Look)** –
und die führt aus Sicherheitsgründen **kein JavaScript** aus. Genau davon lebt FastRead.
„Öffnen in Safari“ für lokale Dateien hat Apple in neueren iOS-Versionen komplett entfernt.
Es gibt deshalb **keinen Dateityp**, den die Dateien-App direkt als interaktive App öffnen kann –
das ist eine iOS-Beschränkung, kein Fehler der Datei.

Es gibt aber zwei gute Lösungen:

---

## Weg 1: Kostenlose App „Documents“ (Datei bleibt lokal, ohne Account)

1. Am iPhone aus dem App Store laden: **„Documents: File Manager & Docs“** von Readdle
   (gratis, kein Account nötig, seriöser Anbieter).
2. Die Datei **`index.html`** aufs iPhone bringen – z. B. per AirDrop vom Mac,
   per iCloud Drive oder direkt in der Dateien-App ablegen.
3. Die Documents-App öffnen → zur Datei navigieren (sie kann auch direkt auf den
   Ordner „Dateien“/iCloud zugreifen) → `index.html` antippen.
4. Documents rendert die Seite mit JavaScript → FastRead läuft, komplett offline.

Tipp: Die Datei in Documents in den eigenen Bereich „Meine Dateien“ kopieren,
dann ist sie dauerhaft offline verfügbar.

---

## Weg 2 (komfortabelster): Einmal online stellen → echte Home-Bildschirm-App

FastRead ist als **PWA (Progressive Web App)** vorbereitet: Manifest, App-Icon und
Service Worker sind schon dabei. Sobald der Ordner irgendwo per HTTPS erreichbar ist
(z. B. GitHub Pages, Netlify, Cloudflare Pages – alle kostenlos):

1. Die Adresse am iPhone in **Safari** öffnen.
2. Teilen-Symbol → **„Zum Home-Bildschirm“**.
3. FastRead liegt jetzt mit eigenem Icon auf dem Home-Bildschirm, startet im
   Vollbild **und funktioniert nach dem ersten Öffnen auch offline** (Service Worker).

Hosten geht komplett im Browser, ohne Kommandozeile (einmalig am Laptop, ~5 Minuten):

**Variante GitHub Pages** (kostenlos, dauerhaft):
1. Auf github.com ein kostenloses Konto anlegen (falls noch keins da ist).
2. Neues Repository erstellen (öffentlich), z. B. mit dem Namen `fastread`.
3. „uploading an existing file“ anklicken und diese Dateien hochladen:
   `index.html`, `manifest.webmanifest`, `sw.js`, `icon-180.png`, `icon-512.png`.
4. Im Repository: **Settings → Pages → Branch: main** auswählen und speichern.
5. Nach 1–2 Minuten ist die App unter `https://<benutzername>.github.io/fastread/` erreichbar.

**Variante Netlify Drop** (noch einfacher): auf `app.netlify.com/drop` den ganzen
FastRead-Ordner per Drag & Drop hochladen (kostenloses Konto nötig) – fertige Adresse wird angezeigt.

---

## Kurzvergleich

| | Weg 1: Documents-App | Weg 2: PWA (gehostet) |
|---|---|---|
| Zusatz-App nötig | Ja (gratis, ohne Account) | Nein |
| Account nötig | Nein | Nur einmalig zum Hosten (z. B. GitHub) |
| Offline | Ja | Ja (nach erstem Öffnen) |
| Komfort | Datei antippen | Eigenes App-Icon, Vollbild |
| Speichert Fortschritt | Ja | Ja |
