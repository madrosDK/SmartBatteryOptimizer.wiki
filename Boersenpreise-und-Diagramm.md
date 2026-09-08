# Börsenpreise und Highcharts-Diagramm

## Zweck

Die Börsenpreise werden in der HTML-Übersicht zusätzlich als Balkendiagramm dargestellt. Damit ist sofort sichtbar, zu welchen Zeiten hohe, niedrige oder negative Börsenpreise auftreten und welche Intervalle der Optimierer für die Batterieeinspeisung ausgewählt hat.

## Darstellung

Jeder von der Preisquelle gelieferte Zeitraum erhält einen eigenen Balken. Bei stündlichen Preisen ist das ein Balken pro Stunde; liefert eine eigene JSON-Quelle 15-Minuten-Intervalle, werden entsprechend 15-Minuten-Balken dargestellt.

- **Blau:** normales Preisintervall
- **Grün:** vom Optimierer für Batterieeinspeisung ausgewähltes Intervall
- **Rot:** negativer Börsenpreis

Die Nulllinie ist sichtbar. Zusätzlich wird der konfigurierte **Mindest-Einspeisepreis** als gestrichelte Referenzlinie angezeigt.

## Tooltip

Beim Zeigen auf einen Balken werden Börsenpreis und der nach deinen Tarifparametern berechnete effektive Einspeisetarif angezeigt. Bei einem geplanten Einspeisefenster werden zusätzlich geplante Leistung und Energie eingeblendet.

## Börsenpreis und berechneter Tarif

Der Balken selbst stellt den **reinen Börsenpreis** dar. Für die Optimierungsentscheidung verwendet das Modul weiterhin den daraus berechneten Tarif:

`Börsenpreis × Preisfaktor + fixe Tarifanpassung`

Dadurch bleibt im Diagramm sichtbar, was tatsächlich an der Börse passiert, während der Tooltip zusätzlich zeigt, welcher Preis für deine konkrete Einspeiseentscheidung verwendet wird.

## Highcharts lokal

Das Modul lädt Highcharts nicht von einem externen CDN. Beim Anwenden der Instanz versucht es zuerst, die vorhandene IP-Symcon-Datei `highcharts/highcharts.js` in den Modulordner `SmartBatteryOptimizer/highcharts/highcharts.js` zu kopieren. Danach wird diese lokale Datei direkt in die HTML-Ausgabe eingebettet.

Falls die lokale Kopie nicht vorhanden ist, wird die Highcharts-Datei aus dem IP-Symcon-Kernelverzeichnis verwendet. Dadurch bleibt die Anzeige auch ohne Internetzugriff funktionsfähig.


## Fallback ohne Highcharts

Ist auf einem System keine lesbare `highcharts.js` vorhanden, bricht die Berechnung **nicht** ab. Stattdessen erzeugt das Modul automatisch eine einfache Balkengrafik ausschließlich mit HTML und CSS.

Die Farbzuordnung bleibt gleich: Blau für normale Intervalle, Rot für negative Preise und Grün für geplante Batterieeinspeisung. Positive Werte werden rechts und negative Werte links von einer sichtbaren Nulllinie dargestellt. Beim Überfahren eines Balkens zeigt der Browser Börsenpreis, berechneten Tarif sowie bei geplanten Einspeisefenstern Leistung und Energie als Hinweistext an.

Sobald Highcharts verfügbar ist, verwendet das Modul automatisch wieder das komfortablere Highcharts-Diagramm. Für die eigentliche Optimierungslogik ist Highcharts zu keinem Zeitpunkt erforderlich.


## Getrennte HTML-Ausgaben ab Version 1.2.2

Die Darstellung wird auf drei HTMLBox-Variablen verteilt:

- **Übersicht** – SoC, Speicherinhalt, Nachtverbrauch, Reserve, PV-Prognose, verfügbare Einspeiseenergie, erwarteter Erlös und Status.
- **Börsenpreis Diagramm** – ausschließlich das Highcharts-Preisdiagramm bzw. die HTML/CSS-Fallback-Grafik.
- **Einspeiseplan** – Preistabelle, geplante Leistung/Energie sowie PV-Flächen und Kalibrierinformationen.

Im Highcharts-Diagramm werden alle Beschriftungen in **Tahoma** und **weiß** dargestellt. Zusätzlich steht der jeweilige Börsenpreis in **ct** direkt über dem Balken.


## Highcharts-Verfügbarkeit ab Version 1.2.3

Das Modul verändert seinen eigenen Installationsordner nicht mehr. Eine vorhandene Highcharts-Datei wird ausschließlich gelesen. Optional kann `highcharts.js` im Repository unter `libs/highcharts/highcharts.js` liegen. Ist sie dort nicht vorhanden, wird die übliche IP-Symcon-Installation unter `<Kernelverzeichnis>/highcharts/highcharts.js` verwendet. Ist auch dort keine Datei verfügbar, wird automatisch die integrierte HTML/CSS-Balkengrafik angezeigt.

Dadurch erzeugt das Modul beim Anwenden keine lokalen Änderungen mehr, die spätere Aktualisierungen im Module Control blockieren könnten.
