## GDT-Feldkennungen
Zur Übermittlung des Insulinpritzplans an das Praxisverwaltungssystem verwendet InsuGDTdie folgenden spezifischen GDT-Feldkennungen (GDT-Version 2.1):
* 8402: ALLG01 (gerätespezifisches Kennfeld)
* 6220: Insulinspritzgsplan (Befund)
* 6226: Anzahl Zeilen des folgenden formatierten Ergebnistextes (Anzahl Folgezeilen)
* 6228: 1. Zeile des Insulinspritzgsplans (Formatierter Ergebnistabellentext)
* 6228: 2. Zeile des Insulinspritzgsplans (Formatierter Ergebnistabellentext)
* 6228…

## Benutzerspezifische Einstellungen - config.ini
Damit benutzerspezifischen Einstellungen wie beispielsweise die GDT-Schnittstellenkonfiguration durch ein InsuGDT-Update nicht verloren gehen, werden diese in der Datei config.ini außerhalb des Programmordners bzw. des .app-Bundles gesichert:
* Windows: %localappdata%\insugdt\config.ini
* MacOS/Linux: /Users/&#x003c;username&#x003e;/.config/insugdt/config.ini