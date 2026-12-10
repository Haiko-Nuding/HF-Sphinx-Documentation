Sensoren im Dashboard
=====================

.. important::
   Die Sensoren werden im Dashboard des HA angezeigt und die LEDs sind schaltbar und schaltbar. (Via Node Red, nicht der HA default!)

Ausgangslage und Ziel
---------------------

Für diese Aufgabe habe ich mit Node-RED ein eigenes IoT-Dashboard für
meinen ESP32 ``haiko`` erstellt. Die Messwerte werden über MQTT empfangen.
Die vier LEDs des Boards werden über das Dashboard bedient; ihre Zustände
werden ebenfalls über MQTT zurückgemeldet. Ich verwende FlowFuse Dashboard
2.0 in der Node-RED-App von Home Assistant und nicht die standardmässigen
Home-Assistant-Bedienelemente.

.. code-block:: text

   ESP32 haiko <--> Mosquitto <--> Node-RED <--> FlowFuse Dashboard
      Sensoren       Broker         Flows           Browser
      LED1–LED4

Dashboard 2.0 und Flow vorbereiten
----------------------------------

Unter der Palettenverwaltung von Node-RED habe ich überprüft, ob das
Paket ``@flowfuse/node-red-dashboard`` vorhanden ist. Es war bereits
in der Version 1.39.0 installiert. Eine zusätzliche Installation war
somit nicht erforderlich. Für die Aufgabe habe ich einen eigenen Flow
mit dem Namen ``IoT Dashboard`` angelegt. Der bisherige Hallo-Welt-Flow
bleibt separat bestehen.

.. figure:: ../../../_static/img/sem4/iot//Sensoren_im_Dashboard/01_dashboard_paket.png
   :alt: Installiertes FlowFuse Dashboard 2.0 in der Palettenverwaltung.
   :align: center
   :width: 60%

   Installiertes FlowFuse Dashboard 2.0 in der Palettenverwaltung.

.. figure:: ../../../_static/img/sem4/iot//Sensoren_im_Dashboard/02_neuer_flow.png
   :alt: Neuer Flow IoT Dashboard im Node-RED-Editor.
   :align: center
   :width: 60%

   Neuer Flow IoT Dashboard im Node-RED-Editor.

MQTT-Verbindung zu Mosquitto
----------------------------

Für die Verbindung habe ich einen MQTT-in-Node eingefügt und eine
Broker-Konfiguration mit dem Namen ``Mosquitto HA`` erstellt. Da Node-RED
und Mosquitto als Apps auf demselben Home Assistant laufen, verwende ich
hier den internen Hostnamen ``core-mosquitto`` anstelle der IP-Adresse.
Im Reiter Sicherheit werden die MQTT-Zugangsdaten hinterlegt. Das Passwort
wird nicht in der Dokumentation veröffentlicht.

.. list-table:: Broker-Konfiguration
   :header-rows: 1
   :widths: 35 65

   * - Einstellung
     - Wert
   * - Name
     - Mosquitto HA
   * - Server
     - ``core-mosquitto``
   * - Port
     - 1883
   * - Client-ID
     - ``nodered-haiko``
   * - Protokoll
     - MQTT 3.1.1
   * - Keep-Alive
     - 60 Sekunden
   * - Clean Session
     - Aktiviert
   * - TLS
     - Deaktiviert (lokales Testnetz)

.. figure:: ../../../_static/img/sem4/iot//Sensoren_im_Dashboard/03_mqtt_broker.png
   :alt: Konfiguration der Verbindung zum Mosquitto-Broker.
   :align: center
   :width: 60%

   Konfiguration der Verbindung zum Mosquitto-Broker.

Erster Sensortest mit der Raumtemperatur
----------------------------------------

Im MQTT-in-Node habe ich das Topic
``haiko/sensor/sensor_dht_temperature/state`` abonniert. Der QoS-Wert ist
0 und die Ausgabe auf Auto-Erkennung eingestellt. Zuerst habe ich den
Node mit einem Debug-Node verbunden und den Flow über Übernahme (deploy)
aktiviert. Die Debug-Ausgabe zeigte den Temperaturwert 27 als Zahl.
Damit war der Empfang der ESP32-Messwerte in Node-RED nachgewiesen.

