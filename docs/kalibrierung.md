# Kalibrierung

Jeder Angelplatz klingt anders. Die Kalibrierung legt fest, welcher Pegel als Biss gilt.

## Ablauf

1. **Calibrate** klicken. Es beginnt eine **Grundmessung** von 10 Sekunden: ruhig bleiben, nicht auswerfen. Das Addon misst den Grundgeräuschpegel.
2. Danach **6 gültige Würfe**: auswerfen, beim Splash **Mark Splash** drücken (oder die Taste aus `Bindings.xml`), **1 Sekunde warten**, dann einholen.
3. Nach dem sechsten gültigen Wurf ist die Kalibrierung fertig, oder man beendet mit **Finish**.

## Was gültig zählt

- Zu früh eingeholt (unter 1 Sekunde nach Mark): übersprungen.
- Zu wenig Signal (Pegel kaum über dem Grundgeräusch): übersprungen, mit dem Hinweis, ob Stereo Mix wirklich das Voicechat-Mikrofon ist.
- Sonst gültig, und der Spitzenpegel des Wurfs wird gespeichert.

## Der Bereich

Aus den gültigen Würfen entsteht ein Bereich:

- **lo** (untere Grenze): knapp über dem Grundgeräusch und etwas unter dem leisesten Biss
- **hi** (obere Grenze): etwas über dem lautesten Biss

Ein Pegel zwischen `lo` und `hi`, der kurz dort bleibt, gilt als Biss. Mit **-10%** und **+10%** lässt sich der Bereich nachträglich verschieben, falls Bisse übersehen oder Fehlalarme ausgelöst werden.

## Profile je Angelplatz

`/okf save <Name>` speichert den aktuellen Bereich unter einem Namen, `/okf load <Name>` lädt ihn wieder. So hat man für jeden Angelplatz die passende Einstellung. `/okf profiles` listet sie, `/okf delete <Name>` entfernt eines.

Wird der Spielklang verändert (zum Beispiel durch den Musik-Modus), ändern sich die Pegel. Dann neu kalibrieren.
