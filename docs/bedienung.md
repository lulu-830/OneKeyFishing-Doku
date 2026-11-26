# Bedienung

![Das Fenster](../bilder/fenster.png)

## Fenster öffnen

`/okf`, der Minimap-Knopf (Linksklick) oder Rechtsklick auf den schwebenden Knopf öffnen das Fenster.

## Anzeige

- **Statuszeile:** aktueller Zustand („Ready. Key: …“, „Listening for the splash…“, „SPLASH“)
- **Pegelbalken:** der laufende Eingangspegel, mit gelbem Band für den kalibrierten Bereich
- **Input level / range:** Zahlenwerte von Pegel und Bereich

## Knöpfe

| Knopf | Wirkung |
|---|---|
| Calibrate | Kalibrierung starten |
| Mark Splash | beim Kalibrieren den Biss markieren |
| Finish | Kalibrierung abschließen |
| -10% / +10% | den Bereich enger oder höher schieben |
| Stereo Mix | Stereo Mix als Voicechat-Mikrofon wählen |
| Macro | ein Makro „OneKeyFish“ anlegen (siehe unten) |

## Schalter

| Schalter | Wirkung |
|---|---|
| Show floating button | schwebenden Knopf anzeigen |
| Reapply lures | fehlenden Köder vor dem Auswerfen auftragen |
| Mute other sounds | beim Angeln alles außer den Effekten stummschalten |
| Rumble on splash | Controller-Vibration beim Biss |
| Auto loot while fishing | automatisches Plündern beim Angeln |
| Enabled | Addon ein- oder ausschalten |

Unten zwei breite Knöpfe: **Fishing sound settings** (die Stummschaltung sofort an/aus) und **Music mode** (siehe [Audio](audio-und-musikmodus.md)).

## Taste festlegen

Standard ist `BUTTON3` (mittlere Maustaste). `/okf key <Taste>` legt eine andere fest, zum Beispiel `/okf key BUTTON4`.

## Makro statt Tastenbelegung

Der Knopf **Macro** legt ein Makro „OneKeyFish“ an. Zieht man es auf eine Aktionsleiste, löst die Tastenbelegung dieses Platzes das Auswerfen und Einholen aus. Praktisch, wenn man die Angel-Taste über die normale Belegung setzen will. Nach dem Platzieren einmal `/reload`.

## Schwebender Knopf

Ein Knopf mitten auf dem Bildschirm zeigt den Zustand (grünes „REEL“ beim Biss) und lässt sich anklicken statt der Taste. Mit gedrückter Umschalttaste ziehen verschiebt ihn, Rechtsklick öffnet das Fenster.

## Befehle

`/okf` allein öffnet das Fenster. Weitere Unterbefehle:

| Befehl | Wirkung |
|---|---|
| `key <Taste>` | Angel-Taste festlegen |
| `on` / `off` | Addon ein/aus |
| `always` | auch ohne Angel in der Hand aktiv |
| `button` | schwebenden Knopf an/aus |
| `device [n]` | Voicechat-Mikrofon wählen (ohne Nummer: Stereo Mix suchen) |
| `sound` | Stummschaltung sofort an/aus |
| `calibrate` / `mark` / `finish` | Kalibrierung steuern |
| `save <Name>` / `load <Name>` | Profil je Angelplatz |
| `profiles` / `delete <Name>` | Profile anzeigen/löschen |
| `macro` | Makro anlegen |
| `music` | Musik-Modus an/aus |
| `reset` | Einstellungen zurücksetzen |
