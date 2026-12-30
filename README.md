# Klangbild Box

Boxen-Simulation mit **zwei Impulsantworten (IRs)** – zum Mischen zweier Lautsprecher/Mikrofone,
mit automatischem Zeit- und Phasenabgleich. Audio Unit für Logic Pro (außerdem VST3 und Standalone),
gebaut mit [JUCE](https://juce.com).

![Klangbild Box](docs/screenshot.png)

## Funktionen

| Bereich | Regler | Was passiert |
|---|---|---|
| **Kanal A / B** | Laden, Leeren, Pegel | je eine IR (WAV, AIFF, FLAC – auch per Drag & Drop). *Laden* öffnet deine Sammlung als Liste und Klangkarte; **Passt zum Amp** stellt die IRs nach vorn, die zu deinem zuletzt in Duo, Kompass oder Kanalzug geladenen Amp passen. Ohne IR wird das Signal durchgereicht. Klick auf den Stern links in der Zeile vergibt **Sterne und eine Notiz**, danach lässt sich filtern, sortieren und suchen (dieselben wie in Atlas) |
| **Mikrofon** | 0–100 % | bewegt das Mikrofon auf einer in Klangbild Atlas gebauten Mikrofonfahrt (`.kbmic`, wie eine IR laden). Stufenlos, ohne Knacken und ohne Latenz, lässt sich in Logic automatisieren |
| **Lebendige Box** | Leben 0–100 % | Eine IR klingt bei jedem Anschlag gleich, ein echter Lautsprecher nicht: Bei festen Anschlägen gibt er nach, der Bass drückt auf die Mitten, die Pappe zerrt leicht. Die Lämpchen zeigen, wie weit er gerade nachgibt. Bei 0 klingt die reine IR. Bezug ist 0 VU, bei leisen Signalen passiert wenig |
| **Mischung** | A/B, Modus, Phase B, Ausrichten | **Mix**: stufenlos überblenden. **Stereo**: linker Eingang → IR A, rechter → IR B (passt direkt zum Stereo-Modus von Klangbild Duo), der A/B-Regler wirkt als Balance. **Ausrichten (AUTO)** sucht per Kreuzkorrelation die beste zeitliche Lage (bis 3 ms) und die richtige Polarität von B – keine Auslöschungen beim Mischen. **Phase B** dreht B zusätzlich von Hand |
| **Filter** | Low Cut, High Cut | 12 dB/Okt. (Standard 70 Hz / 9 kHz) – nimmt Rumpeln und Kratzen weg |
| **Ausgang** | Ausgang | Gesamtpegel, VU-Meter (0 VU = −18 dBFS) |

- **Passt in den Mix:** Kennt Klangbild Atlas deinen Song (dort *Passt in den Mix*), lässt sich auch hier die Sammlung danach ordnen.
- IRs mit anderer Samplerate werden automatisch auf die Projekt-Samplerate umgerechnet.
- Beide IRs werden auf gleiche Energie gebracht, damit A und B ähnlich laut sind.
- IRs werden auf 500 ms gekürzt (Boxen-IRs sind meist 20–200 ms lang).
- Keine Latenz. Die Pfade der IRs werden im Logic-Projekt gespeichert.

### Signalweg in Logic
Gitarrenspur → Klangbild Kalibrator → Klangbild Duo (oder NAM) → **Klangbild Box** → Klangbild Raum

Für zwei Amps im Stereobild: Duo **und** Box auf *Stereo* stellen – dann läuft Amp A durch Box A
(links) und Amp B durch Box B (rechts).

### Woher bekomme ich IRs?
Viele Hersteller und Community-Seiten bieten kostenlose Boxen-IRs an (z. B. Tone3000, die Freebie-Packs
von OwnHammer, York Audio oder God's Cab). Am besten passt eine IR mit derselben Samplerate wie dein
Projekt, das ist aber kein Muss.

## Installation in Logic Pro

Tab **Actions** → letzter grüner Lauf → **Artifacts** → `Klangbild-Box-macOS`, dann:

1. `Klangbild-Box-AU.zip` entpacken → `Klangbild Box.component`
2. Finder → ⇧⌘G → `~/Library/Audio/Plug-Ins/Components` → Datei hineinkopieren
3. Einmal im Terminal:
   ```
   xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/Components/"Klangbild Box.component"
   ```
4. Logic starten: **Audio Units → Klangbild → Klangbild Box**

## Lizenzen

Schriften *Oswald* (OFL 1.1) und *Yellowtail* (Apache 2.0) – Lizenztexte in `Resources/`.
JUCE: AGPLv3 bzw. kommerziell – für den privaten Gebrauch unproblematisch.
