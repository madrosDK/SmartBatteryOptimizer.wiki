
## Verbrauchslernen ab Version 1.10.61

Für Verbrauchsprognose und Batterieplanung wird nur noch das gelernte stündliche Lastprofil verwendet. Die früheren Einstellungen **Mindestens gültige Nächte**, **Ersatzwert Nachtverbrauch** und **Sicherheitsaufschlag Nachtverbrauch** sowie der Button **Nur Nachtverbrauch neu lernen** entfallen. Nachtbeginn und Nachtende bleiben konfigurierbar, weil daraus die Nachtreserve zeitanteilig aus dem Lastprofil berechnet wird.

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
Physische Obergrenze der Batterie-/Wechselrichter-Entladeleistung in Watt. Dieser Wert begrenzt den tatsächlichen Dispatch und muss zur zulässigen Dauerleistung von Batterie und Wechselrichter passen.

### Maximale Netzeinspeisung
Gewünschtes Netz-Ziel für die Preis-Einspeiseautomatik und zugleich Grenzwert des PV-/Netzlimit-Schutzes. Ab v1.10.64 wird dieser Wert direkt und ausschließlich aus der Instanzkonfiguration verwendet; die frühere zusätzliche Laufzeitvariable wurde entfernt. Der separate Sicherheitsabstand wird nur beim PV-/Netzlimit-Schutz berücksichtigt.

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

Die bereits konfigurierte **Hausverbrauch Leistung (W)** wird nicht nur für den Nachtverbrauch verwendet, sondern zusätzlich als stündliches Lastprofil gelernt.

**Verbraucherlasten als Stundenprofil aus dem Archiv lernen** aktiviert diese Funktion.

Ab Version **1.10.43** führt das Modul **für jeden Wochentag ein eigenes 24-Stunden-Profil**. Zusätzlich existieren saisonale Stützprofile für Winter, Frühling, Sommer und Herbst. Die Prognose wird zwischen den benachbarten Jahreszeiten weich interpoliert; dadurch entstehen keine harten Sprünge an Saisonwechseln. Neuere Archivtage erhalten eine höhere Gewichtung als sehr alte Werte.

### Autoladungen / Sonderlasten

Das Fahrzeug wird anhand eines deutlichen Leistungsanstiegs gegenüber der unmittelbar vorherigen Grundlast erkannt. Für die Archivsuche werden die Rohwerte der Hausverbrauchsvariable direkt in kleinen Zeitblöcken ausgewertet. Eine erkannte Ladephase wird nur übernommen, wenn sie mindestens die konfigurierbare **Autoladung Mindestdauer** erreicht; Standard sind **20 Minuten**. Dadurch werden kurze Lastspitzen verworfen. Nur der zusätzliche Ladeanteil oberhalb der Grundlast wird aus dem gelernten Grundlastprofil herausgerechnet.

Der originale Verbrauchswert im IP-Symcon-Archiv wird dabei **nicht verändert**. Im Lastprofil-Diagramm wird der normale Ist-Verbrauch gelb dargestellt; der erkannte Autolade-Anteil erscheint separat **orange** darüber. Beide Anteile zusammen entsprechen dem gemessenen Gesamtverbrauch. Nur der orange Zusatzanteil wird beim Lernen des Grundprofils abgezogen.

### Lastprofil neu berechnen (inkl. Archiv)

Der Button wertet alle verfügbaren abgeschlossenen Verbrauchstage im IP-Symcon-Archiv rückwirkend aus. Daraus werden die Wochentags-/Saisonprofile vollständig neu aufgebaut. Erkannte Autoladungen werden dabei erneut mit der aktuellen Erkennung bestimmt und nur vom Lernprofil abgezogen. Der Archivlauf erfolgt in kleinen Blöcken über den bestehenden Modul-Worker, damit die normalen Modul-Timer nicht unnötig lange blockiert werden.

### Lastprofil zurücksetzen

Der Button öffnet eine Sicherheitsabfrage und setzt ausschließlich die intern gelernten Lastprofilwerte zurück. **Archivierte Verbrauchswerte werden nicht gelöscht oder verändert.** Andere Modulbereiche, PV-Lernwerte, Preisarchive und Einspeise-Statistik bleiben ebenfalls unverändert.

Ein Lastprofil-Reset wird bei Modulupdates niemals automatisch ausgeführt.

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


## Darstellungsmodus / Debug
Über `Darstellungsmodus` stehen `Standard`, `Erweitert` und `Debug` zur Verfügung. Standard zeigt die Kernanzeigen, Erweitert zusätzlich Provider- und PV-Kalibrierungsdiagnosen. Nur Debug aktiviert Einspeise-/Provider-Debug, zusätzliche Anbieterlinien in der PV-Grafik sowie interne Debug-Ausgaben. Zugangsschlüssel werden nicht ins Debug geschrieben.

