# Befehle und Modi

## Befehle

| Befehl | Wirkung |
|---|---|
| `/fishlog` | Logger ein oder aus |
| `/fishlog all` | Entdeckungsmodus ein oder aus |
| `/fishlog sound` | Testton abspielen |

![Beobachtete Ereignisse](../bilder/ereignisse.png)

## Normaler Modus

Protokolliert mit Zeitstempel im Chat:

- Beginn und Ende des Kanalisierens (Angeln)
- Spell-Ereignisse, Loot-Ereignisse, System- und Skill-Meldungen
- Änderungen von Cursor und Mouseover, Interaktionshinweisen und Fehlermeldungen

Zusätzlich fragt er **alle 0,1 Sekunden** Kanal-Status und Tooltip-Text ab und meldet jede Änderung.

## Entdeckungsmodus (`/fishlog all`)

Registriert **alle** Ereignisse des Clients, filtert aber bekannte Störer heraus: Kampflog, Auren, Lebenspunkte und Chat. So bleibt der Chat lesbar, und trotzdem fällt ein unbekanntes Signal auf.

## Testton

`/fishlog sound` spielt einen Ton ab. Damit lässt sich prüfen, ob ein eigener Alarm laut genug ist und über den Spielsound hinaus hörbar bleibt.
