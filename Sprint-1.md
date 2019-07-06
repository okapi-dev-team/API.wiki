# Sprintplanung (23.05.2019)

> Die unten angegebenen Abhängigkeiten beschreiben Aufgaben, die
> abgeschlossen sein müssen, damit die zugeteilte Aufgabe begonnen
> werden kann.
> 
> **Aufgabennummerierung:**   A.`Userstory`.`Zielkriterium`.`Aufgabennummer`

## ES MÜSSEN NOCH NICHT-CODE AUFGABEN, WIE DIE DOKUMENTIERUNG ODER TESTEN ODER ODER ODER HINZUGEFÜGT WERDEN
## ABHÄNGIGKEITEN FEHLEN NOCH

### Anwesende Gruppenmitglieder 
#### Till Borcherding:
* **[A1.1.4]**: Einbinden neue RFID-Scan Methode 
* **[A1.1.5]**: Daten von RFID-Anmeldung für Protokollierung bereitstellen 
* **[A1.1.6]**: Protokollierung der Anmeldungen 
* **[A1.3.2]**: Zugriffsrechte für unterschiedliche Benutzer eingrenzen (Zugriff auf Alarmanlage nur für Master) 
* **[A1.4.3]**: Einfügen des Codes zum Anzeigen von Uhrzeit und Datum als Screensaver für Arduinodisplay
* **[Aa.2]**: Projektbeschreibung Smarthome by okapi
* **[Aa.4]**: Erstellung des GloBoards und Aktualisierung der Aufgaben

#### Thomas Böke:
* **[A1.1.1]**: Nutzerdatenbank mit Benutzername, Zugriffsrechte, RFID-Karten-ID und Pin-Code anlegen
* **[A1.1.2]**: Zwei Nutzer (voller (master) und eingeschränkter (slave) Zugang) erstellen
* **[A1.2.2]**: Benutzernamen beim Anmelden auf Arduino Display anzeigen lassen 
* **[A2.1.1]**: Auslesen des Bewegungsmelders

#### Philipp Huhnke:
* **[A1.1.3]**: Auslesen der RFID-Karte
* **[A1.2.1]**: Erkennen der Nutzer durch Abgleich mit Datenbank (Abhängigkeiten: A1.1.0)
* **[A2.2.1]**: Ausgabe des akustischen Warnsignals bei Alarm
* **[A2.3.1]**: Ausgabe des visuellen Warnsignals bei Alarm
* **[Aa.5]**: Projektschema erstellen und weiterentwickeln

#### Sebastian Knoche:
* **[A1.4.1]**: Real-Time-Clock (RTC) auslesen 
* **[A1.4.2]**: Uhrzeit-/Datum-Ausgabe auf Arduinodisplay
* **[A2.2.2]**: Taster zum Ausschalten der Sirene bei ausgelöster Alarmanlage
* **[A2.3.2]**: Taster zum Ausschalten der LED bei ausgelöster Alarmanlage
* **[A2.4.1]**: Zusammenfügen des Codes mit der neuen RFID-Anmeldung mit der Alarmanlagenfunktion
* **[A2.4.2]**: Protokollierung der Auslösezeitpunkte der Alarmanlage

#### Felix Müller:
* **[A1.3.1]**: Ansteuerung des Arduino Displays mit den Tastern
* **[Aa.1]**: Wiki in der Repository nach den Templates und den API-Vorlesungs-Folien erstellen, besprochene User-Stories mit den Zielkriterien hinzufügen 
* **[Aa.3]**: Aktualisierung der zu bewertenden Commits im Wiki 
* **[Ab.1]**: Praktische Erprobung des Quellcodes 
***

***

# Sprintabschluss-Meeting  (07.06.2019)
### Anwesende Gruppenmitglieder 
 1. Till Borcherding
 2. Thomas Böke
 3. Philipp Huhnke
 4. Sebastian Knoche
 5. Felix Müller
