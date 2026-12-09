MQTT Server einrichten
======================

.. important::
   Einen MQTT Server eingerichtet zum Beispiel in HA 

Ausgangslage und Ziel
---------------------

Für diese Aufgabe habe ich den MQTT-Broker Mosquitto auf meinem bestehenden
Home Assistant eingerichtet. Home Assistant OS läuft in einer virtuellen
Maschine in Oracle VirtualBox. Ziel war es, einen funktionsfähigen MQTT-Server
zu betreiben und den Nachrichtenaustausch sowohl innerhalb von Home Assistant
als auch mit einem externen MQTT-Client nachzuweisen.

Installation des Mosquitto Brokers
----------------------------------

Unter Einstellungen → Apps → App-Store habe ich nach ``Mosquitto broker``
gesucht, die App installiert und gestartet. Anschliessend habe ich den
automatischen Start beim Systemstart und den Watchdog aktiviert. Dadurch
startet der Broker zusammen mit Home Assistant und wird bei einem Absturz
automatisch neu gestartet.

Die installierte App hat die Version 7.1.3. Der Status «Wird ausgeführt»
zeigt, dass der Broker gestartet ist.

.. figure:: ../../../_static/img/sem4/iot/MQTT_Server_einrichten/01_mosquitto_broker.png
   :alt: Installierter und laufender Mosquitto Broker
   :align: center
   :width: 60%

   Mosquitto Broker mit aktiviertem Systemstart und Watchdog.

MQTT-Benutzer und Integration
-----------------------------

Für den externen Zugriff habe ich den MQTT-Benutzer ``mqtt_user`` verwendet.
Ein solcher Benutzer kann in Home Assistant unter Einstellungen → Personen →
Benutzer erstellt werden. Das Passwort wird in dieser Dokumentation nicht
veröffentlicht.

Unter Einstellungen → Geräte & Dienste → Integrationen wurde MQTT automatisch
als entdeckte Integration angezeigt. Ich habe auf «Hinzufügen» geklickt und
anschliessend über das Zahnrad des Mosquitto Brokers die MQTT-Konfiguration
geöffnet. Dort wurde der Status «Online» angezeigt. Die Funktionen zum
Veröffentlichen und Abonnieren von Nachrichten waren verfügbar.

.. figure:: ../../../_static/img/sem4/iot/MQTT_Server_einrichten/03_mqtt_integration.png
   :alt: MQTT-Integration mit Status Online
   :align: center
   :width: 60%

   Erfolgreich eingerichtete MQTT-Integration in Home Assistant.

Interner MQTT-Funktionstest
---------------------------

Für den ersten Test habe ich direkt in der MQTT-Konfiguration von Home
Assistant das Topic ``meine_nachricht`` abonniert. Anschliessend habe ich
über «Ein Paket veröffentlichen» eine Nachricht auf demselben Topic gesendet.

.. list-table:: Einstellungen für den internen Test
   :header-rows: 1
   :widths: 35 65

   * - Parameter
     - Wert
   * - Topic
     - ``meine_nachricht``
   * - Payload
     - ``Hallo Welt``
   * - QoS
     - 0
   * - Retain
     - false

Die Nachricht wurde um 23:28 Uhr im aktiven Abonnement angezeigt. Damit
konnte ich nachweisen, dass der Broker die Nachricht entgegennimmt und an
den Subscriber weiterleitet.

.. figure:: ../../../_static/img/sem4/iot/MQTT_Server_einrichten/04_mqtt_interner_test.png
   :alt: Erfolgreicher interner MQTT-Test mit Hallo Welt
   :align: center
   :width: 60%

   Home Assistant veröffentlicht und empfängt die Nachricht «Hallo Welt».

MQTT Explorer einrichten
------------------------

Um den Zugriff von ausserhalb der Home-Assistant-Integration zu testen,
habe ich MQTT Explorer auf meinem Windows-PC installiert. Die Verbindung
habe ich mit folgenden Parametern konfiguriert:

.. list-table:: Verbindungsdaten
   :header-rows: 1
   :widths: 35 65

   * - Einstellung
     - Wert
   * - Verbindungsname
     - Home Assistant MQTT
   * - Broker-IP zum Testzeitpunkt
     - ``172.20.10.14``
   * - Interner Hostname der Broker-App
     - ``core-mosquitto``
   * - Port
     - ``1883``
   * - Protokoll
     - ``mqtt://``
   * - Benutzername
     - ``mqtt_user``
   * - Passwort
     - Nicht veröffentlicht
   * - TLS-Verschlüsselung
     - Deaktiviert

.. figure:: ../../../_static/img/sem4/iot/MQTT_Server_einrichten/05_mqtt_explorer_konfiguration.png
   :alt: Verbindungseinstellungen in MQTT Explorer mit verdecktem Passwort
   :align: center
   :width: 60%

   Konfiguration der Verbindung zum MQTT-Broker.

