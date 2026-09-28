# Konfiguration – alle Einstellungen erklärt

Diese Seite beschreibt, **was in jedes Feld eingetragen werden soll und welchen Einfluss es auf die Berechnung hat**.

## Standort & PV-Prognose

### Breitengrad / Längengrad
Standort der PV-Anlage. Die Koordinaten werden für die Wetter- und Strahlungsprognose verwendet. Es sollen die Koordinaten der Anlage eingetragen werden, nicht die des Stromanbieters oder Netzbetreibers.

### Globaler PV-Korrekturfaktor
Korrigiert ausschließlich die **berechnete PV-Erzeugungsprognose der gesamten Anlage**. `1,00` verändert nichts; `0,95` reduziert die prognostizierte PV-Leistung/-Energie um 5 %; `1,05` erhöht sie um 5 %. Er verändert weder Börsenpreis noch Verbrauch noch Batterie-SoC. **Zum Start 1,00 verwenden.** Details: [[PV-Prognose-und-Korrekturfaktoren]].

### Systemwirkungsgrad
Bildet allgemeine Verluste zwischen theoretisch möglicher Solarleistung und real nutzbarer elektrischer AC-Leistung ab, z. B. Wechselrichter-, Kabel- und sonstige Systemverluste. `0,90` bedeutet, dass 90 % der theoretischen Leistung angesetzt werden. Nicht gleichzeitig ohne Grund Systemwirkungsgrad und globalen Faktor stark reduzieren.

### Lernzeitraum PV-Flächenfaktor
Zeitraum, aus dem Vergleichswerte zwischen prognostizierter und tatsächlicher PV-Leistung zur automatischen Flächenkalibrierung verwendet werden. Länger = stabiler, kürzer = reagiert schneller.

### Lernphase bei unbekannter Ausrichtung
Anzahl gültiger Lerntage, die bei einer Fläche ohne bekannte Ausrichtung gesammelt werden müssen, bevor automatische Batterieeinspeisung freigegeben werden darf. Empfehlung: 30 Tage.

### Kalibrierung erst ab erwarteter Leistung
Mindest-Prognoseleistung einer Fläche, ab der ein Soll/Ist-Vergleich zum Lernen verwendet werden darf. Verhindert unbrauchbare Faktoren bei Dämmerung und sehr kleiner Leistung.

### Minimaler Auto-Faktor / Maximaler Auto-Faktor
Sicherheitsgrenzen für den automatisch gelernten Flächenfaktor. Sie verhindern extreme Werte durch Messfehler, falsche Variablen oder einzelne unpassende Wetterprognosen. Es sind keine Sollwerte.

## PV-Flächen

Für jede unterschiedliche Ausrichtung/Neigung eine eigene Zeile anlegen, sofern sie separat beschrieben werden kann.

### Aktiv
Nur aktive Zeilen fließen in die PV-Prognose ein.

### Name
Freie Bezeichnung, z. B. `Süddach`, `Ost Halle`, `West Garage`.

### Leistung
Installierte Modulleistung **dieser Fläche** in kWp. Nicht die Gesamtleistung der Anlage eintragen, wenn mehrere Flächen vorhanden sind.

Beispiel: 20 kWp gesamt, davon 12 kWp Süd und 8 kWp West → zwei Zeilen mit 12 und 8 kWp.

### Ausrichtung bekannt
Aktivieren, wenn Azimut und Neigung bekannt sind. Deaktivieren, wenn diese Daten nicht bekannt sind. Bei unbekannter Ausrichtung bleibt die Einspeiseautomatik während der Lernphase gesperrt.

### Azimut
Ausrichtung der Modulfläche im Bereich **-180° bis +180°**. Die Eingabe entspricht direkt der verwendeten Prognose-Konvention:

- `0° = Süd`
- `-90° = Ost`
- `+90° = West`
- `-180°` bzw. `+180° = Nord`

Beispiele: Südost etwa `-45°`, Südwest etwa `+45°`. Bei bekannter Ausrichtung sollte der Wert möglichst genau eingetragen werden.

### Neigung
Winkel der Module gegenüber der Horizontalen: `0° = flach/waagrecht`, `90° = senkrecht`.

### Faktor
Manueller Korrekturfaktor **nur für diese PV-Fläche**. `1,00` = unverändert. `0,90` = diese Fläche 10 % niedriger prognostizieren. Sinnvoll z. B. bei bekannter dauerhafter Verschattung. Zum Start normalerweise `1,00`.