.. figure:: ../../../_static/img/sem4/iot//Sensoren_im_Dashboard/04_temperatur_mqtt.png
   :alt: MQTT-in-Node mit dem State-Topic des DHT-Temperatursensors.
   :align: center
   :width: 60%

   MQTT-in-Node mit dem State-Topic des DHT-Temperatursensors.

.. figure:: ../../../_static/img/sem4/iot//Sensoren_im_Dashboard/05_temperatur_debug.png
   :alt: Erfolgreiche MQTT-Verbindung und empfangener Temperaturwert 27.
   :align: center
   :width: 60%

   Erfolgreiche MQTT-Verbindung und empfangener Temperaturwert 27.

Dashboard aufbauen
------------------

Für die grafische Darstellung habe ich einen Gauge-Node aus Dashboard 2
hinzugefügt und mit dem bestehenden Temperatur-MQTT-Node verbunden.
Der Messwert wird direkt aus ``msg.payload`` übernommen. Da die
Auto-Erkennung die numerischen Messwerte bereits als Zahlen liefert,
war in meinem Flow kein zusätzlicher Function-Node erforderlich.

Die Temperaturanzeige ist ein Halb-Messgerät mit Nadel, einer Grösse von
3 × 3, einer Skala von 0 bis 50 °C und Farbsegmenten ab 0, 25 und 30 °C.
Sie befindet sich in der Gruppe Raumklima. Die Dashboard-Seite heisst
Übersicht und hat den Pfad ``/uebersicht``. Der Dashboard-Basispfad ist
``/dashboard``. Der eigene Name ist im Dashboard-Header ersichtlich.

.. figure:: ../../../_static/img/sem4/iot//Sensoren_im_Dashboard/06_temperatur_gauge.png
   :alt: Gauge-Konfiguration mit Temperaturbereich, Farbsegmenten und Einheit.
   :align: center
   :width: 60%

   Gauge-Konfiguration mit Temperaturbereich, Farbsegmenten und Einheit.

.. figure:: ../../../_static/img/sem4/iot//Sensoren_im_Dashboard/07_dashboard_seite.png
   :alt: Konfiguration der Dashboard-Seite Übersicht.
   :align: center
   :width: 60%

   Konfiguration der Dashboard-Seite Übersicht.

.. figure:: ../../../_static/img/sem4/iot//Sensoren_im_Dashboard/08_dashboard_name.png
   :alt: Dashboard-Name mit persönlicher Kennzeichnung und Header-Einstellung.
   :align: center
   :width: 60%

   Dashboard-Name mit persönlicher Kennzeichnung und Header-Einstellung.

.. figure:: ../../../_static/img/sem4/iot//Sensoren_im_Dashboard/09_temperatur_flow.png
   :alt: Temperatur-MQTT-Node mit Debug- und Gauge-Ausgang.
   :align: center
   :width: 60%

   Temperatur-MQTT-Node mit Debug- und Gauge-Ausgang.

Troubleshooting – Dashboard meldet 404
--------------------------------------

Beim Öffnen des Dashboards über den Link in Node-RED erschien zunächst
``404: Not Found``. Die aufgerufene Adresse enthielt keinen Port für
den direkten Zugriff auf Node-RED.

.. figure:: ../../../_static/img/sem4/iot//Sensoren_im_Dashboard/10_dashboard_404.png
   :alt: Fehler 404 beim Aufruf des Dashboard-Links ohne Node-RED-Port.
   :align: center
   :width: 60%

   Fehler 404 beim Aufruf des Dashboard-Links ohne Node-RED-Port.

Mit der folgenden Adresse konnte ich das Dashboard erfolgreich öffnen:

.. code-block:: text

   http://172.20.10.14:1880/endpoint/dashboard/uebersicht

Die Portnummer 1880 ist in meinem Aufbau für den direkten Zugriff auf
Node-RED erforderlich. Anschliessend zeigte die erste Gauge den
Temperaturwert 27 °C an.

.. figure:: ../../../_static/img/sem4/iot//Sensoren_im_Dashboard/11_dashboard_temperatur.png
   :alt: Erfolgreicher direkter Dashboard-Aufruf mit Temperaturanzeige.
   :align: center
   :width: 60%

   Erfolgreicher direkter Dashboard-Aufruf mit Temperaturanzeige.

Alle neun numerischen Messwerte anzeigen
----------------------------------------

