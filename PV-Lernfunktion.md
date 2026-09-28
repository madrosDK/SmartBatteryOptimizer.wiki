# PV-Lernfunktion

## Zweck

Die Lernfunktion soll die theoretische PV-Prognose an die reale Anlage anpassen. Dazu vergleicht SmartBatteryOptimizer für jede PV-Fläche die erwartete Leistung mit der tatsächlich gemessenen String-/MPPT-Leistung.

## PV String 1 bis PV String 3

Hier werden normale IP-Symcon-Variablen ausgewählt, deren aktueller Wert die Leistung des betreffenden Strings oder MPPTs in **Watt** enthält.

Bis zu drei Variablen können einer Fläche zugeordnet werden. Das Modul addiert sie.

Beispiel:

- PV String 1 = 1.800 W
- PV String 2 = 1.750 W
- PV String 3 = 1.900 W
- tatsächliche Leistung der Fläche = 5.450 W

Nur Variablen eintragen, die wirklich zu der betreffenden PV-Fläche gehören. Nicht dieselbe Stringvariable mehreren Flächen zuordnen.

## Auto

Aktiviert die automatische Kalibrierung dieser PV-Fläche. Ohne Auto bleiben die Messvariablen ohne Einfluss auf den gelernten Flächenfaktor.

## Lernzeitraum PV-Flächenfaktor

Bestimmt, wie weit zurück gültige Vergleichsdaten für die Berechnung des Auto-Faktors berücksichtigt werden. Standardmäßig werden **30 Tage** verwendet; der Zeitraum ist in der Konfiguration einstellbar.

Ein längerer Zeitraum reagiert ruhiger, aber langsamer auf Veränderungen. Ein kürzerer Zeitraum reagiert schneller, kann aber stärker schwanken.

## Kalibrierung erst ab erwarteter Leistung

Unterhalb dieser erwarteten Leistung wird kein Lernwert erzeugt.

Grund: Bei sehr geringer Leistung führen schon kleine Messfehler zu extremen Verhältnissen. Beispiel: 20 W Abweichung bei erwarteten 50 W wären bereits 40 %.

Ein Wert von z. B. 300 W bedeutet: Nur wenn die Fläche laut Prognose mindestens 300 W liefern sollte, darf dieser Zeitpunkt zur Kalibrierung beitragen.

## Minimaler und maximaler Auto-Faktor

Diese Grenzen verhindern, dass fehlerhafte Messungen oder unpassende Prognosen einen unrealistischen Korrekturfaktor erzeugen.

Beispiel mit 0,50 bis 1,50:

- kleiner als 0,50 wird nicht zugelassen
- größer als 1,50 wird nicht zugelassen

Diese Grenzen sind Schutzgrenzen und keine Zielwerte.

## Ausrichtung bekannt

Ist Azimut und Neigung bekannt, aktivieren. Das Modul kann dann aus der Wetter-/Strahlungsprognose eine geometrisch passende Prognose für diese Fläche erstellen.

Ist die Ausrichtung unbekannt, deaktivieren. Dann sind String-/MPPT-Messwerte besonders wichtig.

## Lernphase bei unbekannter Ausrichtung

Bei unbekannter Ausrichtung wird die automatische Batterieeinspeisung erst nach der eingestellten Anzahl **gültiger Lerntage** freigegeben. Standardmäßig sind 30 Tage vorgesehen.

Ein gültiger Lerntag muss verwertbare PV-Messdaten liefern. 30 Kalendertage ohne brauchbare Messwerte reichen daher nicht automatisch aus.

Während der Lernphase dürfen Prognose, Börsenpreisabruf und Planberechnung bereits laufen. Nur die automatische Einspeisung bleibt gesperrt.


## Einspeisebegrenzung und Auto-Faktor

Messpunkte während einer aktiven Einspeisebegrenzung dürfen nicht für den Auto-Faktor verwendet werden. Beispiel: Die PV könnte 14 kW liefern, die Anlage darf aber nur 10 kW ins Netz einspeisen. Wird die PV dadurch abgeregelt, würde ein Vergleich zwischen Prognose und Ist-Leistung sonst fälschlich einen zu kleinen Auto-Faktor ergeben.