## Projektstatus
### User-Story 1 - [in Bearbeitung]
#### Zielkriterien
* **[Z.1.1]:** [in Bearbeitung] 
* **[Z.1.2]:** [abgeschlossen] (e99fe04718da91d470823a1cb0b246e2d1ff513e)
* **[Z.1.3]:** [abgeschlossen] (c179187694c9c5f0eca09a10bc8f6fbedb68e84d)
* **[Z.1.4]:** [abgeschlossen] (49ea0980393f53f542e82da78edb4323826d12f0)

#### Aufgaben 
* **[A1.1.1]**: Nutzerdatenbank mit Benutzername, Zugriffsrechte, RFID-Karten-ID und Pin-Code anlegen
* **[A1.1.2]**: Zwei Nutzer (voller (master) und eingeschränkter (slave) Zugang) erstellen
* **[A1.1.3]**: Auslesen der RFID-Karte
* **[A1.1.4]**: Einbinden neue RFID-Scan Methode 
* **[A1.1.5]**: Daten von RFID-Anmeldung für Protokollierung bereitstellen 
* **[A1.1.6]**: Protokollierung der Anmeldungen 
* **[A1.2.1]**: Erkennen der Nutzer durch Abgleich mit Datenbank (Abhängigkeiten: A1.1.0)
* **[A1.2.2]**: Benutzernamen beim Anmelden auf Arduino Display anzeigen lassen 
* **[A1.3.1]**: Ansteuerung des Arduino Displays mit den Tastern
* **[A1.3.2]**: Zugriffsrechte für unterschiedliche Benutzer eingrenzen (Zugriff auf Alarmanlage nur für Master) 
* **[A1.4.1]**: Real-Time-Clock (RTC) auslesen 
* **[A1.4.2]**: Uhrzeit-/Datum-Ausgabe auf Arduinodisplay
* **[A1.4.3]**: Einfügen des Codes zum Anzeigen von Uhrzeit und Datum als Screensaver für Arduinodisplay



### User-Story 2 - [in Bearbeitung]
#### Zielkriterien
* **[Z.2.1.]:** [abgeschlossen] (975fce116b1828fff3dc552e4a7e77895d216fbd)
* **[Z.2.2.]:** [abgeschlossen] (232f806406cc26ef3b23d5840491802b2f156db3)
* **[Z.2.3.]:** [abgeschlossen] (232f806406cc26ef3b23d5840491802b2f156db3)
* **[Z.2.4.]:** [in Bearbeitung]

#### Aufgaben 
* **[A2.1.1]**: Auslesen des Bewegungsmelders
* **[A2.2.1]**: Ausgabe des akustischen Warnsignals bei Alarm
* **[A2.2.2]**: Taster zum Ausschalten der Sirene bei ausgelöster Alarmanlage
* **[A2.3.1]**: Ausgabe des visuellen Warnsignals bei Alarm
* **[A2.3.2]**: Taster zum Ausschalten der LED bei ausgelöster Alarmanlage
* **[A2.4.1]**: Zusammenfügen des Codes mit der neuen RFID-Anmeldung mit der Alarmanlagenfunktion
* **[A2.4.2]**: Protokollierung der Auslösezeitpunkte der Alarmanlage



### User-Story 3 - [nicht begonnen]
### User-Story 4 - [nicht begonnen]
### User-Story 5 - [nicht begonnen]

### Dokumentation - GitHub - [in Bearbeitung]

* **[Aa.1]**: Wiki in der Repository nach den Templates und den API-Vorlesungs-Folien erstellen, besprochene User-Stories mit den Zielkriterien hinzufügen 
* **[Aa.2]**: Projektbeschreibung Smarthome by okapi
* **[Aa.3]**: Aktualisierung der zu bewertenden Commits im Wiki 
* **[Aa.4]**: Erstellung des GloBoards und Aktualisierung der Aufgaben
* **[Aa.5]**: Projektschema erstellen und weiterentwickeln

## Retrospektive
[Bewertung der Sprintplanung - Richtwert: 500-1000 Zeichen]
- Protokollierung problemhaft vgl Sprint 2