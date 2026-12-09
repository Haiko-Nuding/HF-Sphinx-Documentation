ESP Home mit MQTT verbunden
===========================

.. important::
   ESP mit dem MQTT verbunden und belegen dass er Daten sendet. 

   Auch Code zeigen!

Ausgangslage
------------

Mein ESP32 ``haiko`` war bereits über die native ESPHome API mit Home
Assistant verbunden. Die Sensoren und Aktoren sind in separaten YAML-Dateien
konfiguriert und über ``packages`` in die ``main.yaml`` eingebunden.
Für diese Aufgabe habe ich die bestehende Konfiguration um MQTT erweitert.
Die native API, der Webserver und die bisherigen Packages blieben erhalten.

Vor der Erweiterung war das Gerät im ESPHome Device Builder online. Der
Webserver zeigte unter anderem 22.2 °C Temperatur, 34 % Luftfeuchtigkeit
und 1.79 V am LDR an.

.. figure:: ../../../_static/img/sem4/iot//ESP_Home_mit_MQTT_verbunden/01_esphome_online.png
   :alt: ESPHome Device Builder: haiko ist vor der Erweiterung online.
   :align: center
   :width: 60%

   ESPHome Device Builder: haiko ist vor der Erweiterung online.

.. figure:: ../../../_static/img/sem4/iot//ESP_Home_mit_MQTT_verbunden/02_esphome_webserver.png
   :alt: Webserver vor der MQTT-Erweiterung mit Sensorwerten und LED-Zuständen.
   :align: center
   :width: 60%

   Webserver vor der MQTT-Erweiterung mit Sensorwerten und LED-Zuständen.

Systemumgebung
--------------

.. list-table:: Verwendete Komponenten und Einstellungen
   :header-rows: 1
   :widths: 45 55

   * - Parameter
     - Wert
   * - Mikrocontroller
     - ESP32 (esp32dev, Arduino-Framework)
   * - Gerätename
     - ``haiko``
   * - ESPHome-Version
     - 2026.10.1
   * - IP-Adresse des ESP32 nach der Installation
     - ``172.20.10.12``
   * - MQTT-Broker
     - Mosquitto in Home Assistant (Version 7.1.3)
   * - IP-Adresse des Brokers
     - ``172.20.10.14``
   * - MQTT-Port
     - 1883 (unverschlüsselt, lokales Testnetz)
   * - MQTT-Benutzer
     - ``mqtt_user``
   * - MQTT-Client zur Kontrolle
     - MQTT Explorer auf Windows

Die IP-Adressen entsprechen dem Testnetz zum Zeitpunkt der Durchführung.
Die MQTT-Kommunikation läuft vom ESP32 über WLAN zum Mosquitto Broker.
MQTT Explorer empfängt die Nachrichten vom Broker und zeigt die Topics
und deren Werte an.

MQTT-Zugangsdaten hinterlegen
-----------------------------

Im ESPHome Device Builder habe ich unter Secrets drei zusätzliche
Einträge in der bestehenden ``secrets.yaml`` angelegt:

.. code-block:: yaml

   mqtt_broker: "172.20.10.14"
   mqtt_user: "mqtt_user"
   mqtt_password: "<PASSWORT>"

``<PASSWORT>`` ist hier absichtlich ein Platzhalter. Das tatsächliche
Passwort wird nicht dokumentiert. Die bestehenden WLAN- und Webserver-Secrets
wurden beibehalten. In der main.yaml werden die Werte mit ``!secret`` referenziert.

.. figure:: ../../../_static/img/sem4/iot//ESP_Home_mit_MQTT_verbunden/03_mqtt_secrets.png
   :alt: MQTT-Secrets mit ausgeblendeten Werten.
   :align: center
   :width: 60%

   MQTT-Secrets mit ausgeblendeten Werten.

Erweiterung der main.yaml
-------------------------

Direkt unterhalb der bestehenden ``api:``-Konfiguration habe ich auf
oberster YAML-Ebene den folgenden Abschnitt ergänzt:

