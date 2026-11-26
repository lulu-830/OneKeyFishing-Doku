# FishLogger – Dokumentation

Dokumentation zu einem kleinen **Test-Addon für WoW Forever**, das herausfinden soll, ob der Client beim Angeln ein **auslesbares Signal für „Fisch hat angebissen“** liefert. Nur Beschreibung, kein Quellcode.

## Ausgangsfrage

Ein Addon kann eigene Sounds abspielen, aber nicht auf Sounds hören. Gesucht war deshalb ein anderes Signal, um beim Biss einen eigenen Alarmton auszulösen.

## Was der Logger tut

Er schreibt während des Angelns Ereignisse mit Zeitstempel in den Chat:

- Beginn und Ende des Kanalisierens (Angeln)
- Spell-Ereignisse, Loot-Ereignisse, System- und Skill-Meldungen
- Änderungen von Cursor und Mouseover, Interaktionshinweisen und Fehlermeldungen
- Zusätzlich fragt er alle 0,1 Sekunden Kanal-Status und Tooltip-Text ab und meldet jede Änderung

Der Entdeckungsmodus registriert **alle** Ereignisse, filtert aber bekannte Störer wie Kampflog, Auren, Lebenspunkte und Chat heraus.

## Befehle

| Befehl | Wirkung |
|---|---|
| `/fishlog` | Logger ein oder aus |
| `/fishlog all` | Entdeckungsmodus ein oder aus |
| `/fishlog sound` | Testton abspielen |

## Vorgehen beim Test

1. Zum Angelplatz gehen, `/fishlog all` eingeben.
2. Angel auswerfen und auf den Biss warten, ohne sofort zu reagieren.
3. Im Chat ablesen, was kurz vor dem Splash erscheint.

Wenn ein eindeutiges Signal auftaucht, kann darauf ein eigener Alarmton aufgebaut werden. Falls nicht, bleibt die Alternative, Effektlautstärke hoch und Musik herunter zu stellen.

## Bewusste Grenzen

Das Addon **automatisiert nichts**. Auswerfen, Schwimmer anklicken und Einholen bleiben eigene Tastendrücke. Vollautomatisches Angeln wäre Botting und ist nicht Ziel dieses Projekts.

## Status

Geschrieben, aber **nicht im Spiel getestet**. Ereignisnamen können in der Forever-Beta abweichen.
