# PV-Prognose und Korrekturfaktoren

## Was wird überhaupt prognostiziert?

Für jede eingetragene PV-Fläche berechnet SmartBatteryOptimizer aus Standort, installierter Leistung, Azimut und Neigung eine stündliche erwartete PV-Leistung. Der Azimut wird direkt als `-180° bis +180°` eingegeben: `0° = Süd`, `-90° = Ost`, `+90° = West`, `±180° = Nord`. Die Flächen werden anschließend zur Prognose der Gesamtanlage addiert.

Die Rohprognose ist eine theoretische Erwartung. Eine reale Anlage erreicht diese Leistung nicht immer, z. B. durch Wechselrichterverluste, Kabelverluste, Temperatur, Verschattung, Verschmutzung, Modulalterung oder weil die tatsächliche Anlagenleistung von der eingetragenen Nennleistung abweicht.

Deshalb gibt es mehrere Faktoren.

## Systemwirkungsgrad

Der **Systemwirkungsgrad** bildet allgemeine technische Verluste der PV-Anlage ab.

Beispiel:

- theoretische Prognose: 10,0 kW
- Systemwirkungsgrad: 0,90
- danach verwendete Leistung: 9,0 kW

`0,90` bedeutet also: Von der theoretisch möglichen PV-Leistung werden 90 % als real nutzbare AC-Leistung angesetzt.

Der Systemwirkungsgrad gilt für die **gesamte Anlage**.

## Globaler PV-Korrekturfaktor

Der **globale PV-Korrekturfaktor** korrigiert die bereits berechnete PV-Prognose der **gesamten Anlage** zusätzlich nach oben oder unten.

Er korrigiert **nicht** den Börsenpreis, den Batteriestand oder den Verbrauch. Er verändert ausschließlich die erwartete PV-Erzeugung.

Beispiel:

- berechnete PV-Prognose nach Systemwirkungsgrad: 30,0 kWh für morgen
- globaler PV-Korrekturfaktor: 0,95
- für die Optimierung verwendete Prognose: 28,5 kWh

Bedeutung:

| Faktor | Wirkung |
|---:|---|
| 1,00 | keine zusätzliche Korrektur |
| 0,95 | PV-Prognose wird um 5 % reduziert |
| 0,90 | PV-Prognose wird um 10 % reduziert |
| 1,05 | PV-Prognose wird um 5 % erhöht |
| 1,10 | PV-Prognose wird um 10 % erhöht |

**Startempfehlung: 1,00.** Erst ändern, wenn die gesamte Prognose dauerhaft zu hoch oder zu niedrig ist.

## Faktor einer einzelnen PV-Fläche

Jede PV-Fläche besitzt zusätzlich einen eigenen **Faktor**. Dieser korrigiert nur diese eine Dachfläche.

Beispiel:

- Süd: 10 kWp, Faktor 1,00
- Ost: 5 kWp, Faktor 0,90
- West: 5 kWp, Faktor 0,80

Damit kann z. B. eine teilweise verschattete Westfläche dauerhaft niedriger bewertet werden, ohne die Südfläche zu verändern.

## Auto-Faktor

Ist **Auto** für eine PV-Fläche aktiviert und sind PV-String-/MPPT-Variablen zugeordnet, kann das Modul die erwartete Leistung mit der tatsächlich gemessenen Leistung dieser Fläche vergleichen.

Beispiel:

- erwartete Leistung der Fläche: 5.000 W
- tatsächliche Summe der Strings: 4.500 W
- Verhältnis: 4.500 / 5.000 = 0,90

Aus vielen solchen gültigen Messungen wird ein stabiler Auto-Faktor gelernt. Ein einzelner bewölkter Messpunkt soll den Faktor nicht bestimmen.

## Zusammenspiel der Faktoren

Vereinfacht wird die Prognose in mehreren Schritten korrigiert:

`theoretische Flächenprognose × Systemwirkungsgrad × Flächenfaktor × Auto-Faktor × globaler PV-Korrekturfaktor`

Beispiel:

- theoretische Leistung: 6.000 W
- Systemwirkungsgrad: 0,90
- Flächenfaktor: 0,95
- Auto-Faktor: 0,92
- globaler Faktor: 1,00

Ergebnis: ca. 4.720 W erwartete reale Leistung.

### Was soll ich am Anfang einstellen?

Wenn die Anlage noch nicht kalibriert ist:

- Systemwirkungsgrad: den im Modul vorgegebenen Standard verwenden
- Globaler PV-Korrekturfaktor: **1,00**
- Faktor je PV-Fläche: **1,00**
- Auto: aktivieren, wenn passende String-/MPPT-Leistungsvariablen vorhanden sind

So vermeidest du, dieselbe Abweichung gleichzeitig über mehrere Faktoren manuell zu korrigieren.


## PV-Prognose Diagramm
Ab Version 1.4.4 zeigt die HTMLBox **PV-Prognose Diagramm** heute und morgen als 48 Stundenbalken. Die Balkenhöhe ist die prognostizierte mittlere Gesamtleistung aller aktiven PV-Flächen in kW. Ab Version 1.4.5 wird für den heutigen Tag zusätzlich die tatsächlich gemessene PV-Leistung als schmalerer **gelber Balken direkt über der Prognose** dargestellt. Unter der Grafik stehen Prognose heute, tatsächliche Produktion heute bis jetzt und Prognose morgen. Die Ist-Daten stammen bevorzugt aus der konfigurierten PV-Istleistung-Gesamtvariable; andernfalls werden die PV-String-/MPPT-Variablen der aktiven Flächen summiert. Die aktuelle Stunde zeigt den Mittelwert bis zum jetzigen Zeitpunkt.


## Diagnose der Auto-Kalibrierung (ab 1.4.4)

Die HTMLBox **PV-Kalibrierung Diagnose** macht die Berechnung pro PV-Fläche transparent. Angezeigt werden Theorie vor Auto-Faktor, Prognose mit Auto-Faktor, gemessene String-/MPPT-Leistung, aktuelles Verhältnis Ist/Theorie, Lern-Summen, Auto-Faktor, Samplezahl und letzter Lernwert.

Die Berechnung des Auto-Faktors lautet:

`Auto-Faktor = Summe tatsächlich erzeugte Energie (kWh) / Summe theoretische Energie vor Auto-Faktor (kWh)`

Ab v1.5.0 werden ausschließlich energetisch integrierte, gültige Intervalle innerhalb von **PVCalibrationDays** verwendet. Prognose und Ist werden über denselben Zeitraum in kWh verglichen. Die Diagnose zeigt die aufsummierten kWh und macht damit unmittelbar sichtbar, warum ein Faktor größer oder kleiner 1 entsteht.

## Prognose heute und morgen

Zusätzlich zu **PV Prognose morgen** gibt es **PV Prognose heute**. Das Highcharts-PV-Diagramm zeigt 48 Stunden: heute 00:00–24:00 und morgen 00:00–24:00 als stündliche Balken, mit einer optischen Tagestrennung.


## Historischer Prognosevergleich (v1.4.6)

Die PV-Grafik zeigt die Stundenwerte als **kWh pro Stunde**. Transparente gelbe Balken zeigen die tatsächlich erzeugte Energie aus dem IP-Symcon-Archiv. Mit den Pfeiltasten unter der Grafik kann tageweise zurück- und vorgeblättert werden. Day-Ahead-Prognosen werden gespeichert, damit vergangene Prognosen mit den realen Produktionswerten verglichen werden können. Bereits vergangene Tage vor Installation dieser Version können nicht als ursprüngliche Prognose rekonstruiert werden.


## Stabilisierung PV-Prognose-Diagramm (v1.4.7)

Die Highcharts-Ausgabe wurde wieder auf einen einfachen, IP-Symcon-kompatiblen Aufbau zurückgeführt. Beim Blättern zwischen Tagen wird das Diagramm vollständig neu aufgebaut. Prognose und Ist-Produktion werden weiterhin als kWh je Stunde dargestellt; die Ist-Werte sind transparent gelb überlagert.

## Diagrammzeitraum und Aktualisierung