### Auto
Erlaubt dem Modul, aus den zugeordneten PV-String-/MPPT-Variablen einen automatischen Faktor für diese Fläche zu lernen.

### PV String 1 / 2 / 3
Normale IP-Symcon-Variablen mit der aktuellen Leistung in **Watt** der Strings bzw. MPPTs, die zu genau dieser Fläche gehören. Bis zu drei Variablen werden addiert. Nicht erforderlich, wenn keine automatische Flächenkalibrierung gewünscht ist. Bei unbekannter Ausrichtung ist mindestens eine passende Messvariable erforderlich.

## Batterie

### SoC Variable (%)
IP-Symcon-Variable mit aktuellem Batterieladezustand in Prozent.

### Speicherkapazität
Für die Optimierung anzusetzende Batteriekapazität in kWh. Bei einem 15-kWh-Speicher z. B. `15,0`.

### Mindest-SoC
Ladezustand, der durch gezielte Börseneinspeisung nicht unterschritten werden soll. Dieser Anteil bleibt als technische/gewünschte Reserve im Speicher.

### Max. Einspeise-/Entladeleistung
Maximale geplante Batterieentladeleistung in Watt. Muss zur zulässigen Leistung von Batterie und Wechselrichter passen.

### Einspeiseautomatik (Schalter in der Instanz)
IP-Symcon-Variable/Aktion, über die die externe Batterieeinspeisung freigegeben bzw. beendet wird. Vor Aktivierung der Automatik unbedingt manuell prüfen, welche Werte dein Batteriesystem erwartet.

### Sollleistung Entladung (optional)
Falls dein Batteriesystem zusätzlich einen Leistungssollwert akzeptiert, hier die entsprechende IP-Symcon-Variable wählen. Wenn nur EIN/AUS nötig ist, leer lassen.

### Sollleistung negativ schreiben
Aktivieren, wenn dein Batteriesystem Entladung mit negativem Vorzeichen erwartet, z. B. `-5000 W` statt `5000 W`.

## Eigenverbrauch lernen

### Hausverbrauch Leistung (W)
Normale IP-Symcon-Leistungsvariable des Hausverbrauchs in Watt. **Keine separate Archivvariable auswählen.** Das Modul liest die Archivwerte derselben Variablen-ID über das IP-Symcon-Archiv.

### PV-Istleistung (W) (optional)
Gesamtleistung der PV-Anlage in Watt. Damit kann das Modul erkennen, wann morgens wieder nennenswerte PV-Erzeugung beginnt. Ohne diese Variable wird die eingestellte Ersatz-Uhrzeit verwendet.

### Lernzeitraum
Anzahl vergangener Tage/Nächte, aus denen der typische Nachtverbrauch bestimmt wird.

### Mindestens gültige Nächte zum Lernen
Erst ab dieser Anzahl brauchbarer Nächte wird der gelernte Wert als ausreichend belastbar verwendet. Bis dahin greift der Ersatzwert bzw. ein bereits früher gelernter Wert.

### Ersatzwert Nachtverbrauch bei fehlenden Archivdaten
Reserve in kWh, die verwendet wird, wenn noch nicht genügend verwertbare Archivdaten vorhanden sind. Dieser Wert verhindert, dass die gesamte Optimierung wegen fehlender Historie ausfällt.

### Nacht-Auswertung beginnt
Uhrzeit, ab der der Verbrauch der Nacht zugerechnet wird, z. B. 18 Uhr.

### Morgenende ohne PV-Istvariable
Ersatz-Uhrzeit für das Ende der Nachtverbrauchsperiode, falls keine PV-Istleistungsvariable vorhanden ist.

### PV-Schwelle für Morgenende
Wenn eine PV-Istvariable vorhanden ist, gilt der Morgen ab Überschreiten dieser PV-Leistung als ausreichend gestartet. Beispiel 300 W: Sobald die PV-Erzeugung über 300 W liegt, endet die Nachtverbrauchsbetrachtung.

### Sicherheitsaufschlag Nachtverbrauch
Prozentuale zusätzliche Reserve auf den gelernten Nachtverbrauch. Beispiel: 4,0 kWh gelernt + 20 % = 4,8 kWh reserviert.

### Ausreißergrenze um Median
Filtert ungewöhnliche Nächte heraus, damit z. B. eine einmalige große Nachtlast den typischen Verbrauch nicht stark verfälscht. Der Median dient als robuste Vergleichsbasis.

## Börsenpreis & Optimierung

