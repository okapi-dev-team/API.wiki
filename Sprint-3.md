# Sprintplanung (27.06.2019)

> Die unten aufgeführten Aufgaben folgen dem Schema: <br>
> A`Userstory`.`Zielkriterium`.`Aufgabennummer` . <br>
> Aufgaben bezüglich der Dokumentation folgen dem Schema: <br>
> A`Kleinbuchstabe`.`Aufgabennummer`<br>
> Bei den Abhängigkeiten der Aufgaben werden vorangehende Abhängigkeiten von anderen Aufgaben nicht mehr mit aufgeführt

### Anwesende Gruppenmitglieder 
#### Till Borcherding:
* **[A3.3.7]**: Hoverfüllung für Button bei Überfahren mit der Maus hinzufügen und Schriftart ändern [Abhängigkeit(en): A3.3.5, A3.2.1]
* **[A3.3.8]**: Ansteuerung eines Servo-Motors für die Fenstersteuerung über die GUI [Abhängigkeit(en): A5.4.1]
* **[A3.4.7]**: Sortierung der gespeicherten Tabelleneinträge nach absteigendem Datum/Uhrzeit [Abhängigkeit(en): A3.4.6]
* **[A3.4.8]**: Restriktion der maximal anzeigbaren Protokolleinträge [Abhängigkeit(en): A3.4.7]
* **[A4.2.1]**: Auslesen RTC zur Steuerung der Jalousie
* **[Aa.9]**: Libaries für Commit zusammenstellen

#### Thomas Böke:
* **[A3.1.6]**: Benennung der Sensoren auf der GUI, ausgewählte Steuerungsart der Jalousie im aktivierten Zustand grün hinterlegen, Abmeldebutton bei Betätigung rot [Abhängigkeit(en): A3.1.3, A3.3.5]
* **[A4.4.2]**: Zusammenführen der Teilfunktionen zur allgemeinen Jalousiesteuerung in Abhängigkeit der aktuellen Sensorwerte [Abhängigkeit(en): A4.1.3, A4.2.1, A4.3.1, A4.4.1]
* **[A4.4.3]**: Zusammenführen des Codes von US03 und US04 [Abhängigkeit(en): A3.4.9, A4.4.2]

#### Philipp Huhnke:
* **[A3.1.5]**: Einfügen des Codes zum Sensoren auslesen aus US05 und Anzeigen auf der GUI [Abhängigkeit(en): A3.1.4, A5.1.1, A5.2.1]
* **[A4.1.2]**: Ansteuerung Stepper-Motors zum Bewegen der Jalousie
* **[A4.4.4]**: LEDs zum Prüfen des Status der ausgewählten Jalousiesteuerung hinzufügen
* **[Aa.3]**: Abschließende Eintragung der zu bewertenden Commits im Wiki 
* **[Aa.5]**: Projektschema weiterentwickeln und fertigstellen

#### Sebastian Knoche:
* **[A3.3.6]**: Bildschirmschoner vor Anmeldung eines Benutzers auf der GUI 
* **[A4.1.1]**: Ultraschallsensor auslesen und Abstandsberechnung für Anschlagpunkte der Jalousie
* **[A4.1.3]**: Jalousiesteuerung mit Abstandskontrolle [Abhängigkeit(en): A4.1.1, A4.1.2]
* **[A4.3.1]**: Helligkeit über Fotodiode messen
* **[Aa.3]**: Aktualisierung der zu bewertenden Commits im Wiki 

#### Felix Müller:
* **[A3.3.5]**: Funktionsfähiger Abmeldebutton auf der GUI [Abhängigkeit(en): A3.3.4]
* **[A3.4.9]**: Automatische Nutzerrechteaktualisierung an der GUI [Abhängigkeit(en): A3.4.5]
* **[A4.4.1]**: Infrarot-Fernbedienung zur Steuerung der Jalousie bei deaktivierter Alarmanlage 
* **[Ac.1]**: Schaltplan bei Fritzing erstellen

#### Gesamte Gruppe:
* **[Ad.1]**: Funktionsrepräsentierende Videos erstellen und in Wiki einfügen 
* **[Aa.6]**: Funktionsdokumentation schreiben 
* **[Aa.7]**: Bug-Reports schreiben
* **[Aa.8]**: Anleitung schreiben