Ab Version 1.4.8 zeigt das PV-Prognose-Diagramm nur den Bereich **06:00 bis 22:00 Uhr**. Das betrifft ausschließlich die Darstellung. Prognoseberechnung, Kalibrierung und Tages-kWh verwenden weiterhin den vollständigen Tag. Unter dem Diagrammtitel steht der Zeitpunkt der letzten Aktualisierung.

Die Prognose wird im eingestellten Aktualisierungsintervall (`RefreshMinutes`, Standard 30 Minuten, Minimum 5 Minuten) neu geladen und berechnet. Eine manuelle Neuberechnung bzw. das Aktivieren der Einspeiseautomatik löst ebenfalls eine Aktualisierung aus.

## Historische Prognosewerte
Bereits vollständig vergangene Stunden werden nachträglich nicht mehr mit neueren Wetterprognosen überschrieben. Nur die aktuelle Stunde und zukünftige Stunden werden aktualisiert. So kann die damals gültige Prognose später korrekt mit der tatsächlichen Erzeugung verglichen werden.

## Prognosequellen Open-Meteo und Forecast.Solar
Open-Meteo und Forecast.Solar können unabhängig voneinander aktiviert werden. Ist nur eine Quelle aktiv, wird ausschließlich diese verwendet. Sind beide aktiv, entsteht die verwendete PV-Prognose als automatisch gewichtete Kombination.

Die Gewichtung wird aus den historischen Prognosefehlern gelernt. Dazu werden die Prognosen jeder Quelle stundenweise eingefroren und später mit der tatsächlichen PV-Erzeugung verglichen. Die Quelle mit dem geringeren mittleren absoluten Stundenfehler erhält ein höheres Gewicht. Der Lernzeitraum ist konfigurierbar. Bei noch zu wenigen historischen Vergleichswerten werden beide Quellen zunächst gleich gewichtet.

Forecast.Solar kann mit der kostenlosen Public API ohne API-Key verwendet werden. Optional kann ein eigener Forecast.Solar API-Key eingetragen werden.

## pvnode
pvnode V2 kann als dritte Prognosequelle aktiviert werden. Erforderlich sind eine in pvnode angelegte Site, deren `site_id` sowie ein API-Key. Der API-Key wird als Bearer-Token an `GET /v2/forecast/{site_id}` gesendet. Das Modul fordert heute und morgen in UTC an und fasst die gelieferten 15-Minuten-Leistungswerte zu Stundenwerten zusammen.

pvnode wird wie die anderen Quellen getrennt historisiert. Vollständig vergangene Prognosestunden werden nicht mehr verändert und fließen anschließend in die automatische Quellengewichtung ein.

### Schutz bei falschen Zugangsdaten
Wird eine pvnode-Abfrage wegen ungültiger Authentifizierung oder ungültiger Site dreimal hintereinander von der API abgelehnt, deaktiviert das Modul die pvnode-Quelle automatisch und entfernt den Haken `pvnode verwenden` aus der gespeicherten Instanzkonfiguration. Dadurch werden keine weiteren unnötigen Fehlanfragen erzeugt. Nach Korrektur von API-Key oder Site-ID muss `pvnode verwenden` erneut angehakt und die Konfiguration übernommen werden. Rate-Limits, Netzwerkprobleme und Serverfehler werden nicht als falsche Zugangsdaten gezählt.


## Debug-Modus (ab 1.5.7)
Über `Debug-Ausgaben aktivieren` kann eine ausführliche Diagnose zugeschaltet werden. Protokolliert werden unter anderem Aktualisierungsläufe, Prognosequellen und empfangene Datenmengen, PV-Quellengewichtung inklusive Anzahl historischer Vergleichswerte und MAE, PV-/Verbrauchslernen, Preisabruf, Einspeiseplanung, Steuerentscheidung und AlphaESS-Befehle. Zugangsschlüssel werden nicht ins Debug geschrieben.

