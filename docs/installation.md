# Installation

## Addon

Den Ordner `OneKeyFishing` nach `World of Warcraft\_forever_\Interface\AddOns\` kopieren. Enthalten sind:

| Datei | Zweck |
|---|---|
| `OneKeyFishing.toc` | Manifest (Interface 16001, Version 1.0) |
| `OneKeyFishing.lua` | das Addon |
| `Bindings.xml` | Tastenbelegung „Mark Splash“ für die Kalibrierung |
| `WindowsAudioSetup.cmd` | Hilfsskript für den Musik-Modus (siehe [Audio](audio-und-musikmodus.md)) |

Gespeichert wird in der SavedVariable `OneKeyFishingDB`.

## Stereo Mix einschalten

Damit WoW den Spielklang als Pegel sieht, muss in Windows **Stereo Mix** aktiv sein:

1. Rechtsklick auf das Lautsprechersymbol, **Sound-Einstellungen**, **Aufnahmegeräte**.
2. In die Liste rechtsklicken, **Deaktivierte Geräte anzeigen**.
3. **Stereo Mix** (oder „Stereomix“, „What U Hear“, „Loopback“) aktivieren.

Hat die Soundkarte kein Stereo Mix, hilft ein virtuelles Audiokabel (siehe [Audio und Musik-Modus](audio-und-musikmodus.md)).

## Im Spiel verbinden

1. `/okf` öffnet das Fenster.
2. Auf **Stereo Mix** klicken. Das Addon setzt Stereo Mix als Voicechat-Mikrofon. Findet es keines, listet es die vorhandenen Geräte auf (`/okf device <Nummer>` wählt eines).
3. Danach **kalibrieren** (siehe [Kalibrierung](kalibrierung.md)).

## Erster Test

Nach der Kalibrierung Angel auswerfen und die eingestellte Taste drücken. Im Fenster zeigt ein Balken den aktuellen Pegel; beim Biss schlägt er in den gelben Bereich aus, und oben steht „SPLASH – press to reel in“.
