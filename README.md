# FishLogger – Dokumentation

**Kleines Test-Addon für WoW Forever**, das herausfinden soll, ob der Client beim Angeln ein **auslesbares Signal für „Fisch hat angebissen“** liefert. Es schreibt Ereignisse mit Zeitstempel in den Chat.

> Nur Dokumentation, kein Quellcode.

![Testablauf](bilder/testablauf.png)

## Inhalt

| Seite | Thema |
|---|---|
| [docs/hintergrund.md](docs/hintergrund.md) | Ausgangsfrage und Überlegungen |
| [docs/befehle.md](docs/befehle.md) | Befehle und Modi |
| [docs/testanleitung.md](docs/testanleitung.md) | Wie man den Test durchführt und auswertet |
| [docs/grenzen.md](docs/grenzen.md) | Status, Grenzen, was das Addon bewusst nicht tut |

## Kurzfassung

Ein Addon kann eigene Sounds abspielen, aber nicht auf Sounds hören. Gesucht war deshalb ein anderes Signal, an dem sich der Biss erkennen lässt, um dann einen **eigenen Alarmton** auszulösen. Der Logger sammelt dafür alles, was der Client beim Angeln meldet.

## Befehle

| Befehl | Wirkung |
|---|---|
| `/fishlog` | Logger ein oder aus |
| `/fishlog all` | Entdeckungsmodus ein oder aus |
| `/fishlog sound` | Testton abspielen |
