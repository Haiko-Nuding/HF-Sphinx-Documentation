Projektplanung – Smart Window
=============================

:Autor: Haiko Nuding
:Modul: IoT – Semester 04
:Auftraggeber: Thomas Staub
:Lieferobjekt: Projektplanung (09B) / Projektantrag

Projektidee
-----------

Beim Lüften in meinem Zimmer kommt es vor, dass ich vergesse, die
Fenster am Abend wieder zu schliessen. Besonders im Winter kann der
Raum dadurch unnötig auskühlen.

Mit **Smart Window** möchte ich ein IoT-System entwickeln, das zwei
Fenster und das Raumklima überwacht. Bei offenen Fenstern oder zu
tiefer Raumtemperatur soll es mich rechtzeitig auf meinem Smartphone
informieren.

Projektziele und Abgrenzung
---------------------------

* Zwei Fenster unabhängig voneinander überwachen.
* Raumtemperatur und relative Luftfeuchtigkeit messen.
* Fensterzustände und Messwerte in einem Dashboard anzeigen.
* Abendliche Erinnerungen sowie normale und kritische
  Temperaturwarnungen mit einstellbaren Grenzwerten und Wartezeiten
  ermöglichen.
* Eine eigene Softwareintegration über eine Schnittstelle entwickeln,
  um Benachrichtigungen an das Smartphone weiterzuleiten.

Das System dient ausschliesslich der Überwachung und Benachrichtigung.
Eine automatische Fenster- oder Heizungssteuerung ist nicht vorgesehen.

Geplanter Lösungsansatz
-----------------------

Magnetische Fensterkontakte erfassen die Fensterzustände. Ein
digitaler Raumklimasensor (SHT31) misst Temperatur und Luftfeuchtigkeit.
Ein ESP32 liest die Sensoren aus und überträgt die Werte über
ESPHome und WLAN an Home Assistant.

Home Assistant dient als zentrale IoT-Plattform. Die eigene
Softwareintegration soll Warnereignisse über eine API verarbeiten.
Ob die Smartphone-Anbindung über eine Web-App, eine Mobile App oder
einen Chatbot erfolgt, wird anhand eines Schnittstellenprototyps
entschieden. Die Home Assistant Companion App ist als Rückfalllösung
vorgesehen.

Grobe Terminplanung
-------------------

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Geplanter Termin
     - Meilenstein
   * - 23.10.2026
     - Projektplanung: Projektidee und grober Ablauf
   * - 13.11.2026
     - Initialisierung: Ziele, Ressourcen und Risiken
   * - 04.12.2026
     - Konzept: Hardware, Architektur und Warnlogik
   * - 18.12.2026
     - Realisierung: Aufbau, Softwareintegration, Tests und Dokumentation
   * - 15.01.2027
     - Projektpräsentation
   * - 22.01.2027
     - Komplexitätsnachweis

Ressourcen und Risiken
----------------------

Ich setze das Projekt selbstständig um. Home Assistant, Computer,
Smartphone und WLAN sind bereits vorhanden. Die zusätzliche Hardware
beschaffe ich selbst.

* **Budget:** Ursprünglich CHF 55.00 geschätzt; in der Konzeptphase
  mit Ersatzteilen auf CHF 143.40 gemäss Bestellung konkretisiert.
* **Zeitaufwand:** Ursprünglich 21 Stunden; nach Erweiterung um die
  eigene Softwareintegration 30 Stunden plus 3 Stunden Reserve.
* **Risiken:** Lieferverzögerungen, unzuverlässige Sensoranschlüsse,
  WLAN-Ausfälle und zusätzlicher Entwicklungsaufwand. Die Grundfunktionen
  haben Vorrang; bei Bedarf wird der Aufbau angepasst.

Erwartetes Ergebnis
-------------------

Ein funktionsfähiger IoT-Prototyp soll die Zustände beider Fenster
anzeigen und bei Bedarf Warnungen auslösen. Das Projekt ermöglicht
mir, die im IoT-Modul erworbenen Kenntnisse in Sensorik,
Netzwerkkommunikation, Softwareentwicklung und Systemintegration
praktisch anzuwenden.

Die weiterführende Planung ist im :doc:`Initialisierungsbericht <Initialisierung>`
und im :doc:`Konzeptbericht <Konzept>` dokumentiert. Die Termine und
Aufwände in dieser Übersicht sind ursprüngliche Planwerte aus diesen
Berichten, keine nachträglichen Realisierungsnachweise.