Nach dem erfolgreichen Temperaturtest habe ich die MQTT- und Gauge-Nodes
als Vorlage verwendet und für die weiteren Messwerte jeweils das Topic,
den Namen, den Anzeigebereich und die Einheit angepasst. Die Betriebszeit
zeige ich über einen Text-Node in Sekunden an.

.. code-block:: text

   MQTT in --> ui-gauge
           +-> Debug (nur Temperatur)

   Uptime MQTT --> ui-text

Die vier analogen Messwerte werden in Volt dargestellt. Beim LDR handelt
es sich um die gemessene Spannung, nicht um einen kalibrierten Lux-Wert.
Auch der NTC wird als Sensorspannung und nicht als Temperatur angezeigt.

.. list-table:: MQTT-Topics und Anzeigebereiche
   :header-rows: 1
   :widths: 25 50 25

   * - Messwert
     - State-Topic
     - Anzeige
   * - Raumtemperatur
     - ``haiko/sensor/sensor_dht_temperature/state``
     - 0 bis 50 °C
   * - Luftfeuchtigkeit
     - ``haiko/sensor/sensor_dht_humidity/state``
     - 0 bis 100 %
   * - Analog Sensor
     - ``haiko/sensor/analog_sensor/state``
     - 0 bis 3.3 V
   * - Lichtsensor (LDR)
     - ``haiko/sensor/ldr/state``
     - 0 bis 3.3 V
   * - NTC Sensorspannung
     - ``haiko/sensor/ntc/state``
     - 0 bis 3.3 V
   * - Spannung (Voltage)
     - ``haiko/sensor/voltage/state``
     - 0 bis 3.3 V
   * - WLAN-Signalstärke
     - ``haiko/sensor/wifi_signal_dbm/state``
     - -100 bis -30 dBm
   * - WLAN-Signalqualität
     - ``haiko/sensor/wifi_signal_percent/state``
     - 0 bis 100 %
   * - Betriebszeit (Sekunden)
     - ``haiko/sensor/uptime_sensor/state``
     - Text, Sekunden

.. figure:: ../../../_static/img/sem4/iot//Sensoren_im_Dashboard/12_raumklima.png
   :alt: Erweiterung des Dashboards um die Luftfeuchtigkeit.
   :align: center
   :width: 60%

   Erweiterung des Dashboards um die Luftfeuchtigkeit.

.. figure:: ../../../_static/img/sem4/iot//Sensoren_im_Dashboard/13_weitere_sensoren.png
   :alt: Vier zusätzliche analoge Messwerte und Raumklima.
   :align: center
   :width: 60%

   Vier zusätzliche analoge Messwerte und Raumklima.

.. figure:: ../../../_static/img/sem4/iot//Sensoren_im_Dashboard/14_alle_sensoren_dashboard.png
   :alt: Alle neun Messwerte in drei Dashboard-Gruppen.
   :align: center
   :width: 60%

   Alle neun Messwerte in drei Dashboard-Gruppen.

.. figure:: ../../../_static/img/sem4/iot//Sensoren_im_Dashboard/15_alle_sensoren_flow.png
   :alt: Node-RED-Flow mit acht Gauge-Nodes und einer Textanzeige.
   :align: center
   :width: 60%

   Node-RED-Flow mit acht Gauge-Nodes und einer Textanzeige.

LED-Steuerung vorbereiten
-------------------------

Im MQTT Explorer habe ich die State-Topics der vier LEDs kontrolliert.
Die vier GPIO-Schalter waren bereits in meiner ESPHome-Datei ``led.yaml``
vorhanden.

.. figure:: ../../../_static/img/sem4/iot//Sensoren_im_Dashboard/30_mqtt_explorer_led_topics.png
   :alt: MQTT Explorer mit den vier LED-State-Topics.
   :align: center
   :width: 60%

   MQTT Explorer mit den vier LED-State-Topics.

Bei der Kontrolle meiner bisherigen ESPHome-Konfiguration stellte sich
heraus, dass ``wifi_quality.yaml`` alle zwei Sekunden die vier LEDs
zur Anzeige der WLAN-Signalqualität neu setzt. Dadurch würde ein
manueller Schaltbefehl möglicherweise direkt wieder überschrieben.
Ich habe deshalb nur die Einbindung dieser Automatisierung in
``main.yaml`` auskommentiert. Die ursprüngliche Datei bleibt erhalten.

