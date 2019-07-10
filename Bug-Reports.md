## 1. Bug-Report (Philipp Huhnke)

#### Lfd. Nr.:           
1.
#### Revisionsnummer:           
f08f81748ab16e3578c94b23fc0a8f536de8ca32
#### Bearbeiter:        
Philipp Huhnke
#### Erwartetes Verhalten:
Nach dem Abmelden des Benutzers aus der GUI sollte nur noch der Bildschirmschoner angezeigt werden
#### Fehlerbeschreibung: 
Nach dem Abmelden des Benutzers aus der GUI, waren die Schaltflächen der Buttons für die Fenstersteuerung nicht mehr sichtbar aber noch funktionsfähig
#### Reproduktion:       
Start des Programms (Arduino + Processing) ,<br>
Anmeldung eines Benutzers mittels RFID-Karte, <br>
Abmeldung des Benutzers über die GUI, <br>
Bewegung des Cursors über das Gebiet der Buttons für die Fenstersteuerung, <br>
Klicken mit linker Maustaste
#### System:             
macOS 10.14.5
#### Mögliche Lösung:    
Auslösen der Buttons der Fenstersteuerung nur mit angezeigter GUI (Hauptbildschirm) möglich.
#### Überarbeiteter Code:
Rev.Nummer: 29fe96e1c84eb178a6e39be27b3a67e1c4133b6c

***

## 2. Bug-Report (Till Borcherding)

#### Lfd. Nr.:           
2.
#### Revisionsnummer:           
ac6a7f2fcb964c190c66cd40978f3ed7775f2546
#### Bearbeiter:         
Till Borcherding
#### Erwartetes Verhalten:
Nach der Abmeldung von Benutzer 2 aus der GUI sollten keine Signale mehr gesendet werden
#### Fehlerbeschreibung: 
Die GUI sendet trotz Abmeldung des Benutzers 2 noch ein Signal für das Öffnen des Fensters
#### Reproduktion:       
Start des Programms (Arduino + Processing), <br>
Benutzer 2 mit RFID-Karte anmelden, <br>
Fenster über die GUI öffnen, <br>
LED-Rückmeldung für geöffnetes Fenster abwarten, <br>
Benutzer 2 über GUI abmelden, <br>
LED gibt erneut Signal für geöffnetes Fenster
#### System:             
macOS 10.14.5
#### Mögliche Lösung:    
Erstellung eines toggles für die Fenstersteuerung, der den Fensterstatus dauerhaft speichert.
#### Überarbeiteter Code:
Rev.Nummer: 86dbb70db3df51cf95ae3c1b76e9f38bbd79d3aa

***

## 3. Bug-Report (Thomas Böke)

#### Lfd. Nr.:           
3.
#### Revisionsnummer:           
aee694982f96ca11c691db53f72499517cd95b22
#### Bearbeiter:         
Thomas Böke
#### Erwartetes Verhalten:
Die Messwerte für die Temperatur und Luftfeuchtigkeit sollten aus dem DHT22 Sensor ausgelesen und auf der GUI angezeigt werden
#### Fehlerbeschreibung: 
Programmfreeze (Processing) durch das Auslesen von fehlerhaften Messwerten des DHT22 Sensors
#### Reproduktion:       
Start des Programms (Arduino + Processing), <br>
Automatisches Auslesen der Temperatur und Luftfeuchtigkeit über den DHT22 Sensors, <br>
Warten auf das Übertragen von fehlerhaften Messwerten (keine Zahlen)
#### System:             
macOS 10.14.5
#### Mögliche Lösung:    
Einbinden einer neuen DHT22 Bibliothek mit neuen Funktionen zum Auslesen des Sensors. <br>
Wenn der Status des ausgelesenen Messwerts nicht einem sinnvollen Wert entspricht, werden Nullen für die Temperatur und die Luftfeuchtigkeit als Messwert übertragen.
#### Überarbeiteter Code:
Rev.Nummer: d95575cea246a6cc6d4f01b18f80bc542201a1c8

***

## 4. Bug-Report (Sebastian Knoche)

#### Lfd. Nr.:           
4.
#### Revisionsnummer:           
93e9f4d1cd5886722fb6c35cc051f7322b837d48
#### Bearbeiter:         
Sebastian Knoche
#### Erwartetes Verhalten:
Die Jalousie sollte entweder über die Zeitschaltuhr oder den Dämmerungsschalter gesteuert werden können
#### Fehlerbeschreibung: 
ODER-Verknüpfung von Zeitschaltuhr und Dämmerungsschalter führt bei eingeschalteter Alarmanlage zu einer endlosen Schleife des Schrittmotors (abwechselndes Schließen/Öffnen)
#### Reproduktion:       
Start des Programms (Arduino + Processing), <br>
Zeit der Zeitschaltuhr so einstellen, dass die Funktion runterfahren() für die Jalousie ausgeführt wird, <br>
Helligkeit des Dämmerungsschalters so einstellen, dass die Funktion hochfahren() für die Jalousie ausgeführt wird, <br>
Alarmanlage einschalten, <br>
Beendigung einer der beiden Funktionen führt zum Start der anderen Funktion (ODER-Verknüpfung)
#### System:             
macOS 10.14.5
#### Mögliche Lösung:    
Festlegung von unterschiedlichen Modi für die Zeitschaltuhr und den Dämmerungsschalter. <br>
Auswahl des ausschlaggebenden Modus für die Jalousiesteuerung über die GUI.
#### Überarbeiteter Code:
Rev.Nummer: d12177ea3218615e4c5d36284b4ffabbedda8f71 (Processing) <br>
Rev.Nummer: 7c61fdc6c8746fb0f0d19deee587386e5c932bb2 (Arduino)

***

## 5. Bug-Report (Felix Müller)

#### Lfd. Nr.:           
5.
#### Revisionsnummer:           
eacc33a789873ed69f7a856dcf1e6f4e746727db
#### Bearbeiter:         
Felix Müller
#### Erwartetes Verhalten:
Das Fenster sollte jederzeit sowohl manuell (Buttons über GUI) als auch die automatisch (Sensorwerte) gesteuert werden können
#### Fehlerbeschreibung: 
ODER-Verknüpfung der DHT Sensorwerte und der manuellen Eingabe über die GUI führt bei eingeschalteter Alarmanlage trotz manuellem Schließen des Fensters über die GUI zum Öffnen des Fensters
#### Reproduktion:       
Start des Programms (Arduino + Processing), <br>
DHT Sensor so einstellen, dass sich das Fenster öffnet, <br>
Alarmanlage einschalten, <br>
Fenster manuell über die GUI schließen
#### System:             
macOS 10.14.5
#### Mögliche Lösung:    
Manuelle Fenstersteuerung über die GUI ist nur noch bei ausgeschalteter Alarmanlage möglich. <br>
Bei eingeschalteter Alarmanlage wird das Fenster automatisch in Abhängigkeit der Sensorwerte gesteuert. <br>
#### Überarbeiteter Code:
Rev.Nummer: 330d89daea5a03ef3316c4fad54d101de98c5aec