Nach dem Klick auf «Connect» konnte MQTT Explorer eine Verbindung aufbauen.
Im Topic-Baum wurden bereits die System-Topics unter ``$SYS`` angezeigt.
Dies zeigt, dass der externe Client Nachrichten des Brokers empfangen kann.

.. figure:: ../../../_static/img/sem4/iot/MQTT_Server_einrichten/06_mqtt_explorer_verbunden.png
   :alt: MQTT Explorer mit empfangenen System-Topics
   :align: center
   :width: 60%

   Erfolgreiche Verbindung von MQTT Explorer zum Mosquitto Broker.

.. note::
   Der unverschlüsselte Port 1883 wurde nur für den lokalen Test verwendet.
   Für Verbindungen über nicht vertrauenswürdige Netzwerke sollte MQTT mit
   TLS abgesichert werden. Die IP-Adresse der VM kann sich durch DHCP ändern.

Nachricht von MQTT Explorer an Home Assistant
---------------------------------------------

In Home Assistant blieb das Abonnement des Topics ``meine_nachricht`` aktiv.
In MQTT Explorer habe ich rechts unter «Publish» dasselbe Topic eingetragen,
als Format ``raw`` ausgewählt und die folgende Nachricht veröffentlicht:

.. code-block:: text

   Topic: meine_nachricht
   Payload: Hallo Welt von MQTT Explorer

.. figure:: ../../../_static/img/sem4/iot/MQTT_Server_einrichten/07_mqtt_explorer_publish.png
   :alt: Eingabe der Testnachricht in MQTT Explorer
   :align: center
   :width: 60%

   Nachricht in MQTT Explorer für die Veröffentlichung vorbereiten.

Home Assistant hat die Nachricht um 23:32 Uhr empfangen. Der empfangene
Text stimmt mit dem in MQTT Explorer eingegebenen Text überein. Die
Nachricht wurde mit QoS 0 und ohne Retain empfangen.

.. figure:: ../../../_static/img/sem4/iot/MQTT_Server_einrichten/08_ha_subscribe.png
   :alt: Empfang der Nachricht von MQTT Explorer in Home Assistant
   :align: center
   :width: 60%

   Home Assistant empfängt «Hallo Welt von MQTT Explorer».

Antwort von Home Assistant an MQTT Explorer
-------------------------------------------

Zum Abschluss habe ich den Nachrichtenaustausch in die Gegenrichtung
getestet. In Home Assistant habe ich unter «Ein Paket veröffentlichen»
folgende Werte eingetragen und die Nachricht gesendet:

.. code-block:: text

   Topic: antworten
   Payload: erhalten
   QoS: 0
   Retain: false

.. figure:: ../../../_static/img/sem4/iot/MQTT_Server_einrichten/09_ha_publish.png
   :alt: Antwortnachricht in Home Assistant
   :align: center
   :width: 60%

   Home Assistant veröffentlicht «erhalten» auf dem Topic ``antworten``.

In MQTT Explorer erschien anschliessend das neue Topic ``antworten`` mit
dem Wert ``erhalten``. Auch die vorherige Nachricht auf dem Topic
``meine_nachricht`` war noch im Topic-Baum sichtbar. Somit war der
Nachrichtenaustausch in beide Richtungen erfolgreich.

.. figure:: ../../../_static/img/sem4/iot/MQTT_Server_einrichten/10_mqtt_explorer_subscribe.png
   :alt: MQTT Explorer zeigt antworten gleich erhalten
   :align: center
   :width: 60%

   MQTT Explorer empfängt die Antwort von Home Assistant.

Ergebnis und Fazit
------------------

.. list-table:: Übersicht der durchgeführten Tests
   :header-rows: 1
   :widths: 30 25 30 15

   * - Kommunikation
     - Topic
     - Payload
     - Ergebnis
   * - HA → HA
     - ``meine_nachricht``
     - Hallo Welt
     - Erfolgreich
   * - MQTT Explorer → HA
     - ``meine_nachricht``
     - Hallo Welt von MQTT Explorer
     - Erfolgreich
   * - HA → MQTT Explorer
     - ``antworten``
     - erhalten
     - Erfolgreich

Der Mosquitto Broker ist installiert, läuft und ist sowohl für die interne
MQTT-Integration als auch für den externen Client erreichbar. Alle drei
Nachrichtentests waren erfolgreich. Damit ist der geforderte MQTT-Server
funktionsfähig eingerichtet und der Erfüllungsauftrag nachgewiesen.
Der Broker dient als Grundlage für die anschliessende MQTT-Anbindung meines
ESP32 und für die Verarbeitung der Sensordaten mit Node-RED.

Quellen
-------

* Modulunterlagen, Kapitel 7.2: MQTT auf Home Assistant installieren.
* `Home Assistant – MQTT <https://www.home-assistant.io/integrations/mqtt/>`_
* `MQTT Explorer <https://mqtt-explorer.com/>`_
