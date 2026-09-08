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
