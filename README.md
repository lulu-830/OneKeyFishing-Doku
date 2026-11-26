# One Key Fishing – Dokumentation

**WoW-Addon für Angeln mit einer Taste**, gebaut für **WoW Forever** (Classic). Man wirft die Angel aus und drückt dann immer wieder dieselbe Taste. Eingeholt wird erst, **wenn der Biss zu hören ist**: Das Addon erkennt den Splash über den Audiopegel.

> Nur Dokumentation, kein Quellcode.

![Das Addon-Fenster im Spiel](bilder/fenster.png)

## Inhalt

| Seite | Thema |
|---|---|
| [docs/funktionsweise.md](docs/funktionsweise.md) | Das Ein-Tasten-Prinzip und die Splash-Erkennung |
| [docs/installation.md](docs/installation.md) | Installation und Stereo Mix einrichten |
| [docs/bedienung.md](docs/bedienung.md) | Fenster, Tasten, Befehle, Makro |
| [docs/kalibrierung.md](docs/kalibrierung.md) | Kalibrierung und Profile je Angelplatz |
| [docs/audio-und-musikmodus.md](docs/audio-und-musikmodus.md) | Angel-Sound, Musik-Modus, Windows-Einrichtung |
| [docs/grenzen.md](docs/grenzen.md) | Status und Hinweise |

## So funktioniert es

![Drei Zustände](bilder/zustaende.png)

Eine Taste (Standard: die mittlere Maustaste) macht je nach Lage etwas anderes:

- **Leerlauf:** Die Taste wirft die Angel aus. Hat die Angel keinen Köder, wird zuerst einer aufgetragen.
- **Warten:** Der Schwimmer ist draußen, es gab noch keinen Biss. Die Taste tut nichts, man kann ruhig weiterdrücken.
- **Splash:** Der Biss ist zu hören. Jetzt holt die Taste den Fisch ein.

Jede dieser Aktionen passiert erst auf einen echten Tastendruck. Das Addon drückt nichts von selbst, es schaltet nur um, was die Taste gerade tut.

## Befehl

`/okf` öffnet das Fenster. Alle Schritte stehen dort.
