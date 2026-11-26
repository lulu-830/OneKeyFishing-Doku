# Funktionsweise

## Das Ein-Tasten-Prinzip

Das Addon belegt **eine** Taste (Standard: `BUTTON3`, die mittlere Maustaste) über die sichere Tastenbelegung von WoW um. Je nach Zustand macht die Taste etwas anderes:

| Zustand | Was die Taste tut |
|---|---|
| Nicht am Angeln | Angel auswerfen (vorher Köder auftragen, falls nötig) |
| Schwimmer draußen, kein Biss | nichts |
| Biss gehört | Einholen (Interagieren mit dem Ziel) |

Weil WoW aus Sicherheitsgründen nur auf echten Tastendruck handeln lässt, löst **jede** dieser Aktionen erst beim Drücken aus. Das Addon tippt nichts selbst, es ändert nur die Belegung. Im Kampf schiebt es die Umstellung auf, bis der Kampf vorbei ist.

## Wie der Splash „gehört“ wird

![Signalweg](../bilder/signalweg.png)

Ein Addon kann keine Spielgeräusche direkt abhören. One Key Fishing nimmt deshalb einen Umweg über die **Voicechat-Funktion** von WoW:

1. In Windows wird **Stereo Mix** (der eigene Soundausgang als Aufnahmegerät) als **Mikrofon** für den WoW-Voicechat gewählt.
2. WoW misst den Pegel dieses „Mikrofons“ laufend und meldet ihn über das Ereignis `VOICE_CHAT_AUDIO_CAPTURE_ENERGY`.
3. Da das „Mikrofon“ in Wahrheit der eigene Spielklang ist, erscheint der **Splash** des Schwimmers als deutlicher **Pegelausschlag**.

![Pegel über Zeit](../bilder/pegel.png)

Ein Splash zählt, wenn der Pegel für kurze Zeit (0,1 Sekunden) im **kalibrierten Bereich** zwischen `lo` und `hi` bleibt. Die ersten rund zwei Sekunden nach dem Auswerfen werden ignoriert, weil schon das Auftreffen des Schwimmers platscht.

## Warum über den Ton?

Ein direkt auslesbares Ereignis für den Biss ist im Client nicht bekannt. Der Weg über den Ton funktioniert unabhängig davon, was der Client intern meldet.