Die eigene HTMLBox `Börsenpreis Diagramm` zeigt die effektive Einspeisevergütung. Jeder Preiszeitraum wird als eigener Balken dargestellt. Negative Vergütungen liegen unter der Nulllinie. Für die Batterieeinspeisung ausgewählte Intervalle werden hervorgehoben. Weitere Details: [[Boersenpreise-und-Diagramm]].

### Marktdatenquelle
Standard ist **EPEX SPOT AT (smartENERGY)**. Das Modul ruft die echten österreichischen EPEX-SPOT-AT-Day-Ahead-Viertelstundenpreise über `https://apis.smartenergy.at/market/v1/price` ab. Die API liefert 15-Minuten-Werte in ct/kWh; laut smartENERGY inklusive 20 % USt. und ohne Grund-/Abwicklungsgebühr. Preise des Folgetags werden dort ab etwa 17:00 Uhr bereitgestellt. Alternativ kann eine eigene JSON-Variable verwendet werden.

### Preisquelle / Tarif

Es gibt nur ein Auswahlfeld:

- **EPEX SPOT AT 60 min:** smartENERGY liefert die österreichischen EPEX-15-Minuten-Rohwerte. Das Modul bildet daraus je voller Stunde den arithmetischen Mittelwert und verwendet diesen EPEX-Stundenpreis 1:1.
- **aWATTar SUNNY Spot 60min:** verwendet denselben EPEX-Stundenpreis und berechnet `EPEX - 19 % × |EPEX|`.
- **Eigene JSON-Quelle:** übernimmt die in der ausgewählten JSON-Variable gelieferten `priceCt`-Werte direkt.
- **Benutzerdefiniert (Faktoren unten):** verwendet den EPEX-60-Minuten-Preis und wendet den Faktor für positive bzw. negative Preise sowie den festen Auf-/Abschlag an.

Die Felder **Faktor bei positivem Marktpreis**, **Faktor bei negativem Marktpreis** und **fixer Auf-/Abschlag** wirken ausschließlich bei „Benutzerdefiniert“. Die JSON-Preisvariable wird ausschließlich bei „Eigene JSON-Quelle“ verwendet.


### Mindestpreis Einspeisung
Zentrale Preisuntergrenze für **jede Netzeinspeisung**. Liegt der aktuell gültige berechnete Einspeisetarif unter diesem Wert, wird keine Einspeisung freigegeben. Das gilt sowohl für die Preis-Einspeiseautomatik als auch für PV-Speicherfreihaltung bzw. PV-Abregelungsschutz. Preisperioden unterhalb der Grenze werden bereits bei der Vorausplanung ausgeschlossen. Bei `0,00 ct/kWh` ist ein Tarif von exakt `0,00` noch erlaubt; gesperrt wird erst bei Werten `< 0,00`.

### Variable Einspeisefaktor (%)
Optionale numerische IP-Symcon-Variable, die den maximal zulässigen Einspeiseanteil der PV-Anlage in Prozent steuert. Beispiel: `43 %` bei einer 23-kW-Anlage. Vor einer Preissperre merkt sich SmartBatteryOptimizer den aktuellen Wert, setzt die Variable während der Sperre auf `0 %` und stellt den gemerkten Wert nach Ende der Sperre wieder her. Änderungen des Einspeisefaktors außerhalb einer Preissperre werden als neuer Rückstellwert übernommen.

Ab Version 1.9.77 sperrt ein Wert von `0 %` gleichzeitig die PV-Autokalibrierung. Dadurch werden absichtlich begrenzte PV-Istwerte nicht als Prognosefehler gelernt.

### PV-Kalibrierdaten Zeitraum bereinigen
Ab Version 1.9.78 gibt es keine dauerhaft sichtbaren Felder fuer Datum/Von/Bis mehr. **PV-Kalibrierdaten loeschen ...** oeffnet einen Dialog, in dem Datum sowie Von- und Bis-Zeit direkt fuer den jeweiligen Loeschvorgang gewaehlt werden. Datum ist auf heute, Von auf 00:00 und Bis auf die aktuelle Uhrzeit vorbelegt. Erst **Loeschen** entfernt die ueberlappenden Kalibrierintervalle; danach werden die Auto-Faktoren sofort aus den verbleibenden Daten neu berechnet.

## Automatik

### Einspeiseautomatik
Master-Schalter für echte Batterie-Steuerbefehle. Prognose und Plan können auch bei deaktivierter Automatik berechnet werden. **Zum Einrichten zunächst deaktiviert lassen.**