.. code-block:: yaml

   mqtt:
     broker: !secret mqtt_broker
     port: 1883
     username: !secret mqtt_user
     password: !secret mqtt_password
     topic_prefix: ${name}
     discovery: false
     reboot_timeout: 0s

Der Broker und die Anmeldedaten werden aus der secrets.yaml geladen.
``topic_prefix: ${name}`` verwendet den Gerätenamen ``haiko`` als Präfix
für die Standard-Topics. Durch ``discovery: false`` werden keine
zusätzlichen MQTT-Entitäten über Discovery in Home Assistant angekündigt.
Die Sensorzustände werden trotzdem über MQTT publiziert.
``reboot_timeout: 0s`` deaktiviert den MQTT-bedingten Neustart bei fehlender
Broker-Verbindung. Die Einstellungen der nativen API bleiben unverändert.

Die vollständige verwendete main.yaml befindet sich am Ende dieses Beitrags.

.. figure:: ../../../_static/img/sem4/iot//ESP_Home_mit_MQTT_verbunden/04_mqtt_code.png
   :alt: Ergänzter MQTT-Abschnitt in main.yaml.
   :align: center
   :width: 60%

   Ergänzter MQTT-Abschnitt in main.yaml.

Validierung und Installation
----------------------------

Nach dem Speichern habe ich im Gerätemenü von haiko die Funktion
Validieren ausgeführt. ESPHome bestätigte die Gültigkeit der Konfiguration
mit folgender Meldung:

.. code-block:: text

   INFO Configuration is valid!

.. figure:: ../../../_static/img/sem4/iot//ESP_Home_mit_MQTT_verbunden/05_esphome_validate.png
   :alt: Erfolgreiche Validierung der ESPHome-Konfiguration.
   :align: center
   :width: 60%

   Erfolgreiche Validierung der ESPHome-Konfiguration.

Anschliessend habe ich die Firmware drahtlos per OTA installiert.
Die Kompilierung war erfolgreich. Das Protokoll zeigte 29.5 % RAM- und
55.6 % Flash-Auslastung. Der Device Builder verband sich für die
IP-Ermittlung zunächst selbst mit dem MQTT-Broker. Diese Meldung allein
war noch kein Nachweis der MQTT-Verbindung des ESP32.

.. figure:: ../../../_static/img/sem4/iot//ESP_Home_mit_MQTT_verbunden/06_esphome_compile.png
   :alt: Erfolgreiche Kompilierung und anschliessende MQTT-IP-Ermittlung durch den Device Builder.
   :align: center
   :width: 60%

   Erfolgreiche Kompilierung und anschliessende MQTT-IP-Ermittlung durch den Device Builder.

Nach der Installation zeigte das Geräteprotokoll die neue Firmware mit
Kompilierzeit 10.12.2026, 00:08:04 Uhr (+0100). Die native API war über
``172.20.10.12`` erreichbar. Eine zusätzliche OTA-Zieladresse musste
nicht konfiguriert werden.

Die MQTT-Komponente des ESP32 selbst meldete:

.. code-block:: text

   [00:13:44.187][I][mqtt:312]: Connecting
   [00:13:44.219][I][mqtt:353]: Connected

Im selben Log wurden unter anderem 25.8 °C Temperatur, 28 %
Luftfeuchtigkeit und -41 dBm WLAN-Signal angezeigt. Eine Warnung über
109 ms Verarbeitungszeit der MQTT-Komponente war sichtbar. Sie hat die
anschliessend beobachtete Datenübertragung nicht verhindert.

.. figure:: ../../../_static/img/sem4/iot//ESP_Home_mit_MQTT_verbunden/07_esphome_mqtt_log.png
   :alt: Neue Firmware auf haiko: MQTT Connected und laufende Sensorwerte im Geräteprotokoll.
   :align: center
   :width: 60%

   Neue Firmware auf haiko: MQTT Connected und laufende Sensorwerte im Geräteprotokoll.

Nachweis der empfangenen MQTT-Daten
-----------------------------------