Bei aktivem Debug enthält das PV-Prognosediagramm zusätzlich je aktive Quelle eine separat über die Legende einblendbare Prognoseserie. Die Anbieterreihen sind standardmäßig ausgeblendet, damit die bisherige kombinierte Prognose übersichtlich bleibt. Beim Namen jeder Anbieterreihe wird die aktuell gelernte Gewichtung in Prozent angezeigt. Vergangene Stundenwerte stammen weiterhin aus den eingefrorenen Quellprognosen und werden nicht nachträglich geändert.

## Sichtbarkeit der Debug-Prognoselinien
Die zuletzt über die Highcharts-Legende gewählte Sichtbarkeit von Open-Meteo, Forecast.Solar und pvnode wird im Browser gespeichert und nach Aktualisierung oder Neuaufbau wiederhergestellt.

### 1.9.6 – Stundenfaktor-Fallback und Forecast.Solar Public
Fehlt für eine Prognosestunde ein eigener PV-Korrekturfaktor, z. B. weil das Lernen wegen der Einspeisebegrenzung gesperrt war, verwendet die Prognose nun den Mittelwert der übrigen gültigen Stundenfaktoren. Nur wenn noch keine Stundenfaktoren vorhanden sind, wird auf den langfristigen Gesamtfaktor zurückgegriffen. Die Faktor-Minimum-/Maximumgrenzen gelten auch für den Fallback. Ersatzwerte werden nicht in die Lerndaten zurückgeschrieben.

Forecast.Solar Public wird pro aktiver PV-Fläche separat über `estimate/{lat}/{lon}/{Neigung}/{Azimut}/{kWp}` abgefragt. Die stündlichen Ergebnisse der Flächen werden danach zur Forecast.Solar-Gesamtprognose summiert. pvnode V2 bleibt unverändert.

### 1.9.8 – Diagrammtag merken und Forecast.Solar Mehrflächenprüfung
PV- und Verbrauchs-Highcharts merken den aktuell ausgewählten Kalendertag im Browser. Wird die HTMLBox durch eine Prognose-/Istwert-Aktualisierung neu aufgebaut, bleibt derselbe Tag ausgewählt, sofern er weiterhin im verfügbaren Zeitraum liegt.

Forecast.Solar Public wird pro aktiver PV-Fläche separat abgefragt. Die Ergebnisse werden zuerst flächenweise gesammelt und erst nach erfolgreicher Auflösung aller aktiven Flächen zur Gesamtanlage addiert. Ein Fehler oder HTTP-429 bei einer Fläche kann dadurch nicht mehr unbemerkt eine zu niedrige Teilanlagen-Prognose erzeugen. Erfolgreiche Flächenantworten werden bis zu sechs Stunden zwischengespeichert; fällt ein einzelner Live-Abruf aus, kann dessen letzte gültige Flächenprognose verwendet werden. Fehlt auch dieser Cache, wird Forecast.Solar für diesen Berechnungslauf komplett aus der Quellenmischung genommen statt nur eine Teilfläche zu verwenden. Die Variable `Forecast.Solar Flächenstatus` zeigt je Fläche die morgige kWh-Prognose, Live/Cache und die Gesamtsumme.

### 1.9.9 – Asynchrone manuelle Neuberechnung
Der Button `Prognose & Plan berechnen` startet die vollständige Berechnung jetzt über einen einmaligen Modul-Timer und gibt das Konfigurationsformular sofort wieder frei. `Letzte manuelle Aktion` zeigt den aktuellen Provider/Schritt sowie Abschluss oder Fehler. Der Worker schaltet seinen Timer vor der Berechnung wieder aus, damit Fehler keine Wiederholung auslösen.

### 1.9.10 – Lastprofil-Highcharts korrigiert
Die in 1.9.8 ergänzte Speicherung des ausgewählten Lastprofil-Tages enthielt in der erzeugten JavaScript-Zeile einen fehlerhaften PHP/JavaScript-String für den localStorage-Schlüssel. Nach einer Neuberechnung konnte das Lastprofil-Diagramm deshalb nicht mehr initialisiert werden. Der Schlüssel wird jetzt serverseitig korrekt als JSON/JavaScript-String erzeugt. Die Tagesauswahl bleibt bei HTMLBox-Aktualisierungen weiterhin erhalten.

