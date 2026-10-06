# SmartBatteryOptimizer – Dokumentation

SmartBatteryOptimizer optimiert die Batterieeinspeisung anhand von Börsenpreisen, PV-Prognose, verfügbarem Speicherinhalt und gelerntem stündlichem Lastprofil.

## Dokumentation

- [[Konfiguration]] – vollständige Erklärung aller Einstellungen
- [[PV-Prognose-und-Korrekturfaktoren]] – wie die PV-Prognose berechnet und korrigiert wird
- [[PV-Lernfunktion]] – automatische Kalibrierung mit String-/MPPT-Leistungen
- [[Batterie-und-Einspeiseplanung]] – Reserve, verfügbare Energie und Preisfenster
- [[Boersenpreise-und-Diagramm]] – Balkendiagramm der Börsenpreise und markierte Einspeisefenster

> Empfehlung: Die automatische Einspeisung erst aktivieren, wenn PV-Prognose, Lastprofil und Batterie-Steuerung geprüft wurden.


### Aktualisierungsintervalle (v1.4.9)
Die Aktualisierung ist getrennt einstellbar: Preise/Optimierung (Standard 30 min), PV-Prognose/Open-Meteo (Standard 30 min) und PV-Istwerte/PV-Grafik (Standard 5 min). Die Batteriesteuerung wird weiterhin jede Minute geprüft. Die 5-Minuten-PV-Istaktualisierung verwendet lokale IP-Symcon-Archivwerte und löst keinen zusätzlichen Open-Meteo-Abruf aus.


## Änderungen v1.9.73
- Einspeise-Statistik als monatliches Highcharts-Diagramm mit Tageswerten: blau = eingespeiste kWh, gelb = Erlös in €; ausschließlich Preis-Einspeisefenster der Einspeiseautomatik.
- Lastprofil-Summenzeile an PV-Prognose angeglichen; Ist-Summe gelb hervorgehoben.
