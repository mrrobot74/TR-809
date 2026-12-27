# mr.robot — TR-809 RHYTHM COMPOSER

Ein eigenständiger, direkt im Browser lauffähiger Drum-Synthesizer und 16-Step-Sequencer im Stil der legendären Roland **TR-808** und **TR-909** — vollständig in einer einzigen `index.html`-Datei mit **100 % nativer Web Audio API** (keine externen Samples, keine CDN-Abhängigkeiten).

## Screenshots

### 1. Übersicht — 909 Warehouse Techno (Desktop)
![TR-809 Übersicht — 909 Warehouse Techno](screenshots/01-overview-909-techno.png)

### 2. Live-Wiedergabe mit Lauflicht-LEDs & Peak-Meter
![TR-809 Live-Wiedergabe mit aktiven LEDs](screenshots/02-playing-active-leds.png)

### 3. Electro Funk (808 Classic Preset)
![TR-809 Electro Funk 808 Classic](screenshots/03-electro-funk-808.png)

### 4. Hard Industrial Gabber/Acid — Mute & Solo
![TR-809 Industrial Rave Kit mit Mute und Solo](screenshots/04-industrial-rave-kit.png)

### 5. Random Kit, Spur-Randomizer & Drehregler-Tooltip
![TR-809 Random Kit und Spur-Randomizer](screenshots/05-random-kit-and-track-randomizer.png)

### 6. Info- & Bedienungsdialog
![TR-809 Info-Modal](screenshots/06-info-modal-about.png)

### 7 & 8. Smartphone- & Tablet-Ansicht (Responsive Touch UI)
| Bedienpanel & Transport | Sequencer-Grid (2×8 Steps) |
| :---: | :---: |
| ![TR-809 Mobile Controls](screenshots/07-mobile-top-controls.png) | ![TR-809 Mobile Sequencer Grid](screenshots/08-mobile-sequencer-grid.png) |

## Features

- **8 Spuren × 16 Steps:** Klassische TR-Farbkodierung in 4er-Blöcken (Rot, Orange, Gelb, Weiß) mit synchroner LED-Lauflicht-Anzeige.
- **40 frei wählbare Drum-Synthese-Variationen:** Jede Spur lässt sich jederzeit live per Dropdown oder `◀` / `▶`-Buttons wechseln:
  - **8 Bass Drums** (u. a. 808 Deep Sub, 909 Attack Punch, Hard Industrial mit Distortion, Tight Electro, Acid Square, Trap Sub Boom, Laser Zap)
  - **7 Snare Drums** (u. a. 808 Crisp Analog, 909 Fat Club, Piccolo, Industrial Noise, Kraftwerk FM, Deep Dub, Trap Chop)
  - **6 Toms & Congas** (808 Low/Mid/High, 909 Arena Floor Tom, Disco Syndrum, Hollow Conga)
  - **5 Rimshots & Claps** (808/909 Rimshots, 808/909/Stadium Claps)
  - **6 Hi-Hats & Shaker** (inkl. Hardware-Choke-Group: Closed Hat stoppt ausklingende Open Hat)
  - **4 Cymbals & Bells** (Crash, Ride, Cowbell, Agogo)
  - **4 Percussion & FX** (Clave, FM Metal Clang, Sub Dive Bomb, Rave Laser)
- **Präzises Lookahead-Timing:** Dedizierter Web-Worker-Timer kombiniert mit `AudioContext.currentTime` verhindert Drift und UI-Jitter. Tempo von **60–180 BPM** inkl. **Tap-Tempo** sowie **Swing/Shuffle (0 % – 75 %)**.
- **Individuelle Klangformung & Spur-Randomizer:** Drehregler für *Level*, *Pitch/Tune* und *Decay/Snappy* (dynamisch an das gewählte Instrument angepasst), *Mute* (`M`), *Solo* (`S`) und **Spur-Randomizer (`R`)** — kurzer Klick würfelt die Steps, `Shift + Klick` bzw. langes Gedrückthalten würfelt zusätzlich Sound & Parameter.
- **Master-Sektion:** Master-Volume-Regler, `DynamicsCompressorNode`-Limiter gegen digitales Clipping und Echtzeit-LED-Peak-Meter.
- **Presets & Speicher:** 5 integrierte Factory-Kits & -Patterns (*909 Warehouse Techno*, *Electro Funk*, *808 Sub Trap*, *Hard Industrial Gabber/Acid*, *Tribal Afro-Latin Percussion*) sowie 3 User-Slots über `localStorage`.
- **WAV-Loop-Export:** Sample-genaues Offline-Rendering (`OfflineAudioContext`) exportiert Loops in wählbarer Länge (`1`, `2`, `4` oder `8 BARS`) als **44.1 kHz / 16-Bit Stereo PCM `.wav`-Datei**.
- **Mobil- & Touch-optimiert:** Responsives 2×8-Step-Layout auf Smartphones/Tablets ohne horizontales Scrollen, automatischer iOS/Android Web-Audio-Unlock, Double-Tap-Reset für Drehregler und Long-Press auf `R`.

## Nutzung

1. **Lokal:** Die Datei [`index.html`](index.html) einfach per Doppelklick in einem modernen Browser (Chrome, Edge, Firefox, Safari) öffnen.
2. **Online (GitHub Pages):** In den Repository-Einstellungen unter *Settings → Pages* den Branch `main` (`/(root)`) aktivieren, um den Drumcomputer direkt als Web-App auszuführen.

## Tastatur-Shortcuts

| Taste | Funktion |
| --- | --- |
| `SPACE` | Play / Stop |
| `T` | Tap-Tempo |
| `1` – `8` | Spuren 1–8 direkt vorhören |
| `Doppelklick` / `Double-Tap` (Knob) | Regler auf Standardwert zurücksetzen |
| `Shift + Klick` / `Long-Press` (`R`) | Steps, Instrument & Synth-Parameter einer Spur würfeln |
| `ESC` | Info-Dialog schließen |

## Kontakt & Feedback

Feedback, Ideen oder Bug-Reports: [mr.robotic@googlemail.com](mailto:mr.robotic@googlemail.com)