### 1.9.11 – PV-Debug-Sichtbarkeit bleibt auch bei HTMLBox-Aktualisierung erhalten
Die Sichtbarkeit der einzelnen Debug-Prognosequellen wird nicht mehr ausschließlich im JavaScript/localStorage der aktuellen Highcharts-Instanz gehalten. Bei einem Legend-Klick wird der Zustand zusätzlich über `RequestAction` im Modul gespeichert. Beim vollständigen Neuaufbau der PV-HTMLBox wird dieser Zustand wieder als Startwert in Highcharts übernommen. Dadurch bleiben aktivierte/deaktivierte Debug-Profile sowohl beim Blättern als auch nach Prognose-, Istwert- und HTMLBox-Aktualisierungen erhalten.

### 1.9.15 – PV-Reset setzt auch Prognoseanbieter-Gewichtung zurück
`PV-Kalibrierung / Auto-Faktoren zurücksetzen` löscht jetzt zusätzlich die gelernte Anbietergewichtung und deren Fehlerhistorie. Alle aktuell aktivierten Prognosequellen erhalten unmittelbar eine neutrale Gleichgewichtung (bei drei Quellen je 33,3 %). Die Historie muss ebenfalls gelöscht werden, da die Gewichte sonst bei der nächsten Berechnung sofort wieder aus den alten Prognosefehlern rekonstruiert würden.

Der Reset führt keine externen Forecast-Abfragen mehr aus und wartet daher nicht auf Forecast.Solar, Open-Meteo oder pvnode. Vorhandene Prognosedaten bleiben bis zur nächsten regulären Aktualisierung bestehen; Diagramm und Diagnose werden unmittelbar mit Auto-Faktor 1,000 und neutralen Anbietergewichten neu gerendert. Danach beginnt das automatische Gewichtslernen mit neuen Daten von vorne.

### 1.9.16 – PV-Reset Fehler und Debug-Quellenlinien korrigiert
Der Reset-Aufruf der PV-Kalibrierungsdiagnose übergibt wieder die erforderliche Forecast-Struktur; dadurch tritt der Fehler `Too few arguments ... RenderPVCalibrationDiagnosisHTML()` nicht mehr auf.

Beim Zurücksetzen der Anbietergewichtung wird `PVSourceForecastHistoryJSON` nicht mehr gelöscht, da diese Historie zugleich die Open-Meteo-, Forecast.Solar- und pvnode-Debug-Linien im PV-Highcharts versorgt. Stattdessen wird ein Lern-Reset-Zeitstempel gespeichert. Die vorhandenen Debug-Linien bleiben dadurch sichtbar, während alte Vergleichstage nicht erneut zur Berechnung der Anbietergewichtung herangezogen werden. Direkt nach Reset starten alle aktiven Quellen weiterhin neutral gleichgewichtet.

### 1.9.20 – Forecast.Solar HTTPS-Abruf und Fehlerdiagnose
Forecast.Solar wird bevorzugt über cURL abgerufen. Dadurch werden HTTPS-, DNS-, Timeout- und Verbindungsfehler mit konkretem cURL-Fehlercode und Fehlertext sichtbar. Die Debug-HTML zeigt zusätzlich Abrufmethode, effektive URL, HTTP-Status, Antwortdauer und Response-Header. Falls cURL in der IP-Symcon-PHP-Umgebung nicht verfügbar ist, wird weiterhin der PHP-Stream verwendet; dessen tatsächliche Fehlermeldung aus `error_get_last()` wird nun ebenfalls protokolliert.

### 1.9.21 – Forecast.Solar Rate-Limit-Schutz
Forecast.Solar-Ergebnisse werden pro PV-Fläche mindestens 15 Minuten wiederverwendet; auch manuelle Gesamtaktualisierungen lösen innerhalb dieser Zeit keinen neuen Forecast.Solar-Request aus. Antwortet Forecast.Solar mit HTTP 429, wird `x-ratelimit-retry-at` gespeichert. Bis zu diesem Zeitpunkt werden keine weiteren Forecast.Solar-Anfragen gesendet. Stattdessen nutzt das Modul vorhandene Flächen-Caches. Nach Ablauf der Sperre darf die nächste reguläre Aktualisierung wieder anfragen.