.. code-block:: yaml

   # Eigene Idee 2:
   # WiFi-Signalqualität mit vier LEDs anzeigen
   # Vorübergehend deaktiviert für Node-RED LED-Steuerung
   #wifi_quality: !include wifi_quality.yaml

Die geänderte Konfiguration habe ich gespeichert, validiert und über OTA
auf dem ESP32 installiert. Die MQTT-Konfiguration, LED-GPIO-Schalter und
WLAN-Signalmessung blieben unverändert. Für diese Änderung liegt kein
separater Installations-Screenshot vor; der nachfolgende Funktionstest
belegt die funktionsfähige Steuerung.

Die GPIO-Zuordnung aus meiner bestehenden ``led.yaml`` lautet:

.. list-table:: LEDs des ESP32
   :header-rows: 1
   :widths: 30 35 35

   * - LED
     - Farbe
     - GPIO
   * - LED1
     - Rot
     - GPIO25
   * - LED2
     - Grün
     - GPIO14
   * - LED3
     - Blau
     - GPIO13
   * - LED4
     - Orange
     - GPIO12

LED1 über Node-RED schalten
---------------------------

Für die erste LED habe ich drei Nodes angelegt. Ein MQTT-in-Node
empfängt den Zustand, der Dashboard-Switch zeigt ihn an und ermöglicht
die Bedienung. Ein MQTT-out-Node versendet den Schaltbefehl.

.. code-block:: text

   LED1 Status MQTT --> LED1 Schalter --> LED1 Befehl MQTT
       mqtt in            ui-switch          mqtt out

Der Schalter wurde in der neuen Gruppe LED-Steuerung platziert. Die
Ein- und Aus-Nutzlasten sind die Strings ``ON`` und ``OFF``. Passthrough
ist deaktiviert und der Indikator auf den Eingang eingestellt. Dadurch
werden die Rückmeldungen des ESP32 angezeigt, ohne automatisch neue
Schaltbefehle auszulösen. Der MQTT-Ausgang verwendet QoS 0 und Retain
false, damit der Befehl nicht als Retained Message gespeichert wird.

.. figure:: ../../../_static/img/sem4/iot//Sensoren_im_Dashboard/31_led1_switch_oben.png
   :alt: Dashboard-Switch mit der Gruppe LED-Steuerung und deaktiviertem Passthrough.
   :align: center
   :width: 60%

   Dashboard-Switch mit der Gruppe LED-Steuerung und deaktiviertem Passthrough.

.. figure:: ../../../_static/img/sem4/iot//Sensoren_im_Dashboard/32_led1_switch_payload.png
   :alt: Schalter mit String-Nutzlasten ON und OFF sowie Eingang als Indikator.
   :align: center
   :width: 60%

   Schalter mit String-Nutzlasten ON und OFF sowie Eingang als Indikator.

.. figure:: ../../../_static/img/sem4/iot//Sensoren_im_Dashboard/33_node_red_led1_flow.png
   :alt: Erster LED-Flow mit verbundenen MQTT-Nodes.
   :align: center
   :width: 60%

   Erster LED-Flow mit verbundenen MQTT-Nodes.

.. figure:: ../../../_static/img/sem4/iot//Sensoren_im_Dashboard/34_dashboard_led1.png
   :alt: Dashboard mit erstem LED-Schalter und weiterhin aktiven Messwertanzeigen.
   :align: center
   :width: 60%

   Dashboard mit erstem LED-Schalter und weiterhin aktiven Messwertanzeigen.

LED2, LED3 und LED4 ergänzen
----------------------------

Nachdem die erste LED über Node-RED erfolgreich geschaltet werden konnte,
habe ich die drei Nodes kopiert und für LED2, LED3 und LED4 die Namen,
Beschriftungen sowie die jeweiligen Topics angepasst. Alle vier Schalter
verwenden dieselbe Gruppe und die Grösse 3 × 1.

.. list-table:: MQTT-Topics der LED-Steuerung
   :header-rows: 1
   :widths: 12 44 44

   * - LED
     - Status (Subscribe)
     - Befehl (Publish)
   * - LED1
     - ``haiko/switch/led1/state``
     - ``haiko/switch/led1/command``
   * - LED2
     - ``haiko/switch/led2/state``
     - ``haiko/switch/led2/command``
   * - LED3
     - ``haiko/switch/led3/state``
     - ``haiko/switch/led3/command``
   * - LED4
     - ``haiko/switch/led4/state``
     - ``haiko/switch/led4/command``

