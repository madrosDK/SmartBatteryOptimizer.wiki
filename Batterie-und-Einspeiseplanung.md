# Batterie und Einspeiseplanung


## Einheitliche Verbrauchsbasis ab 1.10.61

Nachtreserve, Verbrauch während der PV-Zeit und übriger Tagesverbrauch werden ausschließlich aus dem gelernten stündlichen Lastprofil berechnet. Das Nachtfenster bestimmt nur noch, welche Stundenanteile zur Nachtreserve gehören. Einen separaten Nachtverbrauch-Lernwert gibt es in der Planung nicht mehr. Der Sicherheitsaufschlag auf die Verbrauchsprognose wird einmal auf das gemeinsame Stundenprofil angewendet; ein zusätzlicher Nacht-Sicherheitsaufschlag entfällt.

## Grundidee

Das Modul soll nicht einfach beim höchsten Preis den gesamten Speicher entladen. Zuerst wird Energie für Mindest-SoC, erwarteten Nachtverbrauch und Sicherheitsreserven zurückgehalten. Nur die darüber hinaus verfügbare Energie wird auf attraktive Preisfenster verteilt.

## Speicherkapazität

Nutzbare bzw. für die Berechnung anzusetzende Gesamtkapazität des Batteriespeichers in kWh.

## SoC Variable

Normale IP-Symcon-Variable mit dem aktuellen Ladezustand des Speichers in Prozent, z. B. 73,5 %.

## Mindest-SoC

Unter diesen Ladezustand soll die Optimierung den Speicher nicht gezielt entladen.

## Max. Einspeise-/Entladeleistung

Maximale Leistung in Watt, mit der das Modul eine geplante Batterieentladung ansetzen darf. Dieser Wert sollte die zulässige Dauerleistung des Speichers/Wechselrichters nicht überschreiten.

## Nachtverbrauch

Aus den Archivdaten der normalen IP-Symcon-Hausverbrauchsvariable wird geschätzt, wie viel Energie bis zum nächsten ausreichenden PV-Ertrag benötigt wird. Diese Energie wird vor der Börseneinspeisung reserviert.

## Sicherheitsaufschlag Nachtverbrauch

Erhöht die gelernte Nachtverbrauchsreserve.

Beispiel: gelernter Nachtverbrauch 4,0 kWh und Sicherheitsaufschlag 20 % ergibt 4,8 kWh Reserve.

## PV-Prognose morgen

Eine gute PV-Prognose erlaubt eher, am Vorabend mehr Batterieenergie zu verkaufen, weil der Speicher am Folgetag voraussichtlich wieder geladen werden kann. Eine schlechte Prognose führt zu mehr Reserve oder – je nach Einstellung – zu einer vollständigen Einspeisesperre.

## Mindest-Einspeisepreis

Unterhalb dieses effektiven Preises wird kein Einspeisefenster gewählt, selbst wenn es zu den teuersten Stunden des Tages gehört.


## PV-Abregelung vermeiden

Ab Version 1.2.7 plant SmartBatteryOptimizer zusätzlich Speicherfreihaltung ein. Ziel ist, vor einer starken PV-Phase genügend freie Batteriekapazität bereitzustellen, damit die Batterie nicht frühzeitig voll wird und PV-Leistung unnötig abgeregelt werden muss. Die benötigte Energiemenge wird aus aktuellem SoC, erwartetem Nachtverbrauch, Batteriekapazität, PV-Prognose, dem Ziel-SoC und dem konfigurierten PV-Speicheranteil ermittelt.

Normale Einspeisefenster werden weiterhin nach dem höchsten Einspeisetarif gewählt. Reichen diese Fenster nicht aus, um den berechneten Speicherplatz zu schaffen, wählt das Modul zusätzliche Intervalle nach Preisreihenfolge. Dafür gilt der separate Wert **Mindestpreis bei notwendiger Speicherfreihaltung**. Ein sehr niedriger Wert bedeutet, dass die Vermeidung der PV-Abregelung Vorrang erhält. Im Diagramm sind solche Intervalle gelb markiert; grün kennzeichnet normale Preisoptimierung.

## AlphaESS über Modbus Dispatch

Für AlphaESS kann unter **Batteriesteuerung** die Option **AlphaESS Dispatch über Modbus-Variablen** gewählt werden. Im vorhandenen IP-Symcon-Modbus-TCP-Modul sind folgende schreibbare Adressen anzulegen:

