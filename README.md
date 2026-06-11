# FastRead – Schneller lesen

Eine Web-App zum Schnelllesen: Text einfügen, Tempo wählen, loslesen.
Keine Anmeldung, keine Accounts, keine Server – alles läuft lokal im Browser.

## Starten

Einfach die Datei **`index.html`** doppelklicken (öffnet im Browser, funktioniert auch offline).

Alternativ über einen lokalen Server, z. B.:

```bash
python3 -m http.server 4173
# dann http://localhost:4173 öffnen
```

## Funktionen

- **Blitzwort-Modus (RSVP):** Wörter erscheinen nacheinander an fester Position – Augenbewegungen entfallen, das Lesetempo steigt deutlich.
- **Roter Fixationspunkt (ORP):** Jedes Wort wird am optimalen Erkennungspunkt ausgerichtet und dort rot markiert (Spritz-Prinzip).
- **Lauftext-Modus:** Ganzer Text sichtbar mit Laufmarkierung – Zurückspringen mit den Augen bleibt möglich (wichtig fürs Verständnis bei schweren Texten).
- **Adaptives Timing:** Lange Wörter, Zahlen, Kommas, Satzenden und Absätze bekommen automatisch mehr Anzeigezeit.
- **Verständnis-Schutz:** Pause zeigt den aktuellen Satz an, satzweises Vor-/Zurückspringen, klickbarer Fortschrittsbalken, sanfte Beschleunigung nach jeder Pause.
- **Einstellbar:** Tempo (100–1000 WPM), 1–3 Wörter pro Anzeige, Schriftgröße, helles/dunkles Design.
- **Merkt sich alles lokal:** Text, Einstellungen und Leseposition bleiben über `localStorage` erhalten („Weiterlesen bei X %“).

## Tastenkürzel

| Taste | Funktion |
|---|---|
| `Leertaste` | Start / Pause |
| `←` / `→` | Satz zurück / vor |
| `↑` / `↓` | Tempo ±25 WPM |
| `Esc` | Zurück zur Texteingabe |

## Wissenschaftlicher Hintergrund

Die App basiert auf RSVP (Rapid Serial Visual Presentation) und dem Optimal Recognition Point.
Forschung (u. a. Schotter & Rayner) zeigt: Regressionen (Zurückspringen im Text) sind wichtig fürs
Verständnis – deshalb sind Satz-Rücksprung, Kontextanzeige und der Lauftext-Modus bewusst eingebaut.
Empfehlung: 300–450 WPM für normale Texte; ab ~600 WPM leidet das Verständnis messbar.
