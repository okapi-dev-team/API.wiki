## 1. Bug-Report (Philipp Huhnke)

#### Lfd. Nr.:           
1
#### Revision:           [Revisionsnr.]
#### Bearbeiter:        
Philipp Huhnke
#### Fehlerbeschreibung: 
Nach dem Abmelden des Benutzers aus der GUI, waren die Schaltflächen der Buttons für die Fenstersteuerung noch vorhanden
#### Reproduktion:       
Start des Programms (Arduino + Processing),
Anmeldung eines Benutzers mittels RFID-Karte,
Abmeldung des Benutzers über die GUI
Bewegung des Cursors über das Gebiet der Buttons für die Fenstersteuerung
#### System:             
macOS 10.14.5
#### Mögliche Lösung:    [blabla]
#### Link zum Issue:     [(https://github.com/TUBSAPISS2018/Template/issues/1)]

#### oder: Beschreibung hier entsprechend der verlinkten [Issue-Vorlage](https://github.com/TUBSAPISS2018/Template/issues/1)

***


## 2. Bug-Report (Till Borcherding)

#### Lfd. Nr.:           
2
#### Revision:           [Revisionsnr.]
#### Bearbeiter:         
Till Borcherding
#### Fehlerbeschreibung: 
Fenstertaster Funktion verändert und Servo für Fenstersteuerung hinzugefügt 
#### Reproduktion:       
Start des Programms (Arduino + Processing),

#### System:             
macOS 10.14.5
#### Mögliche Lösung:    [blabla]
#### Link zum Issue:     [(https://github.com/TUBSAPISS2018/Template/issues/1)]

#### oder: Beschreibung hier entsprechend der verlinkten [Issue-Vorlage](https://github.com/TUBSAPISS2018/Template/issues/1)

***

## 3. Bug-Report (Thomas Böke)

#### Lfd. Nr.:           
3
#### Revision:           [Revisionsnr.]
#### Bearbeiter:         
Thomas Böke
#### Fehlerbeschreibung: 
Programmfreeze (Processing) durch das Auslesen von fehlerhaften Messwerten des DHT22 Sensors
#### Reproduktion:       
Start des Programms (Arduino + Processing),
Automatisches Auslesen der Temperatur und Luftfeuchtigkeit über den DHT22 Sensors,
Warten auf das Übertragen von fehlerhaften Messwerten (keine Zahlen)
#### System:             
macOS 10.14.5
#### Mögliche Lösung:    
Einbinden einer neuen DHT22 Bibliothek mit neuen Funktionen zum Auslesen des Sensors.
Wenn der Status des ausgelesenen Messwerts nicht einem sinnvollen Wert entspricht, werden Nullen für die Temperatur und die Luftfeuchtigkeit als Messwert übertragen.
#### Link zum Issue:     [(https://github.com/TUBSAPISS2018/Template/issues/1)]

#### oder: Beschreibung hier entsprechend der verlinkten [Issue-Vorlage](https://github.com/TUBSAPISS2018/Template/issues/1)

***

## 4. Bug-Report (Sebastian Knoche)

#### Lfd. Nr.:           
4
#### Revision:           [Revisionsnr.]
#### Bearbeiter:         
Sebastian Knoche
#### Fehlerbeschreibung: 
Gleichzeitige Erfüllung der Zeitschaltuhr (Bedingung für das Runterfahren ist erfüllt) und des Dämmerungsschalters  (Bedingung für das Hochfahren ist erfüllt) führen durch die ODER-Verknüpfung zu einer endlosen Schleife des Schrittmotors
Modus für Jalousiesteuerung (Dämmerungsschalter oder Zeitschalter) 
#### Reproduktion:       
Start des Programms (Arduino + Processing),
Zeit der Zeitschaltuhr so einstellen, dass die Funktion runterfahren() für die Jalousie ausgeführt wird,
Helligkeit des Dämmerungsschalters so einstellen, dass die Funktion hochfahren() für die Jalousie ausgeführt wird,
Beendigung einer der beiden Funktionen führt zum Start der anderen Funktion (ODER-Verknüpfung)
#### System:             
macOS 10.14.5
#### Mögliche Lösung:    
Festlegung von unterschiedlichen Modi für die Zeitschaltuhr und den Dämmerungsschalter.
Auswahl des ausschlaggebenden Modus für die Jalousiesteuerung über die GUI
#### Link zum Issue:     [(https://github.com/TUBSAPISS2018/Template/issues/1)]

#### oder: Beschreibung hier entsprechend der verlinkten [Issue-Vorlage](https://github.com/TUBSAPISS2018/Template/issues/1)

***

## 5. Bug-Report (Felix Müller)

#### Lfd. Nr.:           
5
#### Revision:           [Revisionsnr.]
#### Bearbeiter:         
Felix Müller
#### Fehlerbeschreibung: 
Oder Verknüpfung von Sensorwerten und manueller Eingabe führt trotz negativer manueller Eingabe zum Öffnen des Fensters
#### Reproduktion:       [Wie ist es genau passiert?]
#### System:             
macOS 10.14.5
#### Mögliche Lösung:    
Deaktivierung der manuellen GUI Taster für Fenstersteuerung bei aktivierter Alarmanlage 
#### Link zum Issue:     [(https://github.com/TUBSAPISS2018/Template/issues/1)]

#### oder: Beschreibung hier entsprechend der verlinkten [Issue-Vorlage](https://github.com/TUBSAPISS2018/Template/issues/1)