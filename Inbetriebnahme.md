#### Inbetriebnahme: <br>
* Installation von Arduino IDE und Processing <br>
* Herunterladen des Code-Repositories <br>
* Einfügen der heruntergeladenen Libraries in Library Ordner der Arduino IDE <br>
* Öffnen des aktuellsten Arduino Commits (z.Z. US03_32_Ard) und des aktuellsten Processing Commits (z.Z. US03_22_Pro) <br>
* Anpassen des seriellen Ports an den der Arduino angeschlossen ist im Processing Sketch <br>
  * Zeile 31: Port=new Serial(this,Serial.list()[XXX],9600) <br>
  * Für `**_XXX_**` Nummer des seriellen Ports eintragen <br>
* Hochladen des Arduino Commits auf den angeschlossenen Arduino <br>
* Ausführen des Processing Commits <br>