Im Darstellungsmodus `Debug` enthält das PV-Prognosediagramm zusätzlich je aktive Quelle eine separat über die Legende einblendbare Prognoseserie. Die Anbieterreihen sind standardmäßig ausgeblendet, damit die bisherige kombinierte Prognose übersichtlich bleibt. Beim Namen jeder Anbieterreihe wird die aktuell gelernte Gewichtung in Prozent angezeigt. Vergangene Stundenwerte stammen weiterhin aus den eingefrorenen Quellprognosen und werden nicht nachträglich geändert.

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

### Netzeinspeisung Energie (kWh) – für Einspeise-Statistik
Optionaler kumulativer Energiezähler der realen Netzeinspeisung in kWh. Ist diese Variable gewählt, verwendet die Einspeise-Statistik deren archivierte Zählerdifferenzen als Tages-Gesamteinspeisung. Unterstützt werden fortlaufende Lebenszeitzähler sowie Zähler, die regelmäßig zurückgesetzt werden. Ohne Auswahl wird wie bisher die Netzleistungsvariable in Watt zeitintegriert. Die Archivierung der kWh-Variable wird automatisch aktiviert.

## Archivnutzung
Die PV-Kalibrierung nutzt weiterhin versteckte archivierte Hilfsvariablen für Prognose-/Ist-Stundenwerte. Die Einspeiseautomatik verwendet dagegen nur noch `FeedInStatisticsJSON` für abgeschlossene Automatikläufe; reale Einspeisemengen und Erlöse werden aus den echten Mess- und Tarifarchiven abgeleitet. Die früheren sechs Einspeise-Hilfsvariablen und die Statusvariable `Archiv-Datenspeicher` werden nicht mehr verwendet.


## Darstellung auf Windows, iPhone und iPad ab 1.9.80
Die HTML- und Highcharts-Ausgaben verwenden einen gemeinsamen Schrift-Fallback. Windows nutzt bevorzugt Tahoma. Ist Tahoma auf einem Gerät nicht vorhanden – insbesondere auf iPhone/iPad – verwendet die Oberfläche automatisch Arial bzw. die native Apple-Systemschrift. Es ist keine zusätzliche Schriftinstallation erforderlich.


## pvnode API-Rohdatentest

Der Button **pvnode API testen – Rohdaten anzeigen** führt einen separaten Diagnoseabruf mit `include=strings` aus. Angezeigt werden HTTP-Status, Response-Header, der unveränderte Response-Body sowie eine Kurzauswertung der gelieferten `values`- und `strings`-Daten. Der API-Key wird nicht ausgegeben. Cache, Tageszähler und Prognosedaten werden durch den Test nicht verändert.


### Aktualisierungszeitpunkte der Diagramme

Die Diagramme **Verbrauch / gelerntes Lastprofil** und **Einspeise-Statistik** zeigen ab Version 1.10.37 direkt unter dem Titel den Zeitpunkt der letzten HTML-/Datenaktualisierung im Format `TT.MM.JJJJ HH:MM:SS`.


### Lastprofil-Diagramm ab 1.10.48

Die Tagesnavigation ist nicht mehr auf sechs vergangene Tage begrenzt. Sie verwendet das konfigurierte Verbrauchs-Lernfenster (maximal 90 Tage) und beginnt bei kürzerem Datenbestand am tatsächlich gelernten Archivbeginn. Blau zeigt das reine gelernte Grundprofil **ohne** den zusätzlichen Planungs-Sicherheitsaufschlag. Gelb zeigt den normalen Ist-Verbrauch ohne erkannte Autoladung, Orange den separat erkannten Ladeanteil. Die Quellenzeile wird beim Blättern passend zum ausgewählten Wochentag und zur saisonalen Gewichtung aktualisiert.

Bei noch wenigen Vergleichstagen pro Wochentag/Saison wird das individuelle Profil mit dem globalen Stundenprofil stabilisiert. Dadurch kann ein einzelner Sondertag den Tagesverlauf nicht mehr dominieren; mit wachsender Lernhistorie wird der jeweilige Wochentag automatisch stärker gewichtet.

### Autoladung Ladeleistung

Die bekannte Fahrzeug-Ladeleistung ist der zentrale Erkennungs- und Abzugswert. Der Startanstieg muss ungefähr dieser Leistung entsprechen und die Gesamtleistung nach dem Start muss mindestens diesen Wert erreichen. Bei z. B. **7,1 kW** Fahrzeug-Ladeleistung wird ein Anstieg um nur etwa **5 kW** nicht als Autoladung akzeptiert. Nach einer gültigen Erkennung werden konstant die eingestellten 7,1 kW bis zum Ladeende bzw. bis zur maximalen Energie vom Lernverbrauch abgezogen und orange dargestellt. Das Verbrauchsarchiv selbst wird nicht verändert.


