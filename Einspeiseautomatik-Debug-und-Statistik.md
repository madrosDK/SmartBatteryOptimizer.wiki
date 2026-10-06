
> **Neustart ab Version 1.10.41:** Beim ersten Start dieser Version wird die Einspeise-Statistik einmalig ab dem aktuellen Kalendertag neu begonnen. Dabei werden nur abgeleitete Statistikdaten vor diesem Tag entfernt. Die Roharchive der Einspeise-kWh-, Preis-, Netzleistungs- und Verbrauchsvariablen bleiben unverändert.
# Einspeiseautomatik – Debug und Statistik

Ab v1.9.87 wird ein gestarteter Preis-Einspeisevorgang über die tatsächlich gemessene Netzeinspeiseenergie geführt. Das Energieziel in kWh bleibt maßgeblich; weicht die reale Leistung von der Planung ab, wird die verbleibende Laufzeit angepasst.

## Einspeise-Debug

Die HTMLBox **Einspeise-Debug – letzte 24 Stunden** ist ein-/ausklappbar und innerhalb des Fensters scrollbar. Der neueste Eintrag steht oben. Pro Vorgang werden Start, Ziel-kWh, Tarif und SoC sowie während der Ausführung Ist-kWh, Rest-kWh, aktuelle Netzleistung, Restzeit und berechnetes Ende protokolliert. Beim Ende werden Abschlussgrund, tatsächliche kWh, Erlös und Dauer festgehalten.

## Einspeise-Statistik

Die Statistik unterscheidet:

- **Automatik**: tatsächlich gemessene Netzeinspeisung während der Preis-Einspeiseautomatik.
- **Sonstige Einspeisung**: übrige tatsächlich gemessene Netzeinspeisung, insbesondere normale PV-Einspeisung.

Für beide Anteile werden Energie und Erlös getrennt dargestellt. Der Erlös wird mit dem zum Messintervall gültigen Einspeisetarif berechnet.


### 1.9.91 – Woche / Monat
Die Einspeise-Statistik bietet einen Umschalter zwischen Wochen- und Monatsansicht. Die Wochenansicht umfasst Montag bis Sonntag. Pfeile navigieren passend zum gewählten Zeitraum, `Heute` springt zum aktuellen Zeitraum und die Auswahl wird gespeichert.


### Aktualisierung der Statistik
Der laufende Tageswert der Einspeise-Statistik wird während des Betriebs maximal einmal pro Minute neu dargestellt. Die Diagrammbreite passt sich dynamisch an die verfügbare Breite im WebFront an.


### Archivbasierte Tages-Einspeisung
Ab Version 1.10.20 wird die Tages-Gesamteinspeisung für die Statistik direkt aus dem IP-Symcon-Archiv der konfigurierten Variable **Netzbezug / Netzeinspeisung** rekonstruiert. Die konfigurierte Vorzeichen-Invertierung wird berücksichtigt. Dadurch werden auch ältere, fehlerhafte Tageswerte beim Neuaufbau der Statistik korrigiert, sofern Archivdaten für den betreffenden Zeitraum vorhanden sind.



## Interne Timer ab Version 1.10.29

Die Zeitsteuerung verwendet wieder die bewährte Struktur aus v1.10.10/v1.10.18: `ControlTimer` prüft die Steuerung alle 15 Sekunden. Preis/Plan, PV-Prognose, PV-Ist und PV-Kalibrierung besitzen jeweils eigene interne Modul-Timer mit den konfigurierten Intervallen. Ein zentraler Scheduler wird nicht verwendet. Ein früher extern angelegtes PHP-Scheduler-Skript wird nicht benötigt.


### Berechnungsbasis der Einspeise-Statistik