### Daten/Plan aktualisieren alle
Zeitabstand, in dem Prognose, Preise, Reserven und Einspeiseplan neu bewertet werden. Kürzere Intervalle reagieren schneller, erzeugen aber mehr Abrufe und Berechnungen.

## Schaltflächen

### Jetzt Prognose & Plan berechnen
Startet sofort einen vollständigen Abruf und eine Neuberechnung.

### Nur Nachtverbrauch neu lernen
Berechnet den erwarteten Nachtverbrauch erneut aus vorhandenen Archivdaten, ohne dass dies als vollständiger manueller Planlauf gedacht ist.

### Einspeisung sofort stoppen
Beendet die vom Modul gesteuerte Einspeisung unmittelbar. Diese Funktion ist als manuelle Sicherheits-/Stop-Funktion vorgesehen.


## Lernendes Verbrauchsprofil

Die bereits konfigurierte **Hausverbrauch Leistung (W)** wird nicht nur für den Nachtverbrauch verwendet, sondern kann zusätzlich als Stundenprofil gelernt werden.

**Verbraucherlasten als Stundenprofil aus dem Archiv lernen** aktiviert diese Funktion. Das Modul wertet die letzten konfigurierten Lerntage aus und bildet für jede Stunde des Tages einen typischen Energieverbrauch. Neuere Tage werden höher gewichtet. Außerdem werden Werktage und Wochenenden beim Prognosetag berücksichtigt.

**Ersatzwert Tagesverbrauch** wird nur verwendet, solange nicht genügend verwertbare Archivtage vorhanden sind.

**Sicherheitsaufschlag auf gelernte Verbrauchsprognose** erhöht die prognostizierte Last. Bei 10 % werden aus beispielsweise 12,0 kWh gelerntem Tagesverbrauch 13,2 kWh Planungswert.

**Ziel-SoC nach dem nächsten PV-Tag** bestimmt, welchen Ladezustand der Speicher nach dem kommenden Solar-Tag erreichen können soll. Bei 100 % gibt das Modul nur so viel Energie zur Einspeisung frei, dass die erwartete PV-Erzeugung nach Abzug des zeitgleichen Eigenverbrauchs den Speicher voraussichtlich wieder vollständig laden kann.


### Lernzeitraum PV-Auto-Faktor

Legt fest, aus wie vielen zurückliegenden Tagen der automatische PV-Korrekturfaktor berechnet wird. Standard sind **30 Tage**. Ein größerer Wert glättet wechselnde Wetter- und Messbedingungen stärker; ein kleinerer Wert reagiert schneller auf Änderungen der Anlage. Der Zeitraum kann zwischen 1 und 90 Tagen eingestellt werden.

### Mindestens gültige Tage für Tagesverbrauchsprofil

Standardwert: **3 Tage**. Sobald mindestens drei verwertbare vollständige Archivtage vorhanden sind, verwendet das Modul das gelernte Tages-/Stundenverbrauchsprofil anstelle des Ersatzwerts. Der Wert ist separat einstellbar und funktioniert analog zur Mindestanzahl gültiger Nächte für die Nachtverbrauchsberechnung.


## Preisportal und Vorschauhorizont

Es gibt nur noch das Auswahlfeld **Preisquelle / Tarif**. Zur Auswahl stehen **EPEX SPOT AT 60 min**, **aWATTar SUNNY Spot 60min**, **Eigene JSON-Quelle** und **Benutzerdefiniert (Faktoren unten)**. Weitere Portale oder Tarifmodelle können später als zusätzliche Auswahl ergänzt werden.

Die Einstellung **Preisvorschau / Diagramm (Stunden)** legt den sichtbaren Horizont fest. Sie ist von **24 bis 72 Stunden** einstellbar. Bei EPEX werden ausschließlich tatsächlich veröffentlichte Day-Ahead-Werte angezeigt; noch nicht veröffentlichte Stunden bleiben leer und werden bei einem späteren Abruf ergänzt. Die von smartENERGY gelieferten 15-Minuten-Rohwerte werden bereits vor der Tarifberechnung zu arithmetischen 60-Minuten-Mittelwerten zusammengefasst.


## Debug-Modus (ab 1.5.7)
Über `Debug-Ausgaben aktivieren` kann eine ausführliche Diagnose zugeschaltet werden. Protokolliert werden unter anderem Aktualisierungsläufe, Prognosequellen und empfangene Datenmengen, PV-Quellengewichtung inklusive Anzahl historischer Vergleichswerte und MAE, PV-/Verbrauchslernen, Preisabruf, Einspeiseplanung, Steuerentscheidung und AlphaESS-Befehle. Zugangsschlüssel werden nicht ins Debug geschrieben.

