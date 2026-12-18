Projektplanung – Smart Window
=============================

:Autor: Haiko Nuding
:Modul: IoT – Semester 04
:Lieferobjekt: Projektplanung (09B)
:Geplanter Abgabetermin: 23.10.2026

Projektidee
-----------

Ich öffne die Fenster in meinem Zimmer regelmässig zum Lüften.
Dabei kann es vorkommen, dass ich am Abend vergesse, sie wieder
zu schliessen. Besonders in der kalten Jahreszeit kann dadurch
die Raumtemperatur unnötig sinken.

Mit **Smart Window** möchte ich ein IoT-System entwickeln, das
den Zustand meiner beiden Fenster und die Raumtemperatur überwacht.
Bei Bedarf soll ich eine Erinnerung oder Warnung auf meinem
Smartphone erhalten.

Projektziele
------------

* Zwei Fenster unabhängig voneinander überwachen.
* Die aktuelle Raumtemperatur erfassen und anzeigen.
* Bei offenen Fenstern am Abend eine Erinnerung erhalten.
* Bei zu tiefer Raumtemperatur und offenem Fenster gewarnt werden.
* Die Einstellungen und Sensorwerte übersichtlich darstellen.

Die Fenster und die Heizung sollen nicht automatisch gesteuert
werden. Das System dient ausschliesslich der Überwachung.

Geplanter Lösungsansatz
-----------------------

Ich möchte die Fenster mit magnetischen Kontakten ausstatten und
einen Temperatursensor im Raum einsetzen. Ein Mikrocontroller,
beispielsweise ein ESP32, soll die Sensordaten erfassen und über
WLAN an meine bestehende Home-Assistant-Installation übertragen.

Die genaue Hardware, die Warnbedingungen und die Umsetzung der
Benachrichtigungen werde ich im weiteren Projektverlauf festlegen.

Geplanter Ablauf
----------------

#. Projektidee ausarbeiten und den Umfang festlegen.
#. Benötigte Hardware auswählen und den Aufbau planen.
#. Sensoren beschaffen und einen Prototyp erstellen.
#. Sensordaten einbinden und die Warnfunktionen entwickeln.
#. Das System testen, dokumentieren und präsentieren.

Rahmenbedingungen
-----------------

Home Assistant, Computer, Smartphone und WLAN sind bereits vorhanden.
Die zusätzliche Hardware werde ich selbst beschaffen. Das Projekt
soll im verfügbaren Zeitrahmen des IoT-Moduls umsetzbar bleiben.

Erwartetes Ergebnis
-------------------

Am Ende möchte ich einen funktionsfähigen Prototyp besitzen,
der mir anzeigt, welche Fenster geöffnet sind, und mich bei
Bedarf warnt. Gleichzeitig möchte ich praktische Erfahrungen
mit Sensoren, Mikrocontrollern und vernetzten IoT-Systemen sammeln.
