# EPEX-SPOT-Preise und Einspeisevergütung

## Zweck

Das Diagramm zeigt den für die Optimierung maßgeblichen Preis. Die Auswahl erfolgt über nur ein Feld **Preisquelle / Tarif**. Bei EPEX-basierten Varianten werden die von smartENERGY gelieferten 15-Minuten-Rohwerte zuerst zu einem arithmetischen **60-Minuten-EPEX-Stundenpreis** zusammengefasst.

## Anbieter-Auswahl

Aktuell stehen **EPEX SPOT AT 60 min**, **aWATTar SUNNY Spot 60min**, **Eigene JSON-Quelle** und **Benutzerdefiniert (Faktoren unten)** zur Auswahl. Die Struktur ist so aufgebaut, dass später weitere Portale oder Tarifmodelle als zusätzliche Auswahl ergänzt werden können.

EPEX SPOT AT 60 min verwendet den Stundenpreis 1:1. aWATTar SUNNY Spot 60min zieht 19 % des absoluten EPEX-Stundenpreises ab. Die benutzerdefinierte Variante verwendet getrennte Faktoren für positive und negative Preise plus einen festen Auf-/Abschlag. Die eigene JSON-Quelle übernimmt die gelieferten Preise direkt.

## Diagramm

Jeder Preiszeitraum erhält einen eigenen Balken. Der Balken stellt ab Version 1.2.4 den **effektiven Einspeisepreis** dar, also genau den Wert, mit dem der Optimierer rechnet. Direkt über jedem Balken steht der Preis in ct/kWh. Im Tooltip werden zusätzlich der reine EPEX-SPOT-Marktpreis und die berechnete Einspeisevergütung angezeigt.

- **Blau:** normales Preisintervall
- **Grün:** vom Optimierer für Batterieeinspeisung ausgewähltes Intervall
- **Rot:** negative Einspeisevergütung

Die Nulllinie ist sichtbar. Der konfigurierte Mindest-Einspeisepreis wird als Referenzlinie dargestellt.

## Datenverfügbarkeit

Die integrierte AT-Abfrage nutzt die kostenlose smartENERGY-API unter `https://apis.smartenergy.at/market/v1/price`. Sie liefert echte EPEX-SPOT-AT-Preise im 15-Minuten-Raster. Laut smartENERGY werden die Preise des Folgetags ab etwa 17:00 Uhr zusätzlich bereitgestellt.

## Highcharts lokal

Das Modul lädt Highcharts nicht von einem externen CDN. Eine vorhandene Highcharts-Datei wird ausschließlich gelesen. Das Modul verändert seinen Installationsordner nicht.


## Fallback ohne Highcharts

Ist auf einem System keine lesbare `highcharts.js` vorhanden, bricht die Berechnung **nicht** ab. Stattdessen erzeugt das Modul automatisch eine einfache Balkengrafik ausschließlich mit HTML und CSS.

Die Farbzuordnung bleibt gleich: Blau für normale Intervalle, Rot für negative Preise und Grün für geplante Batterieeinspeisung. Positive Werte werden rechts und negative Werte links von einer sichtbaren Nulllinie dargestellt. Beim Überfahren eines Balkens zeigt der Browser Börsenpreis, berechneten Tarif sowie bei geplanten Einspeisefenstern Leistung und Energie als Hinweistext an.

Sobald Highcharts verfügbar ist, verwendet das Modul automatisch wieder das komfortablere Highcharts-Diagramm. Für die eigentliche Optimierungslogik ist Highcharts zu keinem Zeitpunkt erforderlich.


## Getrennte HTML-Ausgaben ab Version 1.2.2

Die Darstellung wird auf drei HTMLBox-Variablen verteilt:

- **Übersicht** – SoC, Speicherinhalt, Nachtverbrauch, Reserve, PV-Prognose, verfügbare Einspeiseenergie, erwarteter Erlös und Status.
- **Börsenpreis Diagramm** – ausschließlich das Highcharts-Preisdiagramm bzw. die HTML/CSS-Fallback-Grafik.
- **Einspeiseplan** – Preistabelle, geplante Leistung/Energie sowie PV-Flächen und Kalibrierinformationen.

Im Highcharts-Diagramm werden alle Beschriftungen **weiß** dargestellt. Bevorzugt wird **Tahoma**; auf iPhone/iPad und anderen Geräten ohne Tahoma wird automatisch eine passende Systemschrift verwendet. Zusätzlich steht die jeweilige effektive Einspeisevergütung in **ct** direkt über dem Balken.


## Highcharts-Verfügbarkeit ab Version 1.2.3

Das Modul verändert seinen eigenen Installationsordner nicht mehr. Eine vorhandene Highcharts-Datei wird ausschließlich gelesen. Optional kann `highcharts.js` im Repository unter `libs/highcharts/highcharts.js` liegen. Ist sie dort nicht vorhanden, wird die übliche IP-Symcon-Installation unter `<Kernelverzeichnis>/highcharts/highcharts.js` verwendet. Ist auch dort keine Datei verfügbar, wird automatisch die integrierte HTML/CSS-Balkengrafik angezeigt.

Dadurch erzeugt das Modul beim Anwenden keine lokalen Änderungen mehr, die spätere Aktualisierungen im Module Control blockieren könnten.


## Anzeigehorizont ab Version 1.2.5