## Open-Meteo Stundenintervall ab 1.9.80
Open-Meteo kennzeichnet `global_tilted_irradiance` mit dem Ende des Mess-/Prognoseintervalls: der Stundenwert ist der Mittelwert der **vorhergehenden Stunde**. SmartBatteryOptimizer zieht deshalb beim Einlesen eine Stunde vom Open-Meteo-Zeitstempel ab. Beispiel: der Open-Meteo-Wert `13:00` wird intern dem Intervall `12:00–13:00` zugeordnet.

Die Normalisierung erfolgt vor der weiteren Verarbeitung und gilt dadurch gleichermaßen für die Open-Meteo-Debuglinie, die kombinierte PV-Prognose, die Quellengewichtung und die PV-Kalibrierung. Beim Update von 1.9.79 wird die archivierte Prognose-Zeitreihe einmalig mit korrigierter Stundenlage neu aufgebaut; die real gemessenen Istwerte werden nicht zeitlich verschoben.

## pvnode-Flächen ab v1.9.85
Bei pvnode V2 fordert das Modul zusätzlich die Gruppe `strings` an. Sind in der pvnode-Site mehrere Solarflächen vorhanden und entspricht deren Anzahl eindeutig den aktiven PV-Flächen im SmartBatteryOptimizer, werden die pvnode-Flächen getrennt verarbeitet. Die Reihenfolge der pvnode-`string_index` wird der Reihenfolge der aktiven SBO-PV-Flächen zugeordnet. Dadurch stehen Haus und Nebengebäude getrennt für Anbieteranzeige, Prognosemix und Kalibrierung zur Verfügung. Bei nicht eindeutiger Anzahl bleibt nur die Standort-Gesamtprognose verfügbar; es wird keine künstliche Verteilung berechnet.


## Lernphase ab v1.9.86
Bereits ab dem ersten gültigen abgeschlossenen Stundenpaar wird der aktuell berechnete Faktor angezeigt. Er dient während der Lernphase nur zur Kontrolle. Auf die Prognose wird weiterhin Faktor 1,000 angewendet, bis der konfigurierte Lernzeitraum vollständig erreicht ist.


## pvnode string_id-Zuordnung ab v1.9.89
Jeder aktiven PV-Fläche kann die stabile pvnode-`string_id` zugeordnet werden. Das Modul gruppiert `strings[]` nach `string_id`, integriert die 15-Minuten-Leistungswerte zu kWh und verwendet diese Zeitreihe direkt für die jeweilige Fläche. Fehlt `values[].pv_power`, wird die Standort-Gesamtprognose aus der Summe aller gelieferten Strings aufgebaut. Ist noch keine `string_id` eingetragen, dient `string_index` nur als abwärtskompatibler Fallback.
## Darstellung vergangener Prognosestunden

Für vollständig vergangene Stunden werden die Prognosewerte gemeinsam eingefroren. Dadurch stammen die Debug-Linien der einzelnen Anbieter und der blaue Balken „PV-Prognose kombiniert“ aus demselben Prognosestand. Die aktuelle Stunde und zukünftige Stunden werden weiterhin bei neuen Prognoseabrufen aktualisiert.



### Provider-Cache
Open-Meteo und Forecast.Solar werden im Normalbetrieb je PV-Fläche maximal einmal pro Stunde extern abgefragt. pvnode nutzt weiterhin das konfigurierte Tageslimit (typisch ein Abruf pro Tag). Der Force-Refresh für Prognoseanbieter umgeht die PV-Provider-Caches bewusst.


### Forecast.Solar Plausibilitätsprüfung
Liefert Forecast.Solar für morgen praktisch 0 kWh, während mindestens eine andere aktive Prognosequelle gleichzeitig eine deutlich positive Prognose liefert, wird Forecast.Solar für diesen Prognosetag vorübergehend aus der Gewichtung genommen. Sobald wieder plausible Daten vorliegen, wird die Quelle automatisch wieder normal berücksichtigt.