***

***

# Sprintabschluss-Meeting  (XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX.07.2019)
### Anwesende Gruppenmitglieder 
 1. Till Borcherding
 2. Thomas Böke
 3. Philipp Huhnke
 4. Sebastian Knoche
 5. Felix Müller

## Projektstatus
### User-Story 1 - [abgeschlossen]

### User-Story 2 - [abgeschlossen]

### User-Story 3 - [abgeschlossen]
#### Zielkriterien
* **[Z.3.1]:** [abgeschlossen] (ca373e162ed86f6974d0c6bb07ab99a5ed6f585a)
* **[Z.3.2]:** [abgeschlossen] (0ea60e3bd11b2e774892cfd0788aba50beea40f3)
* **[Z.3.3]:** [abgeschlossen] (1986accfe728550c2ce4d3bac27247700e98c911)
* **[Z.3.4]:** [abgeschlossen] (15a140615eecac46fb0aae6a6303027647bd4f76)

#### Aufgaben
* **[A3.1.1]**: Serieller Handshake zwischen Arduino und Processing [abgeschlossen]
* **[A3.1.2]**: Bildschirmaufteilung der GUI ausarbeiten und einfügen [abgeschlossen]
* **[A3.1.3]**: Platzhalter auf der GUI für die verschiedenen Sensorwerte einfügen [abgeschlossen]
* **[A3.1.4]**: Anzeigen der Platzhalter-Werte auf der GUI [abgeschlossen]
* **[A3.1.5]**: Einfügen des Codes zum Sensoren auslesen aus US05 und Anzeigen auf der GUI [abgeschlossen]
* **[A3.1.6]**: Benennung der Sensoren auf der GUI, ausgewählte Steuerungsart der Jalousie im aktivierten Zustand grün hinterlegen, Abmeldebutton bei Betätigung rot [abgeschlossen]
* **[A3.2.1]**: Virtuelle Taster für die Fenstersteuerung hinzufügen [abgeschlossen]
* **[A3.3.1]**: Ausgabe der Uhrzeit und des Datums auf der GUI [abgeschlossen]
* **[A3.3.2]**: Überarbeiten der Variablennamen für Einbinden von US01 und US02 [abgeschlossen]
* **[A3.3.3]**: Anzeigen des Benutzernamens dauerhaft bei gültigen Zugriffsrechten auf der GUI [abgeschlossen]
* **[A3.3.4]**: Vorübergehende Abmeldung auf der GUI mit mittlerer Maustaste [abgeschlossen]
* **[A3.3.5]**: Funktionsfähiger Abmeldebutton auf der GUI [abgeschlossen]
* **[A3.3.6]**: Bildschirmschoner vor Anmeldung eines Benutzers auf der GUI [abgeschlossen]
* **[A3.3.7]**: Hoverfüllung für Button bei Überfahren mit der Maus hinzufügen und Schriftart ändern [abgeschlossen]
* **[A3.3.8]**: Ansteuerung eines Servo-Motors für die Fenstersteuerung über die GUI [abgeschlossen]
* **[A3.4.1]**: Anlegen/speichern einer Tabelle (csv-Datei) für Uhrzeit/Datum, Ereignis und Benutzer [abgeschlossen]
* **[A3.4.2]**: Ausgabe der csv-Datei auf der graphischen Oberfläche [abgeschlossen]
* **[A3.4.3]**: Übertragung der Benutzerrechte [abgeschlossen]
* **[A3.4.4]**: Trennung der protokollierten Anmeldungen und Alarmauslösezeitpunkte und Anzeige des Benutzernamens auf der GUI [abgeschlossen]
* **[A3.4.5]**: Dauerhafte Protokollausgabe auf der GUI für den Master bei gültigen Zugriffsrechten [abgeschlossen]
* **[A3.4.6]**: Zusammenfügen der Alarmanlagenfunktion mit den Funktionen der graphischen Oberfläche [abgeschlossen]
* **[A3.4.7]**: Sortierung der gespeicherten Tabelleneinträge nach absteigendem Datum/Uhrzeit [abgeschlossen]
* **[A3.4.8]**: Restriktion der maximal anzeigbaren Protokolleinträge [abgeschlossen]
* **[A3.4.9]**: Automatische Nutzerrechteaktualisierung an der GUI [abgeschlossen]