.. figure:: ../../../_static/img/sem4/iot//Sensoren_im_Dashboard/36_node_red_alle_leds_flow.png
   :alt: Vollständiger Dashboard-Flow mit Sensoren und vier LED-Steuerungen.
   :align: center
   :width: 60%


   Vollständiger Dashboard-Flow mit Sensoren und vier LED-Steuerungen.

Funktionsnachweis und Ergebnis
------------------------------

Nach dem Deploy konnte ich alle vier LEDs über das Node-RED-Dashboard
ein- und ausschalten. Die Schalterzustände stimmen mit den in Node-RED
angezeigten Rückmeldungen überein. Im folgenden Screenshot ist LED4
eingeschaltet; LED1, LED2 und LED3 sind ausgeschaltet. Die neun Messwerte
werden weiterhin angezeigt. Mein Name ist oben im Dashboard sichtbar.

.. figure:: ../../../_static/img/sem4/iot//Sensoren_im_Dashboard/35_dashboard_alle_leds.png
   :alt: Fertiges Node-RED-Dashboard mit neun Messwerten und vier LED-Schaltern.
   :align: center
   :width: 60%

   Fertiges Node-RED-Dashboard mit neun Messwerten und vier LED-Schaltern.

.. list-table:: Messwerte im abschliessenden Screenshot
   :header-rows: 1
   :widths: 55 45

   * - Anzeige
     - Messwert
   * - Raumtemperatur
     - 27 °C
   * - Luftfeuchtigkeit
     - 23 %
   * - Analog Sensor
     - 2.62 V
   * - Lichtsensor (LDR)
     - 1.13 V
   * - NTC Sensorspannung
     - 2.28 V
   * - Spannung (Voltage)
     - 0.14 V
   * - WLAN-Signalstärke
     - -37 dBm
   * - WLAN-Signalqualität
     - 100 %
   * - Betriebszeit
     - 1123 s

Das Dashboard läuft als eigene Weboberfläche der Node-RED-App auf
meinem Home Assistant. Es wird über den direkten HTTP-Link im Browser
aufgerufen. Eine zusätzliche Einbettung als Webseiten-Dashboard in der
Home-Assistant-Seitenleiste habe ich nicht durchgeführt. Damit sind
Sensoranzeige und LED-Steuerung über Node-RED nachgewiesen; falls eine
Einbettung in die native HA-Oberfläche ausdrücklich verlangt wird,
ist dieser Teil noch offen.

.. note::
   Die direkte HTTP-Verbindung und MQTT ohne TLS sind für das lokale
   Testnetz eingerichtet. Die Dienste sollen nicht ungeschützt im
   Internet freigegeben werden.

Vollständiger Node-RED-Flow (JSON)
----------------------------------

Über das Export-Menü von Node-RED habe ich den Flow als JSON exportiert.
Der folgende Export enthält den Dashboard-Flow mit seinen zugehörigen
Konfigurations-Nodes. Der frühere Hallo-Welt-Test ist nicht enthalten.
Die Node-Einstellungen wurden unverändert übernommen.

Der Flow kann als JSON heruntergeladen und in Node-RED importiert werden.
Voraussetzung sind FlowFuse Dashboard 2.0, ein erreichbarer MQTT-Broker
und die entsprechenden ESPHome-Topics. Nach einem Import müssen die
MQTT-Zugangsdaten im Broker-Node erneut eingetragen und die Verbindung
überprüft werden. Bei einer weiteren Instanz muss die MQTT-Client-ID
gegebenenfalls angepasst werden, damit sie eindeutig bleibt.

:download:`iot_dashboard_flow.json <../../../_static/code/Sensoren_im_Dashboard/iot_dashboard_flow.json>`

.. literalinclude:: ../../../_static/code/Sensoren_im_Dashboard/iot_dashboard_flow.json
   :language: json
   :linenos:

Quellen
-------

* Modulunterlagen, Kapitel 8: Node Red.
* Eigene ESPHome-Konfiguration, Node-RED-Export und Screenshots vom 10.12.2026.