Zur Kontrolle habe ich MQTT Explorer mit dem bereits eingerichteten
Mosquitto Broker verbunden. Unter dem Präfix ``haiko`` erschien der
Status ``online``. Im Bereich ``haiko/sensor`` wurden neun Sensor-Topics
angezeigt. Auch die Bereiche ``binary_sensor``, ``switch`` und ``select``
waren sichtbar.

.. list-table:: Empfangene Sensornachrichten im ersten MQTT-Explorer-Screenshot
   :header-rows: 1
   :widths: 70 30

   * - Topic unter ``haiko/sensor/``
     - Nachrichten
   * - ``sensor_dht_temperature``
     - 113
   * - ``sensor_dht_humidity``
     - 113
   * - ``analog_sensor``
     - 4
   * - ``ntc``
     - 4
   * - ``ldr``
     - 4
   * - ``voltage``
     - 4
   * - ``wifi_signal_dbm``
     - 113
   * - ``wifi_signal_percent``
     - 113
   * - ``uptime_sensor``
     - 23

Die Zähler sind Momentaufnahmen aus MQTT Explorer und steigen bei neuen
Nachrichten an.

.. figure:: ../../../_static/img/sem4/iot//ESP_Home_mit_MQTT_verbunden/08_mqtt_sensoren.png
   :alt: Empfangene MQTT-Nachrichten der neun Sensoren sowie weitere Komponenten.
   :align: center
   :width: 60%

   Empfangene MQTT-Nachrichten der neun Sensoren sowie weitere Komponenten.

Temperaturmessung
-----------------

Durch Aufklappen des Temperatur-Topics konnte ich den empfangenen
Messwert von 26.3 °C ablesen.

.. code-block:: text

   Topic:   haiko/sensor/sensor_dht_temperature/state
   Payload: 26.3

Damit konnte ich einen konkreten Messwert des ESP32 im externen
MQTT-Client nachweisen.

.. figure:: ../../../_static/img/sem4/iot//ESP_Home_mit_MQTT_verbunden/09_mqtt_temperatur.png
   :alt: Empfangener Temperaturwert 26.3 im state-Topic.
   :align: center
   :width: 60%

   Empfangener Temperaturwert 26.3 im state-Topic.

Live-Test mit dem LDR
---------------------

Als zusätzlichen Test habe ich den Verlauf des Lichtsensors in MQTT
Explorer überprüft. Der LDR-Messwert änderte sich vom vorherigen Wert
1.82 V auf 2.56 V. Die Änderung beträgt somit 0.74 V.

.. code-block:: text

   Topic:              haiko/sensor/ldr/state
   Vorheriger Payload: 1.82
   Neuer Payload:      2.56
   QoS:                0
   Empfang:            10.12.2026 00:19:42

Das Verlaufsdiagramm zeigt mehrere empfangene Werte und den Anstieg beim
letzten Messpunkt. Damit ist nicht nur ein einzelner Zustand, sondern
auch die laufende Aktualisierung des Sensorwerts über MQTT nachgewiesen.
Der LDR-Wert ist eine Spannung und keine kalibrierte Beleuchtungsstärke
in Lux.

.. figure:: ../../../_static/img/sem4/iot//ESP_Home_mit_MQTT_verbunden/10_mqtt_ldr_live_test.png
   :alt: LDR-Messwertänderung von 1.82 V auf 2.56 V mit Verlauf in MQTT Explorer.
   :align: center
   :width: 60%

   LDR-Messwertänderung von 1.82 V auf 2.56 V mit Verlauf in MQTT Explorer.

Fazit
-----

Die Erweiterung des ESP32 um MQTT war erfolgreich. Die bestehende native
API wurde beibehalten. Der ESP32 konnte sich mit Mosquitto verbinden,
und in MQTT Explorer wurden die Sensorzustände und deren Aktualisierung
sichtbar. Die Anforderung, den ESP über MQTT zu verbinden, den Datenversand
nachzuweisen und den verwendeten Code zu zeigen, ist damit erfüllt.