### User-Story 4 - [abgeschlossen]
#### Zielkriterien
* **[Z.4.1]:** [abgeschlossen] (5eef6e829369ba745fad151242d2e0f7de92da21)
* **[Z.4.2]:** [abgeschlossen] (83d30c0678ddf8c8425140a17b1fa4a05290e778)
* **[Z.4.3]:** [abgeschlossen] (9edab02a7d32de5471481a1101fb96824d66d6d1)
* **[Z.4.4]:** [abgeschlossen] (f85366d232356c93729cdd11e2cc9dcaa97ada5f)

#### Aufgaben
* **[A4.1.1]**: Ultraschallsensor auslesen und Abstandsberechnung für Anschlagpunkte der Jalousie [abgeschlossen]
* **[A4.1.2]**: Ansteuerung Stepper-Motors zum Bewegen der Jalousie [abgeschlossen]
* **[A4.1.3]**: Jalousiesteuerung mit Abstandskontrolle [abgeschlossen]
* **[A4.2.1]**: Auslesen RTC zur Steuerung der Jalousie [abgeschlossen]
* **[A4.3.1]**: Helligkeit über Fotodiode messen [abgeschlossen]
* **[A4.4.1]**: Infrarot-Fernbedienung zur Steuerung der Jalousie bei deaktivierter Alarmanlage [abgeschlossen]
* **[A4.4.2]**: Zusammenführen der Teilfunktionen zur allgemeinen Jalousiesteuerung in Abhängigkeit der aktuellen Sensorwerte [abgeschlossen]
* **[A4.4.3]**: Zusammenführen des Codes von US03 und US04 [abgeschlossen]
* **[A4.4.4]**: LEDs zum Prüfen des Status der ausgewählten Jalousiesteuerung hinzufügen [abgeschlossen]


### User-Story 5 - [abgeschlossen]

### Dokumentation - GitHub - [abgeschlossen]

* **[Aa.3]**: Abschließende Eintragung der zu bewertenden Commits im Wiki [abgeschlossen]
* **[Aa.4]**: Abschließen der Aufgaben auf dem GloBoard [abgeschlossen]
* **[Aa.5]**: Projektschema fertigstellen [abgeschlossen]
* **[Aa.6]**: Funktionsdokumentation schreiben [abgeschlossen]
* **[Aa.7]**: Bug-Reports schreiben [abgeschlossen]
* **[Aa.8]**: Anleitung schreiben [abgeschlossen]
* **[Ac.1]**: Schaltplan bei Fritzing erstellen [abgeschlossen]
* **[Ad.1]**: Funktionsrepräsentierende Videos erstellen und in Wiki einfügen [abgeschlossen]

## Retrospektive
Für den dritten Sprint lässt sich retrospektiv festhalten, dass sowohl Userstory 3, als auch Userstory 4, abgeschlossen und dem entsprechend erfolgreich bearbeitet werden konnten. <br>
Aufgrund des bewusst kurz gewählten Zeitraums für den letzten Sprint, konnten wir die organisierte Struktur aus dem zweiten Sprint nicht mehr einhalten. Für das Programmieren haben wir uns mit der gesamten Gruppe getroffen, sodass aufgetretene Probleme schnell gelöst und Aufgaben effizient bearbeitet werden konnten. <br>
Nicht alle Aufgaben der Dokumentation konnten im dritten Sprint vollständig abgeschlossen werden, sodass diese im Anschluss fertiggestellt werden müssen. <br>
Leider mussten wir die dokumentierten Funktionen erneut pushen, da wir die Aufgabenstellung zunächst nicht gänzlich erfüllt hatten. <br>
Für das Gesamtprojekt lässt sich rückblickend sagen, dass wir es geschafft haben ein funktionierendes Programm zur Homesteuerung zu entwickeln. Die uns beim Testen aufgefallenen Bugs konnten von uns gelöst werden.