| Funktion | Adresse | Datentyp | Schreiben |
|---|---:|---|---|
| Dispatch Start | 2176 | UINT16 | FC06 |
| Dispatch Active Power | 2177 | INT32 | FC16 |
| Dispatch Mode | 2181 | UINT16 | FC06 |
| Dispatch SoC | 2182 | UINT16 | FC06 |
| Dispatch Time | 2183 | UINT32 | FC16 |

Zum Entladen schreibt das Modul `32000 + gewünschte Leistung in W` in Active Power, verwendet Dispatch Mode 2 und setzt den Ziel-SoC auf den konfigurierten Mindest-SoC. Dispatch Time wird auf die verbleibende Dauer des aktuellen Einspeisefensters gesetzt. Zum Beenden wird Dispatch Start auf 0 gesetzt.


## 15-Minuten-Planungsraster

Seit Version 1.2.7 wird die Batterie in Viertelstunden geplant. Ein Stundenpreis wird in vier identische 15-Minuten-Intervalle zerlegt. Sind echte 15-Minuten-Preise vorhanden, bleiben diese Intervalle unverändert. Die Energiemenge je Intervall wird aus der verbleibenden Intervallzeit und der maximalen Entladeleistung berechnet. Dadurch kann die Batterie gezielter nur in den benötigten Viertelstunden entladen werden.


## Änderungen v1.3.1
- Preisdiagramm als reine Stunden-Balkengrafik; die Stundenwerte werden als Mittel aus den echten 15-Minuten-Werten berechnet. Die Optimierung bleibt 15-minütig.
- Bei fehlendem oder fehlerhaftem Highcharts wird automatisch die Fallback-Grafik eingeblendet.
- Die Auswahl der Einspeisestunden und Preisfenster wird im Börsenpreis-Highchart dargestellt; eine zusätzliche Einspeiseplan-HTML-Tabelle wird nicht mehr erzeugt.


## Eigenverbrauch und Ziel-SoC

Ab Version 1.4.0 wird die Speicherreserve nicht mehr nur aus dem Nachtverbrauch und der PV-Gesamtprognose bestimmt. Das gelernte Stundenprofil des Hausverbrauchs wird mit der stündlichen PV-Prognose verrechnet.

Für jede PV-Stunde gilt vereinfacht:

`nutzbarer PV-Überschuss = max(0, PV-Erzeugung - erwarteter Hausverbrauch)`

Aus der Summe dieser Überschüsse wird berechnet, wie weit der Speicher am Morgen entladen sein darf, damit der konfigurierte Ziel-SoC am Ende des nächsten PV-Tages voraussichtlich wieder erreicht wird.

Dadurch wird bei einer hohen PV-Prognose nicht mehr automatisch angenommen, dass die gesamte erzeugte Energie zum Batterieladen zur Verfügung steht. Laufende Verbraucher werden zuerst berücksichtigt.

## Verbrauchsaufteilung für morgen
Ab Version 1.6.2 ist die 24-Stunden-Gesamtverbrauchsprognose die feste Obergrenze. Sie wird überschneidungsfrei in Nachtverbrauch, Verbrauch während prognostizierter PV-Zeit und übrigen Tagverbrauch zerlegt. Die drei Werte ergeben zusammen exakt die Gesamtverbrauchsprognose.

## Netzlimit-Schutz
Bei aktivierter PV-Abregelungsvermeidung prüft der Optimierer zusätzlich die Leistung. Aus prognostizierter PV-Leistung und gelerntem Hausverbrauch wird die mögliche Netzeinspeisung je 15-Minuten-Planungsslot berechnet. Überschreitet sie das eingestellte Netzlimit abzüglich Sicherheitsabstand, wird vor dem ersten kritischen Zeitraum Speicherplatz freigeplant.

Die maximale Batterieladeleistung begrenzt, wie viel Überschuss die Batterie in einem kritischen Slot aufnehmen kann. Ist selbst bei leerem Speicher die notwendige Aufnahmeleistung größer, wird die verbleibende Energie als unvermeidbare Abregelung ausgewiesen.