Diagramm und Preistabelle zeigen rollierend die **nächsten 24 Stunden**, soweit dafür bereits Börsendaten vorhanden sind. Die Einspeiseoptimierung selbst plant weiterhin nur bis zum Beginn der nächsten PV-Phase. Deshalb können nach diesem Zeitpunkt weitere blaue oder rote Preisbalken sichtbar sein, ohne dass sie bereits für eine Einspeisung ausgewählt werden.


## Viertelstundenanzeige

Das Preisdiagramm zeigt die nächsten 24 Stunden im 15-Minuten-Raster. Bei Stundenpreisen haben jeweils vier aufeinanderfolgende Balken denselben Preis. Bei einer Datenquelle mit echten Viertelstundenpreisen können alle vier Werte unterschiedlich sein. Das Diagramm ist horizontal scrollbar, damit die Preisbeschriftung auch bei bis zu 96 Viertelstunden lesbar bleibt.


## Änderungen v1.3.1
- Preisdiagramm als reine Stunden-Balkengrafik; die Stundenwerte werden als Mittel aus den echten 15-Minuten-Werten berechnet. Die Optimierung bleibt 15-minütig.
- Bei fehlendem oder fehlerhaftem Highcharts wird automatisch die Fallback-Grafik eingeblendet.
- Die Auswahl der Einspeisestunden und Preisfenster wird im Börsenpreis-Highchart dargestellt; eine zusätzliche Einspeiseplan-HTML-Tabelle wird nicht mehr erzeugt.


## Darstellung ab Version 1.3.2
Das Preisdiagramm wird als vollständiges HTML-Dokument ausgegeben. Dadurch funktioniert die lokale Highcharts-Einbindung in IP-Symcon/IPSView zuverlässig. Stundenmittel werden als Balken dargestellt; die echten 15-Minuten-Werte liegen als Linie darüber. Falls Highcharts nicht geladen oder initialisiert werden kann, wird automatisch die HTML/CSS-Fallback-Grafik angezeigt.

## Darstellung ab Version 1.3.3

Das Diagramm verwendet wieder ausschließlich die bewährte Highcharts-Balkendarstellung. Je Stunde werden die verfügbaren EPEX-15-Minuten-Rohwerte gemittelt und als ein 60-Minuten-Preis verwendet und dargestellt. Der Mittelwert in ct/kWh steht direkt über dem Balken. Eine zusätzliche Linienserie wird nicht mehr verwendet. Die interne Optimierung, Einspeiseplanung und AlphaESS-Steuerung bleiben unverändert im 15-Minuten-Raster.


## Darstellung ab Version 1.3.4

Die Highcharts-Ausgabe verwendet wieder den bewährten einfachen Balkenaufbau aus Version 1.2.0. Es gibt keine überlagerte Linienserie. Die Marktdaten bleiben 15-minütig; für jeden Stundenbalken wird der arithmetische Mittelwert aus den vier Viertelstundenwerten berechnet. Die eigentliche Optimierung und Batteriesteuerung arbeiten weiterhin im 15-Minuten-Raster.


## Rollierendes 24-Stunden-Fenster

Das Diagramm zeigt ab Version 1.4.0 immer ein 24-Stunden-Zeitfenster ab der aktuellen Stunde. Ein Balken entspricht dem arithmetischen Mittel der verfügbaren vier 15-Minuten-Preise der jeweiligen Stunde.

Die smartENERGY-API veröffentlicht die Preise des Folgetages erst ab etwa 17:00 Uhr. Vor diesem Zeitpunkt können die späteren Stunden des rollierenden 24-Stunden-Fensters daher noch keine echten Day-Ahead-Werte enthalten. Diese Stunden werden bewusst leer dargestellt und beim nächsten Abruf automatisch ergänzt; es werden keine Preise geschätzt oder erfunden.

## Aktualisierungszeit

Ab Version 1.4.8 zeigt das Börsenpreis-Diagramm direkt unter dem Titel den Zeitpunkt der letzten Aktualisierung. Neue Preiswerte werden im konfigurierten Aktualisierungsintervall (`RefreshMinutes`, Standard 30 Minuten, Minimum 5 Minuten) abgerufen. Die minütliche Batteriesteuerung führt keinen eigenen Preisabruf durch, sondern arbeitet mit den zuletzt geladenen Preis- und Plandaten.


## Preisportal und Vorschauhorizont

Es gibt nur noch das Auswahlfeld **Preisquelle / Tarif**. Zur Auswahl stehen **EPEX SPOT AT 60 min**, **aWATTar SUNNY Spot 60min**, **Eigene JSON-Quelle** und **Benutzerdefiniert (Faktoren unten)**. Weitere Portale oder Tarifmodelle können später als zusätzliche Auswahl ergänzt werden.

Die Einstellung **Preisvorschau / Diagramm (Stunden)** legt den sichtbaren Horizont fest. Sie ist von **24 bis 72 Stunden** einstellbar. Bei EPEX werden ausschließlich tatsächlich veröffentlichte Day-Ahead-Werte angezeigt; noch nicht veröffentlichte Stunden bleiben leer und werden bei einem späteren Abruf ergänzt. Die von smartENERGY gelieferten 15-Minuten-Rohwerte werden bereits vor der Tarifberechnung zu arithmetischen 60-Minuten-Mittelwerten zusammengefasst.


### Preis-Cache
Externe EPEX/smartENERGY-Preise werden für eine Stunde zwischengespeichert. Die interne Optimierung und Planberechnung kann innerhalb dieser Stunde beliebig oft neu laufen, ohne den Preisprovider erneut abzufragen.
