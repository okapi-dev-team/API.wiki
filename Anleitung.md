# Anleitung 

Okapi ist eine Homesteuerung mit der es möglich ist, ausgewählte Funktionen eines Hauses zentral zu verwalten. Sie lässt sich in zwei Hauptbestandteile aufteilen, eine Alarmanlagenfunktion und eine graphische Oberfläche (GUI), über welche verschiedene Funktionen des Hauses gesteuert und unterschiedliche Sensorwerte ausgegeben werden können. <br>
Die Homesteuerung wird auf der Arduino-Platform realisiert und arbeitet mit einer in der Processing-Umgebung bereitgestellten graphischen Oberfläche zusammen. Dies ermöglicht eine plattformübergreifende Benutzung der Bedieneroberfläche. <br>

## Voraussetzung: <br>
#### Betriebssystem:  <br>
* macOS Majove Version 10.14.5 <br>
* Windows 10 Home Version 1803 <br>
#### Erforderliche Software: <br>
* Processing Version 3.5.3 <br>
* Arduino Version 1.8.9 <br>
#### Erforderliche Sensoren/Bauteile: <br>
Link Stückliste <br>
#### Compiler: <br>
* AVR-g++ <br>
#### Erforderliche Bibliotheken: <br>
Link zu Libraries <br>
#### Schaltplan: <br>
#### Inbetriebnahme: <br>
* Installation von Arduino IDE und Processing <br>
* Herunterladen des Code-Repositories <br>
* Einfügen der heruntergeladenen Libraries in Library Ordner der Arduino IDE <br>
* Öffnen des aktuellsten Arduino Commits (z.Z. US03_32_Ard) und des aktuellsten Processing Commits (z.Z. US03_22_Pro) <br>
* Anpassen des seriellen Ports an den der Arduino angeschlossen ist im Processing Sketch <br>
  * Zeile 31: Port=new Serial(this,Serial.list()[XXX],9600) <br>
  * Für XXX Nummer des seriellen Ports eintragen <br>
* Hochladen des Arduino Commits auf den angeschlossenen Arduino <br>
* Ausführen des Processing Commits <br>



