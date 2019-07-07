## 1. Bug-Report (Philipp Huhnke)

#### Lfd. Nr.:           
1
#### Revision:           [Revisionsnr.]
#### Bearbeiter:        
Philipp Huhnke
#### Fehlerbeschreibung: 
Nach dem Abmelden des Benutzers aus der GUI, waren die Schaltflächen der Buttons für die Fenstersteuerung noch vorhanden
#### Reproduktion:       
Start des Programms (Arduino + Processing) ,<br>
Anmeldung eines Benutzers mittels RFID-Karte, <br>
Abmeldung des Benutzers über die GUI, <br>
Bewegung des Cursors über das Gebiet der Buttons für die Fenstersteuerung
#### System:             
macOS 10.14.5
#### Mögliche Lösung:    
???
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
???
#### Reproduktion:       
???
#### System:             
macOS 10.14.5
#### Mögliche Lösung:    
???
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
Start des Programms (Arduino + Processing), <br>
Automatisches Auslesen der Temperatur und Luftfeuchtigkeit über den DHT22 Sensors, <br>
Warten auf das Übertragen von fehlerhaften Messwerten (keine Zahlen)
#### System:             
macOS 10.14.5
#### Mögliche Lösung:    
Einbinden einer neuen DHT22 Bibliothek mit neuen Funktionen zum Auslesen des Sensors. <br>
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
Bei eingeschalteter Alarmanlage wird das Fenster automatisch in Abhängigkeit der Sensorwerte gesteuert.
#### Link zum Issue:     [(https://github.com/TUBSAPISS2018/Template/issues/1)]

#### oder: Beschreibung hier entsprechend der verlinkten [Issue-Vorlage](https://github.com/TUBSAPISS2018/Template/issues/1)