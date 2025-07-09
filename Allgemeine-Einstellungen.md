# Name der Einrichtung
In diesem Textfeld kann der Name der den Insulinspritzplan erstellenden Einrichtung eingetragen werden. Dieser Name erscheint optional auf dem Insulinspritzplan (siehe unten).

# Standard-Blutzuckereinheit
Hier kann die Blutzuckereinheit angegeben werden, mit der InsuGDT standardmäßig gestartet werden soll.

# Dokumentationsverwaltung<sup>1)</sup>
## Archivierungsverzeichnis
Verzeichnis, in dem die letzten drei Insulinspritzplanparameter gespeichert werden und bei zukünftigen Dokumentationen für das Vor-Ausfüllen des Eingabeformulars zur Verfügung zu stehen. Bei Verwendung von InsuGDT auf mehreren PCs innerhalb eines Netzwerkes empfiehlt sich die Auswahl einer Netzwerkfreigabe, so dass von allen PCs auf die gespeicherten Insulinspritzplanparameter zugegriffen werden kann.
<br />**Wichtiger Hinweis:** Das Archivierungsverzeichnis muss sich vom Programmverzeichnis unterscheiden und darf sich nicht innerhalb des Programmverzeichnisses befinden.

## Vorherige Dokumentation laden (falls vorhanden)
Bei gesetztem Häkchen sucht InsuGDT nach dem Programmstart im oben angegebenen Archivierungsverzeichnis, ob frühere Insulinspritzplanparameter zum Vor-Ausfüllen des Eingabeformulars zur Verfügung stehen.

# PDF-Erstellung<sup>1)</sup>
## PDF erstellen und per GDT übertragen
Bei gesetztem Häkchen erstellt InsuGDT ein A4-seitiges PDF-Dokument des Insulinspritzplans und übergibt dieses per GDT mit dem Standardnamen „Insulinpritzplan“ (GDT-Feldkennung 6204) an das Praxisverwaltungssystem (PVS).

## Einrichtungsname übernehmen
Bei gesetztem Häkchen wird der oben angegebene Einrichtungsname auf das PDF-Dokument übernommen.

## PDF-Bezeichnung in Karteikarte
In diesem Textfeld kann die Bezeichnung, unter der das von InsuGDT erstellte PDF-Dokument in der Karteikarte gespeichert wird, festgelegt werden. Standardmäßig wird die Bezeichnung "Insulinpritzplan" verwendet.

# Insulinspritzplan-Vorlagen
## Vorlagen-Verzeichnis
Verzeichnis, in dem die Insulinspritzplan-Vorlagen gespeichert werden. Bei Verwendung von InsuGDT auf mehreren PCs innerhalb eines Netzwerkes empfiehlt sich die Auswahl einer Netzwerkfreigabe, so dass von allen PCs auf die Vorlagen zugegriffen werden kann.
Wichtiger Hinweis: Das Vorlagen-Verzeichnis muss sich vom Programmverzeichnis unterscheiden und darf sich nicht innerhalb des Programmverzeichnisses befinden. Bei jedem Programmstart wird das Verzeichnis nach Vorlagendateien (*.igv) durchsucht, die dann im Menü "Vorlagen" erscheinen.

# Update

## Updater-Pfad
Hier kann der Pfad zur Programmdatei/zum App-Bundle des GDT-Tools Updaters eingetragen werden: gdttoolsupdater.exe (Windows), GdtToolsUpdater.app (MacOS) bzw. gdttoolsupdater (Linux). Nähere Informationen hierzu finden Sie im [GDT-Tools Updater Wiki](https://github.com/retconx/gdttoolsupdater/wiki).

## Automatisch auf Update prüfen
Ist dieses Häkchen gesetzt, prüft InsuGDT bei jedem Programmstart, ob eine neuere Version auf GitHub zur Verfügung steht und weist gegebenenfalls darauf hin.

> <sup>1)</sup> Für die Nutzung dieser Funktion ist eine gültige LANR/Lizenzschlüsselkombination erforderlich, die im Einstellungsmenüpunkt "LANR/Lizenzschlüssel" eingetragen werden kann (siehe auch [Kosten](https://github.com/retconx/insugdt/wiki/Kosten)).
 
# Beispiel
![einstellungenAllgemein](https://github.com/user-attachments/assets/94eca668-f6b0-4dde-a70e-20947102d50e)