## Autoladungen nachträglich im Archiv suchen

Mit **Autoladungen im Archiv suchen** werden bereits archivierte Hausverbrauchsdaten rückwirkend mit der aktuell eingestellten Schwelle **Autoladung erkennen ab Hausverbrauch** geprüft. **Autoladung Archiv-Suchzeitraum** legt fest, wie viele abgeschlossene Tage durchsucht werden; `0` bedeutet das gesamte verfügbare Verbrauchsarchiv.

Der Suchlauf arbeitet in einem eigenen Hintergrund-Worker. Erkannte Ladeanteile werden als interne Sonderlast-Markierungen gespeichert, im Lastprofil orange dargestellt und beim Lernen vom normalen Verbrauchsprofil abgezogen. Das originale IP-Symcon-Archiv wird dabei nicht verändert. Nach Abschluss wird das aktuelle Lernfenster automatisch neu gelernt.


## Autoladung erkennen

- **Autoladung Plausibilitätsgrenze Gesamtverbrauch**: zusätzliche Plausibilitätsgrenze, Standard 6,5 kW.
- **Autoladung Mindestanstieg**: Untergrenze für einen relevanten Anstieg, Standard 4,0 kW.
- **Autoladung typischer Ladeanstieg**: erwartete zusätzliche Fahrzeugleistung, Standard 6,5 kW.
- **Toleranz typischer Ladeanstieg**: zulässige Abweichung vom typischen Anstieg, Standard ±2,0 kW.
- **Autoladung Mindestdauer**: Mindestdauer einer Ladephase, Standard 20 Minuten. Kürzere Hochlastspitzen werden verworfen.
- **Zukünftige Autoladungen automatisch erkennen**: schaltet die automatische Erkennung neuer Ladevorgänge ein oder aus. Die manuelle Archivsuche und bereits gespeicherte Ladeanteile bleiben davon unberührt.
- Primär wird die Startflanke gegenüber der vorherigen Grundlast erkannt. Danach wird die erhöhte Last bis zum Rückgang Richtung Grundlast verfolgt. Nur der zusätzliche Anteil oberhalb der Grundlast wird als Autoladung behandelt und aus dem Lastprofil entfernt.
- **Autoladung Archiv-Suchzeitraum**: 0 = gesamtes verfügbares Archiv. Ein Archiv-Suchlauf lernt zusätzlich die typische Ladeleistung, Dauer und Energie bereits erkannter Ladevorgänge für künftige Erkennungen.


### Autoladung
- **Plausibilitätswert / feste Ladeleistung:** bekannte Ladeleistung des Fahrzeugs in kW; nach erkannter Ladephase wird genau dieser Wert bis zum Ladeende abgezogen.
- **Max. Energie pro Autoladung:** harte Obergrenze pro erkanntem Ladevorgang, Standard 14,4 kWh.
- **Mindestdauer:** Standard 20 Minuten, um kurze Fremdspitzen auszuschließen.

## Aktuelle Verbrauchsreserve 1.10.61

Die aktuelle Planung verwendet keine eigenständige Nachtverbrauchs-Lernfunktion mehr. Die Nachtreserve wird direkt aus dem Stunden-Lastprofil und dem konfigurierten Nachtfenster integriert. Der Wert **Sicherheitsaufschlag auf gelernte Verbrauchsprognose** ist der einzige allgemeine Verbrauchs-Sicherheitsaufschlag. Frühere Nacht-Fallback-/Nacht-Sicherheitsparameter werden aus Kompatibilitätsgründen intern toleriert, sind aber nicht mehr Teil der Oberfläche oder Berechnung.


### Darstellungsmodus

Der Darstellungsmodus steuert ausschließlich die Sichtbarkeit zusätzlicher Anzeigen und Diagnoseausgaben:

- `Standard`: Kernwerte und Hauptdiagramme.
- `Erweitert`: zusätzlich PV-Prognose-Anbieter und PV-Kalibrierungsdiagnose.
- `Debug`: zusätzlich Einspeise-Debug, Provider-Debug, Debug-Serien in der PV-Grafik und interne Debug-Ausgaben.

Die Berechnungs- und Steuerlogik ist in allen drei Modi identisch.

### Konfiguration ab 1.10.67

- **IP-Symcon Variablen** ist der erste Konfigurationsbereich und bündelt die externen Variablenzuordnungen.
- **Darstellungsmodus**: Standard / Erweitert / Debug; die direkte AlphaESS-Testentladung ist nur in Debug sichtbar.
- **Mindestpreis Einspeisung** wird in vollen 1,00 ct/kWh geführt.

