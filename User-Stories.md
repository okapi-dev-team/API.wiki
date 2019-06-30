> Die unten aufgeführten User-Stories folgen dem Schema:
> **[Als `[Rolle]` möchte ich `[eine Aktion]` ausführen, weil sie `[diesen Nutzen]` bringt.]**


## User-Story 1 (Philipp Huhnke)

Als Hauseigentümer möchte ich eine RFID Anmeldung am Eingang meines Hauses haben, worauf mir einerseits das Datum und die Uhrzeit anzeigt werden und die mir andererseits eine Steuerung der Alarmanlage ermöglicht, weil dadurch nur befugte Chipinhaber die Alarmanlage bedienen und steuern können.

### Zielkriterien

* Z1.1: Der Status und die Zugriffsrechte des Chipinhabers wird erkannt und ausglesen.
* Z1.2: Abgleich der Karte mit der angelegten Datenbank, ob der Chipinhaber hinterlegt ist.
* Z1.3: Freigabe der Tasten zur Steuerung der Alarmanlage nur für einen autorisierten Chipinhaber. Andere Chipkarten ermöglichen keinen Zugriff.
* Z1.4: Auf dem Display wird vor und nach der Autorisierung und Bedienung automatisch das Datum und die Uhrzeit angezeigt.

***

## User-Story 2 (Thomas Böke)

Als Kunstsammler möchte ich meine teuren Kunstwerke vor Einbrüchen sichern, weil sie in Sicherheit sein sollen, wenn ich nicht Zuhause bin.

### Zielkriterien

* Z2.1: Bei aktivierter Alarmanlage, gibt der Bewegungssensor ein Signal an den Arduino weiter, sobald eine Bewegung detektiert wird.
* Z2.2: Wird der Bewegungssensor ausgelöst, wird ein akustisches Signal zur Warnung ausgegeben.
* Z2.3: Durch das ausgegebene Signal bei ausgelöstem Bewegungssensor wird eine Lampe als visuelles Signal eingeschaltet. 
* Z2.4: Bei einem Auslösen der Alarmanlage, wird die Uhrzeit und das Datum des Auslösezeitpunktes protokoliert.

***

## User-Story 3 (Till Borcherding)

Als Rollstuhlfahrer möchte ich eine Übersicht über die einzelnen Funktionen des Hauses in Form einer graphischen Oberfläche (GUI) haben, weil ich so nicht in jeden einzelnen Raum fahren muss, um diesen zu überprüfen.

### Zielkriterien

* Z3.1: Auf der graphischen Oberfläche werden die einzelnen aktuellen Sensorwerte für die Temperatur und die Luftfeuchtigkeit angezeigt.
* Z3.2: Steuerung eines Fensters im Gewächshaus über die graphische Oberfläche bei ausgeschalteter Alarmanlage.
* Z3.3: Auf der graphischen Oberfläche werden das Datum, die Uhrzeit und ein Kürzel des angemeldeten Benutzers angezeigt.
* Z3.4: Protokollausgabe der An-/Abmeldeereignisse, sowie der Auslösezeitpunkte der Alarmanlage nur für den Masterkey, der alle Zugriffsrechte besitzt.
***

## User-Story 4 (Sebastian Knoche)

Als Familienmitglied möchte ich, bei deaktivierter Alarmanlage, die Jalousie manuell über eine Fernbedienung steuern können, weil ich zur Bedienung der Jalousie nicht immer bis zu dem Raum laufen möchte, um sie dann vor Ort zu betätigen.

### Zielkriterien

* Z4.1: Über einen Abstandssensor sind die Anschlagpunkte der Jalousie für den geöffneten und den geschlossenen Zustand definiert. 
* Z4.2: Bei aktiver Alarmanlage wird die Jalousie automatisch über eine Zeitschaltuhr gesteuert.
* Z4.3: Bei aktiver Alarmanlage soll die Jalousie zusätzlich durch einen Dämmerungssensor gesteuert werden können.
* Z4.4: Bei deaktivierter Alarmanlage, kann die Jalousie über die Fernbedienung geschlossen oder geöffnet werden.

***

## User-Story 5 (Felix Müller)

Als Hobbygärtner möchte ich, dass das Fenster in meinem Gewächshaus bei aktivierter Alarmanlage automatisch in Abhängigkeit von der vorherrschenden Temperatur und der Luftfeuchtigkeit gesteuert wird, weil ich, auch wenn ich nicht zu Hause bin, für meine Pflanzen optimale Wachstumsbedingungen schaffen möchte.

### Zielkriterien

* Z5.1: Eine Messung liefert die aktuellen Daten der Temperatur und der Luftfeuchtigkeit im Gewächshaus.
* Z5.2: Mit einem Bodenfeuchtigkeitssensor wird die Bodenfeuchtigkeit im Gewächshaus bestimmt.
* Z5.3: Bei einer Unter- oder Überschreitung der Bodenfeuchtigkeit wird als optisches Warnsignal eine Lampe angeschaltet.
* Z5.4: Bei aktivierter Alarmanlage wird das Fenster des Gewächshauses automatisch geöffnet bzw. geschlossen, wenn die Sensorwerte der Temperatur oder der Luftfeuchtigkeit deren Sollwerte unter- oder überschreiten.