# Audio und Musik-Modus

## Angel-Sound (Fishing sound settings)

Der Knopf **Fishing sound settings** schaltet beim Angeln alles außer den **Effekten** stumm: Musik, Umgebung, Dialoge und ähnliche Geräusche aus, der Splash bleibt an. Der Spielklang läuft auch im Hintergrund weiter, sodass der Biss hörbar bleibt, während man zu einem anderen Fenster wechselt. Beim Ausschalten des Addons, beim Ablegen der Angel oder beim Abmelden kehren die eigenen Sound-Einstellungen zurück.

## Das Problem mit Stereo Mix

Stereo Mix hört **alles**, was auf den Lautsprechern läuft, auch Musik aus dem Browser. Die würde das Addon mit einem Biss verwechseln. Es gibt zwei Auswege.

## Musik-Modus mit virtuellem Audiokabel

Mit einem virtuellen Audiokabel (zum Beispiel dem kostenlosen VB-CABLE) läuft es so:

1. WoW spielt in das Gerät **CABLE Input**.
2. Das Addon hört auf **CABLE Output**, also nur den WoW-Klang.
3. Über die Windows-Funktion **„Dieses Gerät abhören“** auf CABLE Output wird der WoW-Klang an das Headset weitergereicht.
4. Der Browser spielt direkt auf das Headset. Das Addon hört ihn also nicht.

Der Knopf **Music mode** im Fenster stellt die WoW-Seite um (Ausgabegerät, Mikrofon) und erklärt die nötigen Windows-Schritte im Chat. Als Rückfall ohne virtuelles Kabel nutzt er die Realtek-Soundkarte mit Stereo Mix. Nach dem Umschalten **neu kalibrieren**, weil sich die Pegel ändern.

## WindowsAudioSetup.cmd

Dieses Hilfsskript erledigt die Windows-Seite des Musik-Modus:

- Es setzt „Dieses Gerät abhören“ auf CABLE Output oder Stereo Mix und leitet es an das Headset.
- Es schickt laufende Browser gezielt auf das Headset, damit deren Ton nicht über das abgehörte Gerät läuft.
- Mit `1` richtet es ein, mit `2` macht es alles rückgängig.

Für die Audio-Einstellungen lädt es einmalig das freie Kommandozeilenwerkzeug **svcl.exe** von NirSoft herunter. Die Gerätenamen im Skript (Headset, Realtek, VB-CABLE) sind auf einen bestimmten PC eingestellt und müssen auf anderen Rechnern angepasst werden.

## Ohne Musik

Wer keine Nebengeräusche hat, braucht das alles nicht: Stereo Mix einschalten, auf **Stereo Mix** klicken, kalibrieren, fertig.