![](https://github.com/okapi-dev-team/API/blob/master/API_Steckplatine.png)

Okapi ist eine Homesteuerung mit der es möglich ist, ausgewählte Funktionen eines Hauses zentral zu verwalten. Sie lässt sich in zwei Hauptbestandteile aufteilen, eine Alarmanlagenfunktion und eine graphische Oberfläche (GUI), über welche verschiedene Funktionen des Hauses gesteuert und unterschiedliche Sensorwerte ausgegeben werden können. <br>
Die Homesteuerung wird auf der Arduino-Platform realisiert und arbeitet mit einer in der Processing-Umgebung bereitgestellten graphischen Oberfläche zusammen. Dies ermöglicht eine plattformübergreifende Benutzung der Bedieneroberfläche.<br>
Die Anmeldung erfolgt mittels einer RFID-Chipkarte. Zunächst hält der Nutzer eine RFID-Karte vor das Lesegerät. Dabei wird die Nummer der Chipkarte mit den in einer Datenbank hinterlegten Nummern abgeglichen und geprüft, ob es sich um eine “Masterkarte”, eine “Kinderkarte” oder eine nicht zugriffsberechtigte Karte handelt. Eine Masterkarte besitzt alle Zugriffsrechte und kann sowohl die Alarmanlage deaktivieren, als auch die protokollierten Daten bezüglich der Anmeldezeitpunkte und der Auslösezeitpunkte der Alarmanlage einsehen, eine Kinderkarte kann dies nicht. 
Nach erfolgreicher Anmeldung wird der Nutzer auf dem Display des Arduinos mit dem in der Datenbank hinterlegten Namen begrüßt. Die Begrüßung wird eine Sekunde lang angezeigt, bevor auf dem Display wieder das Datum und die Uhrzeit angezeigt wird. (Video1: Anmeldung von Nutzer 2)
Bei der Masterkarte wird nach der Begrüßung der Status der Alarmanlage auf dem Display des Arduinos angezeigt und der Nutzer kann mit zwei freigeschalteten Tasten unter dem RFID- Lesegerät die Alarmanlage an- oder ausschalten. Mit dem linken Taster (S1) wird die Aktivierung vorgenommen, mit dem rechten (S2) kann die Alarmanlage deaktiviert werden. Für die Aktivierung muss kein Nutzer angemeldet sein, da die Taste(S1) immer aktiv ist. In beiden Fällen erhält der Nutzer im Anschluss eine bestätigende Ausgabe mit dem aktuellen Status auf dem Display. (Video2: Anmeldung von Nutzer 1 und Deaktivierung der Alarmanlage) Bei einer Kinderkarte ist die Deaktivierung nicht möglich, da die Karte nicht über die nötigen Verwaltungsrechte verfügt. Der Taster (S2) kann gedrückt werden, allerdings bewirkt dies keinerlei Veränderung an dem Status der Alarmanlage. (Video3: Nutzer2 kann die Alarmanlage nicht deaktivieren) 
Wenn die Alarmanlage eingeschaltet ist, ist ein Bewegungsmelder aktiviert, der bei einer detektierten Bewegung eine rote LED (LED4) und eine Sirene auslöst. Zudem werden die Auslösezeitpunkte der Alarmanlage von dem System protokolliert und dem Master im unteren Bereich der graphischen Oberfläche angezeigt.
 
Falls die Alarmanlage ausgelöst wird, kann diese nur deaktiviert werden, indem die “Masterkarte” vor das RFID-Lesegerät gehalten und gleichzeitig der Knopf für das Deaktivieren (S2) gedrückt wird. (Video4: Ausgelöste Alarmanlage wird deaktiviert)

Eine weitere Funktion der Homesteuerung ist die Jalousiesteuerung. Hierbei kann eine Jalousie mittels eines Schrittmotors geöffnet und geschlossen werden. Steuerbar ist die Jalousie über eine Fernbedienung, einen Dämmerungssensor oder mit Hilfe einer Zeitschaltuhr. Der Abstand der Jalousie wird über einen Ultraschallsensor gemessen. Wird ein bestimmter Abstandswert erreicht bleibt der Schrittmotor nach Beendigung der Umdrehung stehen. 
Die Jalousie lässt sich bei deaktivierter Alarmanlage mit einer Fernbedienung steuern. (Video5: Jalousiesteuerung über Fernbedienung) Bei aktiver Alarmanlage kann der Benutzer auswählen, ob die Jalousie über einen Dämmerungssensor oder von einer Zeitschaltuhr gesteuert werden soll. Bei Steuerung über die Zeitschaltuhr wird die Jalousie zwischen 20 Uhr und 7:30 Uhr geschlossen. Wird eine Steuerung über einen Dämmerungssensor ausgewählt, schließt die Jalousie beim Unterschreiten des Sensorwertes Helligkeit von 100. Je nachdem welche Sensorwerte als Referenz für die automatische Steuerung der Jalousie genutzt werden, wird eine LED aktiviert. Richtet sich die Jalousie nach der Helligkeit, leuchtet eine blaue LED (LED1), ist die Steuerung über die Zeitschaltuhr ausgewählt, wird eine grüne LED (LED2) angesteuert. Welche Möglichkeit zur automatischen Steuerung der Jalousie genutzt werden soll, kann auf der graphischen Oberfläche ausgewählt werden. [Video 6: Jalousie wird über Dämmerungssensor gesteuert](https://github.com/okapi-dev-team/API/blob/master/Jalousiesteuerung_%C3%BCber_D%C3%A4mmerungssensor.mp4) 
 
Die Homesteuerung wird zusätzlich auch zur Überwachung und Regelung für ein Gewächshaus genutzt. Eine Funktion ist das Öffnen eines Fensters im Gewächshaus, das durch einen Servomotor geöffnet bzw. geschlossen werden kann. Der Servomotor wird entweder manuell über die graphische Oberfläche oder in Abhängigkeit der vorherrschenden Temperatur und Luftfeuchtigkeit im Gewächshaus gesteuert. Der Servomotor wechselt für die Steuerung des Gewächshausfensters zwischen zwei Positionen, bei 0° ist das Fenster geschlossen und bei 90° ist das Fenster geöffnet. Für den jeweiligen Status des Fensters leuchtet eine LED. Bei geschlossenem Fenster ist eine blaue LED (LED5) aktiv und eine grüne LED (LED6) signalisiert, dass das Fenster geöffnet ist. 
    
Außerdem gibt es in dem Gewächshaus einen Bodenfeuchtigkeitssensor, der bei Unterschreitung eines kritischen Wertes von 30 eine gelbe LED (LED3) aktiviert. Diese Warnung wird auch bei aktivierter Alarmanlage, wenn kein Nutzer angemeldet ist, ausgegeben. (Video7:Messen der Bodenfeuchtigkeit)
Wenn die Alarmanlage deaktiviert ist, kann das Fenster nur manuell über die graphische Oberfläche gesteuert werden. 
 
Bei aktiver Alarmanlage wird das Fenster automatisch bei Überschreiten der Sensorwerte ab einer Temperatur von 25°C oder bei einer Luftfeuchtigkeit von 80% geöffnet.
Auf der graphischen Oberfläche werden dem Nutzer verschiedene Informationen angezeigt. Oben rechts stehen sowohl der Benutzername des aktuell angemeldeten Nutzers, als auch die aktuelle Uhrzeit und das Datum. Darunter befindet sich ein Button, mit welchem sich der Benutzer abmelden kann. Wird dieser gedrückt, so wird auf der graphischen Oberfläche der Sperrbildschirm dargestellt, wo nur die Uhrzeit und das Datum ausgegeben werden. Unter dem Button befinden sich zwei Pfeiltasten, mit welchen das Fenster im Gewächshaus für den Fall der deaktivierten Alarmanlage gesteuert werden kann. Mit der Pfeiltaste, die nach oben gerichtet ist, kann das Fenster geöffnet werden und entgegengesetzt dazu, wird das Fenster mit der nach unten zeigenden Pfeiltaste geschlossen. Auf der graphischen Oberfläche werden oben links die verschiedenen gemessenen Sensorwerte für die Temperatur, die Luftfeuchtigkeit, die Bodenfeuchtigkeit und die Helligkeit ausgegeben. 
 
Die aufgezählten Funktionen auf der graphischen Oberfläche werden sowohl bei Anmeldung mit einer Kinderkarte, als auch bei Anmeldung mit einer Masterkarte angezeigt. Für die letztgenannte werden jedoch noch aufgrund der Zugriffsrechte im unteren Bereich der GUI die Auslösezeitpunkte der Alarmanlage, als auch die der An- und Abmeldezeitpunkte ausgegeben, welche vom System protokolliert und in zwei externen Dateien gespeichert werden. 



[Bill of Materials](https://github.com/okapi-dev-team/API/blob/master/Fritzing_Bill_of_Materials.pdf)
   