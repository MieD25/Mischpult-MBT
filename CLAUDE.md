# Mischpult-Simulator – Projektkontext für Claude Code

Interaktive Lernsimulation eines Live-/Studio-Mischpults für die Ausbildung
**Mediengestalter/in Bild und Ton**. Läuft vollständig im Browser (Web Audio API),
wird über **GitHub Pages** veröffentlicht: https://mied25.github.io/Mischpult-MBT/

Antworten, UI-Texte, Commit-Nachrichten und Kommentare auf **Deutsch**.

## Verzeichnisse

| Pfad | Inhalt | Status |
|---|---|---|
| `index.html` | Erster Entwurf: ein Pult mit 5 Kanälen (Band), eine einzige Datei | eingefroren, nur Bugfixes |
| `szenen/` | Aktueller Prototyp mit drei Szenen, Soundcheck/Show, Patch, Raumplan | **hier wird weiterentwickelt** |
| `szenen/README.md` | Dateiübersicht und Anleitung „neue Szene anlegen“ | aktuell halten |

## Harte Rahmenbedingungen

- **Kein Build-Schritt, keine Abhängigkeiten, keine externen Abrufe.** Reines HTML/CSS/JS,
  klassische `<script>`-Tags (keine ES-Module), damit die Seite auch per Doppelklick
  (`file://`) läuft. Kein npm, kein Bundler, keine CDN-Bibliotheken.
- **Keine Google Fonts oder andere Drittserver** (Datenschutz, Schulkontext).
  Nur Systemschriften über die CSS-Variablen `--display`, `--body`, `--mono`.
- Alle Klänge werden zur Laufzeit synthetisiert (`js/sounds.js`). Eigene Aufnahmen
  lädt der Nutzer lokal per Datei-Dialog; sie verlassen den Rechner nicht.
- Fachlich unsichere Angaben in Erklärtexten als Richtwert/Vereinfachung kennzeichnen
  (z. B. „häufiger Richtwert, keine Norm“). Keine Fakten erfinden.

## Architektur `szenen/`

Ladereihenfolge (siehe `index.html`): `util → controls → sounds → engine → help → scenes/* → ui-console → ui-room → ui-patch → app`.
Alles hängt am globalen Objekt `Sim` (Alias `S` in den IIFEs).

- `js/util.js` – Helfer (`dbToAmp`, `fmtDb` mit Dezimalkomma …), Szenen-Registry
  `Sim.registerScene`, Richtcharakteristiken `PATTERNS` (g(θ) = a + (1−a)·cos θ, Bündelungsgrad Q),
  Mikrofontypen `MICTYPES` (dyn/kond, Phantomspeisung).
- `js/controls.js` – Drehregler, Taster, Fader (dB-Kennlinie), Pegelanzeigen (−60…+6 dBFS),
  dBFS-Skala `meterScale()`, `refreshers` zum Neuzeichnen nach Reset.
- `js/sounds.js` – Offline-Rendering der Quellen: `voice` (synthetisches Sprach-„Gebrabbel“
  über Formantfilter), `kick`, `snare`, `bass`, `keys`, `sing`, `jingle` (Stereo), `atmo` (Stereo);
  Hall-Impulsantworten, Phantom-Knacks.
- `js/engine.js` – Signalweg pro Szene:
  Quelle → Raum (gemeinsamer Convolver) + Mikrofonwege je (Quelle × Mikrofon) mit Laufzeit,
  Richtwirkung, Nahbesprechung (Low-Shelf) und Diffusanteil 1/√Q → Stagebox-Eingang →
  Input-Patch → Kanalzug (Gain → Clip → HPF → EQ → [PFL-Abgriff] → Mute → Fader → Pan;
  Aux 1/2 pre/post) → Busse (Main L/R, Aux 1/2, PFL) → Output-Patch → Ausgänge
  (PA, Stream, Monitor, Hallgerät, Recorder mit 140 ms Hinterband-Verzögerung) → Abhöre.
  Mikrofonpegel `MIC_LEVEL = 0.03`, deshalb brauchen Mic-Kanäle +20…+45 dB Gain.
- `js/help.js` – Erklärtexte, per `data-help="schlüssel"` an Elemente gehängt.
- `js/scenes/*.js` – je Szene: `room` (Maße in m, Möbel, PA), `sources`, `mics`
  (Winkel in Grad: 0° rechts, 90° unten), `inputs`, `channels` (Startzustand **mit absichtlichen
  Fehlern** für die Aufgaben), `outputs`/`outDefault`, `listen`, `show` (Cues, `activity`,
  `rules(api)` für die Live-Bewertung), `tasks` (Soundcheck-Aufgaben mit `ok(api)`).
- `js/ui-console.js`, `js/ui-room.js` (SVG-Draufsicht, Mikrofone ziehen/drehen,
  Übersprech-Tabelle), `js/ui-patch.js` (Matrix Eingänge→Kanäle, Busse→Ausgänge).
- `js/app.js` – Zustand je Szene, Soundcheck/Show, Aufgabenprüfung, Bewertung, Hauptschleife.
  Pegelaufgaben messen am PFL-Punkt (`preAn`). `Sim._debug()` gibt `{st, scene, changed}`
  für Tests zurück.

## Fachliche Entscheidungen (bereits mit der Nutzerin abgestimmt)

- Solo ist als **PFL** umgesetzt (nur Abhöre), nicht als Solo-in-Place.
- Einpegeln: PFL drücken, Abhöranzeige (dBFS, Zielbereich −18…−6 dBFS markiert) ablesen.
  Die Skala links am Fader ist dB relativ zu Unity, keine Pegelanzeige.
- Ideale Richtcharakteristiken für Direktschall; die Rückwärtsdämpfung der Niere ergibt sich
  praktisch durch den Raumanteil (gemessen ca. −19 dB in der Konferenz-Szene), was typischen
  realen Werten (15–25 dB) entspricht.
- Richtcharakteristik ist frequenzunabhängig und umschaltbar (vereinfacht, im Hilfetext erwähnt).
- Rückkopplung ist bewusst **nicht** simuliert.
- Im Soundcheck spielt in Sprach-Szenen zu Beginn nur eine Quelle (`checkOn`), wie beim Line-Check.
- PA-Lautsprecher zeigen auf die Regie.

## Offene Ideen / mögliche nächste Schritte

- Echte Sprachaufnahmen statt synthetischem „Gebrabbel“ (Nutzerin liefert ggf. Dateien;
  alternativ lokal erzeugt mit einem Offline-TTS wie Piper – Lizenz der Stimme prüfen).
- Kompressor/Gate im Kanalzug, Subgruppen/DCA.
- Rückkopplung in der Konferenz-Szene (PA → Mikrofon).
- Frequenzabhängige Richtwirkung.
- Ggf. Lautheitsanzeige nach EBU R 128 (LUFS) für die Stream-/Aufnahme-Szene.
- Kalibrierung von Gain-Bereichen und Bewertungsstrenge mit Auszubildenden testen.

## Testen

Lokaler Server ist nicht nötig, aber praktisch: `python3 -m http.server` im Repo, dann
`http://localhost:8000/szenen/`. Für automatische Checks eignet sich Playwright (Chromium mit
`--autoplay-policy=no-user-gesture-required`), Wiedergabe über `#play` starten, Fehler über
`pageerror` sammeln. Szenen per Hash direkt öffnen: `#konferenz`, `#musik`, `#aufnahme`.

## Git

Branch `main` wird direkt von GitHub Pages ausgeliefert (Deploy from branch, Root).
Änderungen also erst testen, dann committen. Größere Umbauten auf einem Feature-Branch.