Bei aktivem Debug enthält das PV-Prognosediagramm zusätzlich je aktive Quelle eine separat über die Legende einblendbare Prognoseserie. Die Anbieterreihen sind standardmäßig ausgeblendet, damit die bisherige kombinierte Prognose übersichtlich bleibt. Beim Namen jeder Anbieterreihe wird die aktuell gelernte Gewichtung in Prozent angezeigt. Vergangene Stundenwerte stammen weiterhin aus den eingefrorenen Quellprognosen und werden nicht nachträglich geändert.

## Debug-Modus
Wird der Debug-Modus aktiviert oder deaktiviert und die Konfiguration mit **Übernehmen** gespeichert, führt das Modul sofort eine vollständige Neuberechnung aus. Alle HTMLBoxen und Grafiken werden dabei neu erzeugt. Die zusätzlichen Prognosereihen der einzelnen Anbieter werden deshalb ohne Wartezeit ein- bzw. ausgeblendet.

### Debug-Modus: asynchroner Neuaufbau
Beim Ändern des Debug-Hakens startet `ApplyChanges()` nur einen kurzen One-Shot-Timer. Dadurch wartet die Konfiguration nicht auf Open-Meteo, Forecast.Solar, pvnode oder andere externe Abfragen. Die vorhandenen HTML-Ausgaben werden im Timer-Lauf zuerst sofort neu gerendert; anschließend erfolgt die vollständige Aktualisierung.

Alle aktivierten Prognoseanbieter bleiben im Debug-PV-Diagramm einzeln anwählbar. Ein temporär fehlgeschlagener Abruf entfernt die Quelle nicht aus der Legende. Angezeigt wird ihre zuletzt gelernte Gewichtung.

## Tag/Nacht automatisch bestimmen
Bei aktiviertem **Tag/Nacht automatisch bestimmen** werden Sonnenaufgang und Sonnenuntergang aus zwei ausgewählten IP-Symcon-Variablen gelesen.

Standard:
- Nachtbeginn = Sonnenuntergang minus 60 Minuten
- Nachtende = Sonnenaufgang plus 60 Minuten

Beide Abstände sind von 0 bis 360 Minuten einstellbar. Beispiel: Sonnenuntergang 19:30 und Sonnenaufgang 06:15 ergeben mit den Standardwerten 18:30 bis 07:15.

Im Automatikmodus verschwinden die manuellen Felder aus der Konfiguration. Wird die Automatik abgeschaltet, erscheinen stattdessen **Nacht beginnt manuell** und **Nacht endet manuell**. Für historische Lernwerte versucht das Modul, die archivierten Sonnenvariablen zu verwenden.

### Datenexport
Über **Gespeicherte Modul-Daten als JSON exportieren** werden alle internen Lern-, Kalibrierungs-, Prognose-, Cache-, Preis-, Plan- und Statusattribute sowie die aktuellen Modulvariablen in eine JSON-Datei geschrieben. Die Datei liegt unter `user/SmartBatteryOptimizer/` im IP-Symcon-Kernelverzeichnis. API-Schlüssel werden nicht exportiert. Historische Rohwerte der referenzierten IP-Symcon-Variablen bleiben im normalen IP-Symcon-Archiv und werden nicht dupliziert.


## Archiv-Datenspeicher ab 1.9.79
Für PV-Kalibrierung und Einspeise-Statistik ist keine externe Datei mehr erforderlich. Das Modul erzeugt automatisch archivierte Hilfsvariablen unterhalb der Instanz und aktiviert deren Logging im vorhandenen IP-Symcon Archive Control. Die Hilfsvariablen sind im Objektbaum ausgeblendet; der Status **Archiv-Datenspeicher** bleibt sichtbar. Beim Update werden vorhandene JSON-Lerndaten einmalig automatisch übernommen.


## Darstellung auf Windows, iPhone und iPad ab 1.9.80
Die HTML- und Highcharts-Ausgaben verwenden einen gemeinsamen Schrift-Fallback. Windows nutzt bevorzugt Tahoma. Ist Tahoma auf einem Gerät nicht vorhanden – insbesondere auf iPhone/iPad – verwendet die Oberfläche automatisch Arial bzw. die native Apple-Systemschrift. Es ist keine zusätzliche Schriftinstallation erforderlich.
