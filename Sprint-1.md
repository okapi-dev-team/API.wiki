# Sprintplanung (03.05.2019)

> Die unten angegebenen Abhängigkeiten beschreiben Aufgaben, die
> abgeschlossen sein müssen, damit die zugeteilte Aufgabe begonnen
> werden kann.
> 
> **Aufgabennummerierung:**   A.`Userstory`.`Zielkriterium`.`Aufgabennummer`

## ES MÜSSEN NOCH NICHT-CODE AUFGABEN, WIE DIE DOKUMENTIERUNG ODER TESTEN ODER ODER ODER HINZUGEFÜGT WERDEN
## ABHÄNGIGKEITEN FEHLEN NOCH

### Anwesende Gruppenmitglieder 
#### Till Borcherding:
* **[A1.3.2]**: Zugriffsrechte für unterschiedliche Benutzer eingrenzen (Zugriff auf Alarmanlage nur für Master) 
* **[A3.1.1]**: Serieller Handshake zwischen Arduino und Processing
* **[A1.1.4]**: Einbinden neue RFID-Scan Methode (ALLEINE)
* **[A1.1.5]**: Daten von RFID-Anmeldung für Protokollierung bereitstellen (ALLEINE)
* **[A1.1.6]**: Protokollierung der Anmeldung (ALLEINE)
* **[A5.2.1]**: Bodenfeuchtigkeitssensor auslesen (ALLEINE)


#### Thomas Böke:
* **[A1.1.1]**: Nutzerdatenbank mit Benutzername, Zugriffsrechte, RFID-Karten-ID und Pin-Code anlegen
* **[A1.1.2]**: Zwei Nutzer (voller (master) und eingeschränkter (slave) Zugang) erstellen
* **[A1.2.2]**: Benutzernamen beim Anmelden auf Arduino Display anzeigen lassen 
* **[A2.1.1]**: Auslesen des Bewegungsmelders
* **[A3.4.1]**: Anlegen/speichern einer Tabelle (csv-Datei) für Uhrzeit/Datum, Ereignis und Benutzer
* **[A3.1.3]**: Platzhalter auf der GUI für die verschiedenen Sensorwerte einfügen
* **[AX.X.X]**: Überarbeiten der Variablen für Einbinden in US01 und US02(WEG?)
* **[A3.1.4]**: Anzeigen der  Sensorwerte auf der GUI(ALLEINE)
* **[A5.1.1]**: Auslesen des Sensors für die Temperatur und die Luftfeuchtigkeit(ALLEINE)


#### Philipp Huhnke:
* **[A1.1.3]**: Auslesen der RFID-Karte
* **[A1.2.1]**: Erkennen der Nutzer durch Abgleich mit Datenbank (Abhängigkeiten: A1.1.0)
* **[A2.2.1]**: Ausgabe des akustischen Warnsignals bei Alarm
* **[A2.3.1]**: Ausgabe des visuellen Warnsignals bei Alarm
* **[A3.4.3]**: Übertragung der Benutzerrechte (ALLEINE)
* **[AX.X.X]**: Zusammenfügen der Alarmanlagenfunktion mit den Funktionen der graphischen Oberfläche (WEG?)
* **[A5.4.2]**: Servoansteuerung des Fensters bei aktivierter Alarmanlage, je nach gemessenen Sensorwerten (ALLEINE-GENAUER)

#### Sebastian Knoche:
* **[A1.4.1]**: Real-Time-Clock (RTC) auslesen 
* **[A1.4.2]**: Uhrzeit-/Datum-Ausgabe auf Arduino Display nur im Ruhezustand
* **[A2.2.2]**: Möglichkeit zum Ausschalten der Sirene bei ausgelöster Alarmanlage
* **[A2.3.2]**: Möglichkeit zum Ausschalten der LED bei ausgelöster Alarmanlage
* **[A3.4.2]**: Ausgabe der csv-Datei auf der graphischen Oberfläche
* **[A3.4.4]**: Trennung der protokollierten Anmeldungen und Alarmauslösezeitpunkte auf der GUI (ALLEINE)
* **[AX.X.X]**: Zusammenfügen der neuen Anmeldung mit der Alarmanlagenfunktion/-steuerung und Protokollierung der Daten (WEG?)
* **[A5.3.1]**: Einschalten einer LED bei Wertunterschreitung für Bodenfeuchtigkeit (ALLEINE-GENAUER)
* **[AX.X.X]**: Kombination mit Fenstersteuerung und Signal-LED bei Wertunterschreitung (WEG?)

#### Felix Müller:
* **[A1.3.1]**: Ansteuerung des Arduino Displays mit den Tastern 
* **[A3.1.2]**: Bildschirmaufteilung der GUI ausarbeiten
* **[A3.3.1]**: Ausgabe der Uhrzeit und des Datums auf der GUI
* **[A3.2.1]**: Virtuelle Taster für die Fenstersteuerung hinzufügen
* **[A3.4.5]**: Protokollausgabe auf der GUI nur für den Master (ALLEINE)
* **[AX.X.X]**: Sirene für Alarmanlage hinzufügen (hat Philipp doch schon in A2.2.1???????)
* **[A3.3.2]**: Anzeigen des Benutzernamens dauerhaft bei gültigen Zugriffsrechten auf der GUI (ALLEINE)
* **[A3.4.6]**: Anzeigen des Protokolls dauerhaft bei gültigen Zugriffsrechten auf der GUI (ALLEINE)
* **[A3.3.3]**: Vorübergehende Abmeldung auf der GUI mit mittlerer Maustaste (ALLEINE)
* **[A5.4.1]**: Servosteuerung des Fenstermotors (ALLEINE-GENAUER?)


***

***

# Sprintabschluss-Meeting  ([Datum])
### Anwesende Gruppenmitglieder 
 1. Till Borcherding
 2. Thomas Böke
 3. Philipp Huhnke
 4. Sebastian Knoche
 5. Felix Müller
## Projektstatus
### User-Story 1 - [abgeschlossen]
*??Das Folgende noch alles angeben??*
#### Zielkriterien
* **[Z.1.1]:** [abgeschlossen] ([Revisionsnummer])
* **[Z.1.2]:** [abgeschlossen] ([Revisionsnummer])
* **[Z.1.3]:** [abgeschlossen] ([Revisionsnummer])
* **[Z.1.4]:** [abgeschlossen] ([Revisionsnummer])

#### Aufgaben 
* **[A.1.1]:** [...]


### User-Story 2 - [in Bearbeitung]
#### Zielkriterien
* **[Z.2.1.]:** [abgeschlossen] 
* **[Z.2.1.]:** [in Bearbeitung] 
* **[Z.2.1.]:** [nicht begonnen] 
* [...]

#### Aufgaben 
* **[A.2.1]:** [...]


### User-Story 3 - [in Bearbeitung]
#### Zielkriterien
* **[Z.3.1]:** [abgeschlossen] ([Revisionsnummer])
* **[Z.3.2]**: [in Bearbeitung]
* [...]

#### Aufgaben
* **[A.3.1]:** [...]


### User-Story 4 - [nicht begonnen]
### User-Story 5 - [nicht begonnen]

## Retrospektive
[Bewertung der Sprintplanung - Richtwert: 500-1000 Zeichen]