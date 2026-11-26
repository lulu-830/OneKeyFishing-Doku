# Hintergrund

## Die Frage

Beim Angeln beißt der Fisch mit einem Splash und einem Geräusch. Wer Musik und Effekte leise gestellt hat, verpasst den Biss. Idee: Das Addon erkennt den Biss und spielt einen deutlichen eigenen Ton.

## Das Problem

Ein Addon kann Sounds **abspielen**, aber nicht **abhören**. Es braucht also ein anderes Zeichen, das der Client im selben Moment liefert, etwa:

- ein Ereignis (Spell, Loot, System)
- eine Änderung des Cursors oder des Mouseover-Objekts
- einen Tooltip-Text am Schwimmer
- eine Änderung des Kanal-Status (Angeln ist ein kanalisierter Zauber)

## Der Ansatz

Statt zu raten, wird alles geloggt. Der Test zeigt, ob eines dieser Zeichen **eindeutig** und **zuverlässig** kurz vor oder zum Zeitpunkt des Splashs auftaucht.

## Alternative

Liefert der Client kein Signal, bleibt der einfache Weg: Effektlautstärke hochstellen und Musik herunter.