Dafür stehen folgende Einstellungen zur Verfügung:

- **Netzeinspeisung für Kalibrier-Sperre**: aktuelle Wirkleistung am Netzanschlusspunkt.
- **Einspeisegrenze**: z. B. 10.000 W.
- **Toleranz unter Einspeisegrenze**: z. B. 500 W.
- **Vorzeichen invertieren**: aktivieren, wenn Einspeisung als negativer Wert geliefert wird.

Bei 10.000 W Grenze und 500 W Toleranz wird ab **9.500 W** das Speichern neuer Auto-Faktor-Messpunkte pausiert. Der bisher gelernte Faktor bleibt unverändert. Im Status erscheint der Hinweis `Lernen pausiert – Einspeisebegrenzung aktiv`.

### Einspeisefaktor 0 %

Ab Version 1.9.77 ist auch die konfigurierte **Variable Einspeisefaktor (%)** eine harte Kalibriersperre. Steht sie auf `0 %`, ist die reale PV-Erzeugung durch die Einspeisefreigabe begrenzt und darf deshalb nicht mit der theoretischen Prognose verglichen werden. In diesem Zustand werden keine neuen Kalibrierintervalle gespeichert. Bei einer automatischen Preissperre durch **Mindestpreis Einspeisung** gilt dieselbe Regel.

Beginn und Ende solcher Sperrzeiten werden intern protokolliert. Beim Ende einer Sperre wird der Integrationsstartpunkt verworfen und neu gesetzt, sodass kein Energieintervall ueber eine gesperrte Zeit hinweg in die Kalibrierung gelangt.

### Kalibrierdaten gezielt bereinigen

Ab Version 1.9.78 oeffnet **PV-Kalibrierdaten loeschen ...** einen Dialog. Dort werden Datum sowie Von- und Bis-Zeit direkt fuer den Loeschvorgang ausgewaehlt. Datum ist auf heute, Von auf 00:00 und Bis auf die aktuelle Uhrzeit vorbelegt. Die Bereinigung betrifft nur die PV-Kalibrierung, nicht Lastprofil, Nachtverbrauch oder Prognoseanbieter-Historie. Nach dem Loeschen werden Gesamt- und Stundenfaktoren aus den verbleibenden gueltigen Intervallen neu berechnet.


## PV-Kalibrierung / Auto-Faktoren zurücksetzen

Der gleichnamige Button löscht die gespeicherten Kalibrier-Messpunkte und Auto-Faktoren aller PV-Flächen. Danach startet jede aktivierte Auto-Kalibrierung wieder mit **1,000** und baut den Faktor aus neuen Messwerten über den eingestellten **Lernzeitraum PV-Auto-Faktor** neu auf.

Das Zurücksetzen betrifft **nicht** das gelernte Verbraucherlastprofil und **nicht** den Nachtverbrauch. Bei Flächen mit unbekannter Ausrichtung werden allerdings auch die dafür gespeicherten gültigen PV-Lerntage gelöscht. Die automatische Einspeisung bleibt dann wieder gesperrt, bis die konfigurierte Zahl gültiger Lerntage erreicht ist.

## Energie-basierte Auto-Kalibrierung ab v1.5.0

Ab v1.5.0 wird der Auto-Faktor als echter Energievergleich in **kWh** gebildet. Das Modul integriert die theoretische Leistung vor Auto-Faktor und die gemessene String-/MPPT-Leistung über dieselben gültigen Zeitintervalle.

`Auto-Faktor = Ist-Erzeugung kWh / Prognose vor Auto-Faktor kWh`

Beispiel: Werden über die gültigen Lernintervalle 250,0 kWh prognostiziert und real 287,5 kWh erzeugt, ergibt sich 287,5 / 250,0 = **1,150**. Die Diagnose zeigt deshalb ab dieser Version Prognose-kWh, Ist-kWh, Verhältnis und den daraus begrenzten Auto-Faktor statt schwer interpretierbarer Watt-Summen.