Ab Version 1.10.32 wird die Tages-Gesamteinspeisung ausschließlich aus dem IP-Symcon-Archiv der konfigurierten Variable **Netzbezug / Netzeinspeisung** zeitintegriert. Der alte fortgeschriebene `GridExportDailyJSON`-Zähler dient nicht mehr als kWh-Quelle. Die während der Einspeiseautomatik gemessenen kWh werden genau einmal von der realen Tages-Gesamteinspeisung abgezogen; der Rest ist die Einspeisung außerhalb der Automatik. Historische Erlöse außerhalb der Automatik werden auf die korrigierten kWh skaliert. Archivdaten werden dabei weder gelöscht noch verändert.

### Direkter kWh-Einspeisezähler ab Version 1.10.35
Ist in der Konfiguration **Netzeinspeisung Energie (kWh) – für Statistik und Ist-Menge** ausgewählt, wird die Tages-Gesamteinspeisung bevorzugt aus diesem archivierten kumulativen Energiezähler berechnet. Die zeitliche Integration der Netzleistung in Watt dient nur noch als Fallback, wenn keine kWh-Variable ausgewählt wurde. Zähler-Resets werden berücksichtigt; Archivdaten werden nicht verändert.


### Laufende Ist-Einspeisemenge ab Version 1.10.36

Ist **Netzeinspeisung Energie (kWh)** konfiguriert, wird auch **Tatsächlich eingespeiste Menge aktuell** direkt aus den positiven Zählerdifferenzen dieser Variable ermittelt. Bei einem Zählerreset wird der neue positive Zählerstand als Energie seit dem Reset weitergezählt. Ohne kWh-Variable bleibt die Berechnung aus der Netzleistung in Watt als Fallback aktiv.


### Tarifarchiv und Erlöse außerhalb der Automatik ab Version 1.10.37

Die **versteckte technische Tarifarchiv-Variable** wird aus dem geladenen Tarifraster fortlaufend aktualisiert. Sie erscheint ab v1.10.64 nicht mehr in der normalen Instanzansicht. Ihre Archivhistorie wird vom Modul gezielt auf die tatsächlichen Tarif-Gültigkeitszeiten geschrieben (bei EPEX 60 min auf `HH:00:00`) und nicht auf die zufällige Refresh-Uhrzeit. Beim ersten Lauf von v1.10.39 wird der in `PricesJSON` noch vorhandene historische Preisbereich einmalig auf diese Zeitpunkte ausgerichtet; ältere, nicht mehr bekannte Preise werden nicht erfunden. Ist ein kumulativer Einspeise-Energiezähler in kWh konfiguriert, werden die Erlöse außerhalb der Automatik bevorzugt aus den realen Zählerdifferenzen und dem jeweils zeitlich gültigen archivierten Tarif berechnet. Für ältere Zeiträume ohne ausreichende Preis-Historie bleibt die bisherige historische Erlösbasis als Fallback erhalten.

Die Wochen-/Monatsnavigation der Einspeise-Statistik speichert zusätzlich die konkret gewählte Kalenderwoche bzw. den gewählten Monat im Browser. Ein automatischer Neuaufbau der HTMLBox springt deshalb nicht mehr auf die aktuelle Periode zurück. Unter dem Titel wird außerdem der Zeitpunkt `Aktualisiert: TT.MM.JJJJ HH:MM:SS` angezeigt.

### Tagesansicht ab Version 1.10.42

Die Einspeise-Statistik bietet jetzt **Tag / Woche / Monat**. In der Tagesansicht werden 24 Stunden dargestellt. Für jede Stunde werden die tatsächlich eingespeisten kWh und der dazugehörige Erlös getrennt nach **außerhalb Automatik** und **während Automatik** angezeigt. Stunden-, Tarif- und Automatikgrenzen werden bei der Auswertung berücksichtigt. Die gewählte Ansicht und das gewählte Datum bleiben auch nach einem automatischen Neuaufbau der HTMLBox erhalten.

Ab Version 1.10.42 werden bei Updates **keine Statistik- oder Archivdaten automatisch zurückgesetzt oder entfernt**. Der einmalige Neustart aus Version 1.10.41 wird nicht erneut ausgeführt.