### 1.9.4 – Lastprofil und Rest-SoC
Eigenes Highcharts-Diagramm für das gelernte 24-Stunden-Lastprofil mit Ist-Verbrauch und Navigation über die letzten sieben Tage. Zusätzlich kann ein gewünschter Rest-SoC nach der Nacht-Einspeisung eingestellt werden (Standard 30 %). Kann die korrigierte PV-Prognose den erwarteten Tagesverbrauch decken, darf bis zu diesem Ziel entladen werden; bei zu wenig PV wird automatisch mehr Energie reserviert. Der Minimum-SoC bleibt absolute Untergrenze.

### 1.9.5 – Mindest-SoC als Laufzeitvariable
Der zusätzliche 30-%-Rest-SoC aus 1.9.4 wurde wieder entfernt. Für die Einspeiseplanung gilt ausschließlich der konfigurierte Mindest-SoC als absolute Untergrenze. Der Mindest-SoC steht zusätzlich als beschreibbare IP-Symcon-Variable `Mindest-SoC` zur Verfügung und kann damit direkt im Frontend bzw. per Skript geändert werden. Die Laufzeitvariable wird in Planung, Steuerung, Testentladung und AlphaESS-Dispatch verwendet.

### 1.9.7 – Manuelle Aktionen und direkte Rückmeldung
Alle Konfigurations-Buttons schreiben jetzt sofort den Status der manuellen Aktion in die Variable `Letzte manuelle Aktion` und geben nach Abschluss eine sichtbare Rückmeldung im Konfigurationsformular aus. Nachtverbrauch und Verbrauchsprofil aktualisieren anschließend unmittelbar die abhängigen Anzeigen und den Plan. Das Zurücksetzen der PV-Kalibrierung löscht die Auto-Faktoren und berechnet PV-Prognose, Highcharts, Diagnose und Einspeiseplan sofort neu; ein Warten auf den nächsten 1-Minuten-Steuerlauf ist nicht mehr nötig. Für den manuellen Stopp gibt es einen eigenen Button-Handler, damit interne Stop-Aufrufe keine Formularausgabe erzeugen.

### 1.9.12 – Lastprofil: keine Ist-Werte aus der Zukunft
Im Verbrauchs-/Lastprofil-Diagramm werden für den heutigen Tag Ist-Balken nur noch für bereits begonnene Stunden erzeugt. Zukünftige Stunden erhalten `null` und werden von Highcharts nicht gezeichnet. Die angezeigte Ist-Tagessumme summiert ebenfalls nur die bis jetzt dargestellten Ist-Stunden. Historische Tage bleiben vollständig.

### 1.9.13 – Vollständige Aktualisierung bei Modulupdate und per Button
Bei einem echten Versionswechsel des Moduls wird nach `ApplyChanges()` automatisch ein einmaliger Vollrefresh gestartet. Dieser lernt Nachtverbrauch und Verbrauchsprofil erneut aus den vorhandenen Archivdaten (ohne Kalibrierwerte zurückzusetzen), ruft die aktuellen Prognose-/Preisquellen ab, berechnet Planung und Statuswerte neu und rendert sämtliche abhängigen HTMLBoxen/Diagramme neu. Ein normales erneutes `Übernehmen` innerhalb derselben Version löst keinen zusätzlichen automatischen Vollrefresh aus.

Im Konfigurationsformular gibt es zusätzlich den Button `ALLES AKTUALISIEREN`. Er startet denselben vollständigen Ablauf jederzeit manuell und läuft über einen Worker-Timer, damit der Button nicht auf externe Provider warten muss. Der Fortschritt und der Abschluss werden in `Letzte manuelle Aktion` angezeigt.

### 1.9.14 – Aktualisieren ohne erneutes Archiv-Lernen
Der automatische Lauf nach einem Modulupdate und der Button `ALLES AKTUALISIEREN` lernen Nachtverbrauch und Verbrauchsprofil nicht mehr neu aus dem Archiv. Die bereits gespeicherten Lernwerte bleiben unverändert. Aktualisiert werden die aktuellen externen Daten/Preise, die daraus abhängige aktuelle Planung sowie alle Werte, HTMLBoxen und Highcharts-Anzeigen. Die separaten Funktionen `Nur Nachtverbrauch neu lernen` und `Lastprofil neu berechnen (inkl. Archiv)` bleiben die manuellen Funktionen, die diese Lernwerte gezielt neu aus dem Archiv bestimmen.