Der Lernzeitraum bleibt einstellbar, standardmäßig 30 Tage. Zeiträume mit erkannter Einspeisebegrenzung werden nicht integriert. Alte Watt-basierte Samples werden beim Update auf v1.5.0 einmalig gelöscht; die Auto-Kalibrierung startet sauber neu.

### 1.9.25 – PV-Kalibrierung im 30-Sekunden-Takt
Die PV-Kalibrierung und die Diagnose-HTMLBox werden alle 30 Sekunden aus lokalen IP-Symcon-Werten aktualisiert. Eine erkannte Einspeiseabregelung bleibt verriegelt und wird erst aufgehoben, wenn die Einspeisung fünf Minuten durchgehend unter der konfigurierten Sperrschwelle liegt. Ein einzelner Messwert unterhalb der Schwelle hebt die Sperre nicht auf. Externe Prognoseanbieter werden dadurch nicht häufiger abgefragt.

### 1.9.28 – Mehrheitsbasierte Abregelung
Die PV-Lernsperre wertet ein rollendes 2-Minuten-Fenster aus. Standardmäßig schaltet sie bei mindestens 75 % Messwerten an/über der Sperrschwelle ein und bei mindestens 75 % Messwerten darunter wieder aus. Der Prozentsatz ist konfigurierbar. Bei Aktivierung werden ausschließlich der Sperrzeitraum sowie zwei Minuten vor dem ersten hohen Messwert verworfen; nach Freigabe werden neue Werte sofort wieder zur Kalibrierung verwendet.


### 1.9.79 – Zeitreihen im IP-Symcon Archiv
PV-Kalibrierung und Einspeise-Statistik verwenden ab 1.9.79 das **IP-Symcon Archive Control** als primären Langzeitspeicher. Für jede PV-Fläche legt das Modul versteckte archivierte Variablen für **Prognoseleistung** und **Istleistung** an. Gesperrte Kalibrierzeiten (Abregelung oder Einspeisefaktor 0 %) werden mit 0 W geführt und beeinflussen dadurch den Energievergleich nicht. Stunden-, Tages- und Saisonwerte können aus dem Archiv neu aufgebaut werden.

Beim ersten Start von 1.9.79 werden die vorhandenen Kalibrierdaten automatisch übernommen. Aktuelle Energieintervalle werden zeitlich übertragen; bereits saisonal verdichtete Altwerte werden unter Erhalt von Gesamtenergie, Ist/Prognose-Verhältnis, Stundenbezug und Lerntagen in die Archivstruktur migriert. Die alten JSON-Werte bleiben als Sicherheitskopie bestehen.

Auch die Preis-Einspeiseautomatik schreibt abgeschlossene Einspeisefenster in eigene archivierte Variablen (kWh, Erlös, Planmenge und Fensterzähler). Das Monats-Highcharts liest diese Historie anschließend aus dem Archiv. Die Statusvariable **Archiv-Datenspeicher** zeigt den Migrations-/Archivstatus.

Die Funktion **PV-Kalibrierdaten löschen ...** löscht den ausgewählten Zeitraum jetzt direkt aus den archivierten PV-Zeitreihen und reaggregiert die betroffenen Variablen. **PV-Kalibrierung zurücksetzen** leert die PV-Lernarchive vollständig; die Einspeise-Statistik wird dabei nicht gelöscht.


### 1.9.80 – Korrektur der Open-Meteo-Stundenlage
Da Open-Meteo die Globalstrahlung als Mittelwert der vorhergehenden Stunde liefert, wird der Zeitstempel vor der Kalibrierung um eine Stunde auf den Intervallbeginn normalisiert. Vorhandene Lerndaten bleiben erhalten: die archivierte Prognose-Zeitreihe wird einmalig aus der Sicherheitskopie mit korrigierter Stundenlage neu aufgebaut, während die Ist-Zeitreihe unverändert bleibt. Alte Provider-Gewichte werden zurückgesetzt und auf der korrigierten Zeitbasis neu gelernt.
