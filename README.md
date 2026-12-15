# Geburtstagsparadoxon – Mathematik interaktiv

Tippe erst die 50-%-Grenze, dann sieh im Kalender zu, wie Personen eintreffen, bis ein Treffer aufleuchtet – und vergleiche die exakte Kurve P(n) mit der Simulation.

*Birthday paradox* – Guess the 50% threshold first, then watch people fill a calendar until a match lights up – and compare the exact curve P(n) with the simulation.

Lernspiel der Abteilung **Mathematische Stochastik** für die Spiele-Seite des Mathematischen Instituts
(Universität Freiburg), eingebettet unter `https://gloredhel.mathematik.privat/spiele/#geburtstagsparadoxon`.

## Screenshot
![Vorschau](screenshot.png)

## Funktionen
- Tippen vor der Simulation, Punkte für gute Schätzungen
- Fünf Varianten: 365 Tage, mit 29. Februar, gleiche Stunde, Matrikel-Endziffern
- Exakte Kurve gegen 1000 simulierte Gruppen
- Deutsch und Englisch (`?lang=de|en`, sonst Browsersprache), Dark Mode, reduzierte Bewegung
- Abschnitt „Die Mathematik dahinter“ direkt im Spiel

## Mathematische Konzepte
- Gegenereignis und Produktformel
- Näherung P ≈ 1 − e^(−n²/2N)
- Kollisionen in Hashfunktionen

## Projektstruktur

- `index.html`: komplette Anwendung (HTML, CSS, JavaScript in einer Datei, keine externen Ressourcen).
- `show.py`: Python-GTK3/WebKit2-Wrapper für die Vollbildanzeige (X, ESC oder Q schließt).
- `start-geburtstagsparadoxon`: Startskript für den Galadriel-Kiosk.
- `screenshot.png`: Vorschaukachel für die Spiele-Übersicht (960×600, `index.html?demo=1`).

## Starten der Anwendung

### Standalone (lokaler Browser)
`index.html` in einem modernen Webbrowser öffnen. `?demo=1` zeigt einen festen Demo-Zustand.

### Standalone (Vollbild-Fenster)
```bash
python3 show.py
```
Benötigt `python3-gi` und `gir1.2-webkit2-4.1` (Ubuntu 24.04).

### Spiele-Seite
Das Bau-Skript `tools/spiele-bauen.sh` im Repo `math-it/mathematik-startseite` übernimmt
`index.html` und `screenshot.png` in das Spiele-Paket.

## Repository und Spiegel

- Hauptrepo: `git@elrond.mathematik.privat:math-it/geburtstagsparadoxon.git` (gitlab.mathematik.privat) – hier entwickeln.
- Spiegel (automatisch, nur lesen): https://gitlab.uni-freiburg.de/math-it/geburtstagsparadoxon und
  https://github.com/Huskynarr/geburtstagsparadoxon

## Lizenz
MIT, siehe [LICENSE](LICENSE).