### 1.9.17 – Reale Netzeinspeisemenge steuert die Batterieeinspeisung
Die Preis-Einspeiseautomatik beendet einen geplanten Verkauf nicht mehr ausschließlich anhand `MaxDischargePowerW × Zeit`. Die im Plan vorgesehene Energie wird als Zielmenge gespeichert und während der Ausführung aus der bereits vorhandenen Variable `PVCalibrationFeedInVariable` gemessen. Bei einer typischen Netzbezug-Variable mit negativer Einspeisung muss `PVCalibrationFeedInInvert` aktiviert sein. Hausverbrauch wird dadurch automatisch berücksichtigt: 20 kW Batterieentladung bei 3 kW Hausverbrauch ergeben nur etwa 17 kW gemessene Netzeinspeisung. Die Automatik läuft weiter, bis die geplante Netzenergie erreicht ist, Mindest-SoC oder Nachtende greifen. Der AlphaESS-Time-Wert dient währenddessen nur als 120-s-Watchdog und wird vom 1-Minuten-Control erneuert.

Außerdem prüft `Control()` geplante Preisslots jetzt vor der zusätzlichen aktuellen Tag/Nacht-Verzweigung. Der Einspeiseplan ist bereits mit denselben Nachtgrenzen erstellt; dadurch kann ein gültiger geplanter Slot am Startzeitpunkt nicht mehr durch eine zweite Tagesprüfung blockiert werden. Neue Variablen zeigen Ziel- und tatsächlich gemessene Einspeisemenge des laufenden Vorgangs.


## Einspeiseplanung mit Lastprofil (v1.10.34)

Für die nächtliche Preis-Einspeisung sind zwei Leistungsgrenzen getrennt zu betrachten:

- **Maximale Netzeinspeisung** = gewünschtes Netz-Ziel.
- **Max. Einspeise-/Entladeleistung** = physische Obergrenze des Batterie-/Wechselrichtersystems.

Der tatsächliche Dispatch wird auf `min(Netz-Ziel, WR-Maximum)` begrenzt. Der erwartete Eigenverbrauch wird **nicht** auf den Dispatch aufgeschlagen.

Für die Planmenge und Laufzeit gilt dagegen: Solange `Netz-Ziel + erwarteter Eigenverbrauch <= WR-Maximum`, wird mit dem vollen Netz-Ziel gerechnet. Erst wenn die Summe die WR-Maximalleistung überschreitet, wird die rechnerisch erreichbare Netzeinspeisung auf `WR-Maximum - erwarteter Eigenverbrauch` reduziert.

Beispiele bei 20 kW WR-Maximum:
- 10 kW Netz-Ziel + 5 kW erwartete Last => Dispatch 10 kW, rechnerische Netzeinspeisung 10 kW.
- 20 kW Netz-Ziel + 5 kW erwartete Last => Dispatch 20 kW, rechnerische Netzeinspeisung 15 kW.
- 18 kW Netz-Ziel + 5 kW erwartete Last => Dispatch 18 kW, rechnerische Netzeinspeisung 15 kW.

Der **Sicherheitsabstand zur Einspeisegrenze** wird bei der Preis-Einspeisung nicht abgezogen. Er gehört weiterhin ausschließlich zum separaten PV-/Netzlimit-Schutz.

Während einer aktiven Einspeisung bleibt die tatsächlich am Netzanschluss gemessene exportierte Energie maßgeblich. Alle 5 Minuten wird die Restlaufzeit aus der fehlenden Zielenergie und der aktuell rechnerisch erreichbaren Netzeinspeisung neu bestimmt.

## Einspeise-Statistik

Die Einspeise-Statistik erfasst ausschließlich Einspeisungen, die durch ein Preis-Einspeisefenster der **Einspeiseautomatik** gestartet wurden. Entladungen zur PV-Speicherfreihaltung bzw. zum PV-Abregelungsschutz werden nicht in dieser Statistik gezählt.

Für jedes abgeschlossene Preis-Einspeisefenster wird die tatsächlich über die konfigurierte Netzbezugs-/Netzeinspeisungsvariable gemessene Einspeiseenergie gespeichert. Zusätzlich werden Zeitraum, Zielenergie, Tarif und der daraus berechnete Erlös festgehalten.