Für die nächste Aufgabe stehen die MQTT-Topics als Grundlage für Node-RED
zur Verfügung. Das Schalten der LEDs über MQTT wird dort separat getestet.

Quelle
------

* `ESPHome – MQTT Client Component <https://esphome.io/components/mqtt/>`_
* Eigene Konfiguration, Geräteprotokolle und Screenshots vom 10.12.2026
  (lokale Zeit).

Vollständiger Programmcode (main.yaml)
--------------------------------------

Die folgende main.yaml entspricht der verwendeten Konfiguration.
Die über ``!include`` referenzierten Package-Dateien gehören weiterhin
zum bestehenden ESPHome-Projekt; sie wurden für die MQTT-Erweiterung
nicht geändert. Die tatsächlichen Secret-Werte sind nicht enthalten.

.. code-block:: yaml
   :linenos:

   substitutions:
     name: haiko #My not be longer then 10 letters
     ssid: !secret ssid
     ssid_pass: !secret ssid_pass
     webserver_user: !secret webserver_user
     webserver_pass: !secret webserver_pass
     fallback_pass: !secret fallback_pass

     #static_ip: 10.130.1.21
     #gateway: 10.130.1.1
     #subnet: 255.255.255.0


   # Basic configuration for an ESP32 device
   esphome:
     name: ${name}
     friendly_name: ${name}


   # Hardware configuration
   esp32:
     board: esp32dev
     framework:
       type: arduino


   # Enable Home Assistant API
   api:

   # MQTT Broker connection
   mqtt:
     broker: !secret mqtt_broker
     port: 1883
     username: !secret mqtt_user
     password: !secret mqtt_password
     topic_prefix: ${name}
     discovery: false
     reboot_timeout: 0s



   # Enable over-the-air updates
   ota:
     - platform: esphome


   wifi:
     ssid: ${ssid}
     password: ${ssid_pass}

     ap:
       ssid: ESPHome ${name}
       password: ${fallback_pass}


   captive_portal:


   # Enable logging
   logger:
     level: INFO
     #level: VERBOSE


   web_server:
     port: 80
     auth:
       username: ${webserver_user}
       password: ${webserver_pass}


   time:
     - platform: sntp
       id: sntp_time
       timezone: Europe/Zurich
       servers:
         - 0.pool.ntp.org
         - 1.pool.ntp.org
         - 2.pool.ntp.org


   # I2C Config
   i2c:

     # ESP8266
     #sda: 4
     #scl: 5

     # ESP32
     sda: 21
     scl: 22
     scan: True
     id: bus_a


   packages:

     # Include the remote receiver configuration
     #ir: !include ir_remote_receiver.yaml


     # Include the DHT sensor configuration
     dht: !include dht.yaml


     # Include the BMP280 sensor configuration
     #bmp280: !include bmp280.yaml


     # Include the ADC sensor configuration
     adc: !include adc.yaml


     # Include the TM1637 display configuration
     tm1637: !include tm1637.yaml


     # Include the WiFi signal sensor configuration
     wifi_signal: !include wifi_signal.yaml


     # Include the buzzer configuration
     rtttl: !include buzzer.yaml


     # Include the button configuration
     button: !include button.yaml


     # Include the LED configuration
     led: !include led.yaml


     # Include the select configuration
     select: !include select.yaml


     # Include the startup configuration
     startup: !include startup.yaml


     # Include my custom Self-Destruct LED sequence
     self_destruct: !include self_destruct.yaml


     # Temperatursteuerung verwendet ebenfalls die LEDs.
     # Deshalb ist sie während der WiFi-Anzeige deaktiviert.
     #temperature_led: !include temperature_led.yaml


     # Eigene Idee 2:
     # WiFi-Signalqualität mit vier LEDs anzeigen
     wifi_quality: !include wifi_quality.yaml


     # LCD is not used with my current hardware setup
     #lcd: !include lcd_pcf8574.yaml


     # Include the FastLED configuration
     #fastled: !include fastled.yaml