Die Anzeige ist ein reines Highcharts-Diagramm ohne zusätzliche Statistik-Tabelle. Ab Version 1.9.75 wird monatsweise nach Kalendertagen dargestellt: Der blaue Balken zeigt die tatsächlich gemessene Einspeiseenergie des jeweiligen Tages in kWh, der gelbe transparente Balken den damit erzielten Erlös in Euro. Der Erlös besitzt eine eigene €-Achse. Mehrere Preis-Einspeisefenster eines Tages werden zu einem Tageswert zusammengefasst. Der Tooltip zeigt Datum, Ist-Einspeisung, Erlös, energiegewichteten Durchschnittstarif, Anzahl der Einspeisefenster und – sofern vorhanden – die geplante Energiemenge. Mit den Pfeilen wird monatsweise geblättert; `Heute` springt zum aktuellen Monat. Unter dem Diagramm stehen kompakt die Summen für den ausgewählten Monat, das ausgewählte Jahr und Gesamt. PV-Abregelungsschutz bzw. Speicherfreihaltung wird weder in den Balken noch in den Summen berücksichtigt.

### 1.9.74 – Highcharts-Initialisierung Einspeise-Statistik

Die Einspeise-Statistik verwendet denselben robusten Initialisierungsweg wie die bestehenden PV- und Lastprofil-Diagramme. Bei einem noch nicht vollständig aufgebauten HTMLBox-DOM wird die Initialisierung kurz verzögert erneut versucht. Laufzeitfehler werden sichtbar im Diagrammbereich ausgegeben.


### 1.9.75 – Monatsansicht der Einspeise-Statistik

Die Einspeise-Statistik zeigt jetzt die Tage des ausgewählten Monats. Blau = tatsächlich eingespeiste Energie der Einspeiseautomatik in kWh, transparentes Gelb = tatsächlich erzielter Erlös in Euro. Die Monatsnavigation entspricht den übrigen Diagrammen: linker Pfeil, Monatsbezeichnung, rechter Pfeil und `Heute`. Der aktuelle Monat wird mit `– Heute` gekennzeichnet. Die bestehende Historie wird weiterverwendet und lediglich tagesweise aggregiert.


### 1.9.76 – Zentrale Einspeisepreis-Sperre und Einspeisefaktor

Die bisherige Laufzeitvariable `Mindestpreis notwendige Speicherfreihaltung` heißt jetzt **Mindestpreis Einspeisung** und ist die zentrale Preisuntergrenze für jede Netzeinspeisung. Preis-Einspeiseautomatik und PV-Abregelungsschutz dürfen bei einem Tarif unterhalb dieser Grenze nicht einspeisen; entsprechende Preisfenster werden bereits im Vorausplan ausgeschlossen.

Neu kann in der Konfiguration eine **Variable Einspeisefaktor (%)** gewählt werden. Bei Beginn einer Preissperre wird ihr aktueller Wert gespeichert und die Variable auf `0 %` gesetzt. Nach Ende der Sperre wird der gespeicherte Wert wiederhergestellt. Außerhalb einer Sperre werden manuelle Änderungen als neuer Rückstellwert übernommen.

In der Einspeise-Statistik liegt der transparente gelbe Erlös-Balken jetzt vor dem blauen Energie-Balken. Beim Überfahren einer Serie wird die jeweils andere Serie abgeblendet; beim Verlassen werden beide wieder normal dargestellt.

## Verbindlicher Einspeiseplan ab 1.9.81

Sobald ein zukünftiges Einspeisefenster geplant und angezeigt wurde, bleibt dieses Fenster bis zur Ausführung verbindlich. Normale spätere Prognose- oder Plan-Neuberechnungen dürfen es nicht mehr entfernen oder verschieben.

Für jedes Einspeisefenster wird der bei der Planung erwartete Batterie-SoC am Start gespeichert. Beim tatsächlichen Start gilt:

- Ist-SoC bis 5 Prozentpunkte unter Erwartung: geplante Einspeisemenge unverändert ausführen.
- Ist-SoC mehr als 5 Prozentpunkte unter Erwartung: Einspeisung trotzdem starten, Zielenergie entsprechend der fehlenden Batterieenergie reduzieren.
- Ist-SoC höher als erwartet: keine automatische Vergrößerung der geplanten Einspeisemenge.

Beispiel: Erwartet sind 80 % SoC. Bei 75 % oder mehr wird unverändert ausgeführt. Bei 70 % wird die Zielenergie reduziert. Mindest-SoC, Mindestpreis-Sperre und technische Schutzfunktionen haben weiterhin Vorrang.
