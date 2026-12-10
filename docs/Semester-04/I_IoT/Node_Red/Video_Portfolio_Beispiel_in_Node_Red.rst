Video / Portfolio Beispiel in Node Red
======================================

.. important::
   Eigenes kleines Beispiel in Node Red umgesetzt. Z.B. Emailversand, so dokumentiert dass es auch nachgebaut werden kann. 

Ausgangslage und Ziel
---------------------

Für mein eigenes Node-RED-Beispiel habe ich das bestehende IoT-Dashboard
um eine automatische Luftfeuchtigkeitswarnung erweitert. Der DHT-Sensor
meines ESP32 ``haiko`` liefert die relative Luftfeuchtigkeit über MQTT.
Bei zu hoher Luftfeuchtigkeit erscheint eine Warnmeldung im Dashboard.
Sobald der Wert wieder ausreichend tief ist, wird eine Entwarnung angezeigt.

Die Erweiterung verwendet die bestehende Home-Assistant-Installation,
den Mosquitto-Broker und FlowFuse Dashboard 2.0. Zusätzliche Hardware
oder ein E-Mail-Dienst sind nicht notwendig. Die gewählten Grenzwerte
sind Demowerte für dieses Beispiel.

Aufbau des Flows
----------------

Der separate Flow ``Luftfeuchtigkeitswarnung`` verarbeitet die realen
Sensordaten sowie die simulierten Testwerte. Die vorhandene Übersichtsseite
mit den Sensoren und LED-Schaltern bleibt unverändert.

.. plantuml::

   @startuml
   left to right direction
   skinparam shadowing false
   skinparam componentStyle rectangle

   rectangle "ESP32 haiko\nDHT-Sensor" as ESP
   queue "Mosquitto\nMQTT-Broker" as Broker

   package "Node-RED" {
       component "mqtt in\nLuftfeuchtigkeit" as MQTT
       component "Start / inject\nLive-Modus" as Start
       component "Function\nGrenzwert und Hysterese" as Logic
       component "Debug\nAlarmereignisse" as Debug
   }

   package "FlowFuse Dashboard 2.0" {
       component "Betriebsart wählen\nLive / Test" as Mode
       component "Testwerte\n60 / 70 / 80 / 65 / 64 %" as Test
       component "Betriebsart\nui-text" as ModeView
       component "Luftfeuchtigkeit\nui-text" as ValueView
       component "Alarmstatus\nui-text" as StatusView
       component "Warnung / Entwarnung\nui-notification" as Notice
   }

   ESP --> Broker : publish
   Broker --> MQTT : subscribe
   MQTT --> Logic : Messwert
   Start --> Logic : mode / live
   Mode --> Logic : mode
   Test --> Logic : test
   Logic --> ModeView : Ausgang 1
   Logic --> ValueView : Ausgang 2
   Logic --> StatusView : Ausgang 3
   Logic --> Notice : Ausgang 4
   Logic --> Debug : Ausgang 4
   @enduml

Das Diagramm zeigt die Datenwege von der Messung über MQTT bis zu den
Dashboard-Ausgaben. Die Betriebsart und die Testwerte werden ebenfalls
an den zentralen Function-Node gesendet.

.. figure:: ../../../_static/img/sem4/iot//Video_Portfolio_Beispiel_in_Node_Red/01_node_red_luftfeuchtigkeitswarnung_flow.png
   :alt: Vollständiger Node-RED-Flow mit verbundenem MQTT-Eingang.
   :width: 100%

   Flow Luftfeuchtigkeitswarnung mit MQTT-Eingang, Testschaltflächen,
   Function-Node und Ausgaben für das Dashboard.

Konfiguration und Nachbau
-------------------------

Voraussetzungen sind ein erreichbarer Mosquitto-Broker, ein ESPHome-Gerät
mit DHT-Sensor, Node-RED und das Paket ``@flowfuse/node-red-dashboard``.
Die vorhandene Broker-Konfiguration und das Dashboard aus der Abgabe
:doc:`Sensoren_im_Dashboard` werden weiterverwendet.

.. list-table:: MQTT-Eingang
   :header-rows: 1
   :widths: 30 70

   * - Einstellung
     - Wert
   * - Name
     - Luftfeuchtigkeit MQTT
   * - Broker
     - Mosquitto HA (``core-mosquitto``)
   * - Port
     - 1883
   * - Topic
     - ``haiko/sensor/sensor_dht_humidity/state``
   * - QoS
     - 0
   * - Ausgabe
     - Auto-Erkennung

Der Flow lässt sich mit der JSON-Datei am Ende dieser Dokumentation in
Node-RED nachbauen. Der Export der bestehenden Dashboard-Abgabe muss
bereits eingerichtet sein, da die Erweiterung auf dessen MQTT-Broker,
Dashboard-Basis und Standardthema verweist. Falls die Referenzen in einer
anderen Installation fehlen, müssen sie dem vorhandenen Broker und
Dashboard neu zugeordnet werden. MQTT-Zugangsdaten werden nicht im Code
veröffentlicht. Bei einer neuen Broker-Konfiguration ist auf eine eindeutige
Client-ID zu achten.

Die neue Dashboard-Seite trägt den Namen ``Luftfeuchtigkeitswarnung``
und verwendet den Pfad ``/luftfeuchtigkeit``. Sie enthält zwei Gruppen:
``Luftfeuchtigkeitsmonitor`` für die drei Textanzeigen und
``Testmodus – simulierte Messwerte`` für die Bedienung.

.. list-table:: Verwendete Nodes
   :header-rows: 1
   :widths: 35 65

   * - Node
     - Aufgabe
   * - mqtt in
     - Empfängt die relative Luftfeuchtigkeit über MQTT.
   * - inject
     - Startet beim Deploy den Live-Modus.
   * - ui-button (2 Stück)
     - Wechselt die Betriebsart über das Topic ``mode`` und die Payloads
       ``live`` beziehungsweise ``test``.
   * - ui-button (5 Stück)
     - Sendet die numerischen Testwerte 60, 70, 80, 65 und 64 mit dem Topic ``test``.
   * - function
     - Prüft die Betriebsart, validiert die Werte und berechnet den Alarmzustand.
   * - ui-text (3 Stück)
     - Zeigt Betriebsart, Luftfeuchtigkeit und Alarmstatus an.
   * - ui-notification
     - Zeigt Warnung (rot) oder Entwarnung (grün) oben rechts für 15 Sekunden an.
   * - debug
     - Empfängt Alarmereignisse parallel zur Benachrichtigung.

Nach dem Einrichten des Flows werden die Änderungen über Deploy übernommen.
Die Seite ist über das Menü des bestehenden Dashboards oder in meiner
lokalen Installation über folgende Adresse erreichbar:

``http://172.20.10.14:1880/endpoint/dashboard/luftfeuchtigkeit``

Funktionsweise und Hysterese
---------------------------

Die Warnung wird ab 70 % relativer Luftfeuchtigkeit aktiviert. Der Alarm
wird erst wieder unter 65 % zurückgesetzt. Zwischen den Grenzwerten bleibt
sein bisheriger Zustand erhalten. Dieses Verhalten nennt man Hysterese.
Damit wird vermieden, dass bei kleinen Schwankungen um einen einzelnen
Grenzwert fortlaufend neue Meldungen ausgelöst werden.

Der Function-Node speichert den aktuellen Alarmzustand und die Betriebsart
im Node-Kontext. Eine Benachrichtigung entsteht nur bei einem Wechsel des
Alarmzustands. Beim Wechsel der Betriebsart wird der Alarm zurückgesetzt
und auf den nächsten gültigen Messwert gewartet. Im Testmodus werden
Live-Nachrichten für diese Warnlogik ignoriert; die bestehende Sensorseite
wird dadurch nicht verändert. Im Live-Modus werden simulierte Testwerte
ignoriert. Ungültige, leere oder ausserhalb von 0 bis 100 liegende Werte
werden verworfen.

Zustandsdiagramm der Hysterese
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. plantuml::

   @startuml
   skinparam shadowing false
   hide empty description

   state "Warte auf Messwert" as Waiting
   state "NORMAL" as Normal
   state "WARNUNG AKTIV" as Alarm

   [*] --> Waiting : Start im Live-Modus
   Waiting --> Normal : gültiger Wert < 70 %
   Waiting --> Alarm : gültiger Wert >= 70 % / Warnung
   Normal --> Alarm : Wert >= 70 % / Warnung
   Alarm --> Normal : Wert < 65 % / Entwarnung
   Normal --> Normal : Wert < 70 % / keine Meldung
   Alarm --> Alarm : Wert >= 65 % / keine neue Meldung
   Normal --> Waiting : Betriebsart wählen
   Alarm --> Waiting : Betriebsart wählen
   Waiting --> Waiting : Betriebsart wählen
   @enduml

Nur gültige Messwerte der gewählten Betriebsart lösen die dargestellten
Messwert-Übergänge aus. Ein Wechsel oder erneutes Auswählen der Betriebsart
setzt den Alarm ohne Entwarnungsmeldung zurück. Die nächste gültige Messung
entscheidet erneut über den Alarmzustand.

JavaScript-Code des Function-Nodes
----------------------------------

.. code-block:: javascript

   const WARN = 70;
   const CLEAR = 65;
   const LIVE_TOPIC = "haiko/sensor/sensor_dht_humidity/state";
   let mode = context.get("mode") || "live";
   let alarm = context.get("alarm") === true;

   // Betriebsart wechseln: Testwerte und Live-Werte strikt trennen.
   if (msg.topic === "mode") {
       if (msg.payload !== "live" && msg.payload !== "test") return null;
       mode = msg.payload;
       context.set("mode", mode);
       context.set("alarm", false);
       node.status({fill:"blue", shape:"ring", text:mode + ": wartet auf Wert"});
       return [{payload: mode === "test" ? "TEST – Simulation" : "LIVE – DHT-Sensor"},
               {payload:"—"}, {payload:"Warte auf Messwert"}, null];
   }
   if ((mode === "test" && msg.topic !== "test") ||
       (mode === "live" && msg.topic !== LIVE_TOPIC)) return null;

   // Nur numerische Werte zwischen 0 und 100 akzeptieren.
   const raw = msg.payload;
   if (typeof raw !== "number" && typeof raw !== "string") return null;
   if (typeof raw === "string" && raw.trim() === "") return null;
   const value = Number(raw);
   if (!Number.isFinite(value) || value < 0 || value > 100) return null;

   // Hysterese: nur bei einem Zustandswechsel benachrichtigen.
   let event = null;
   const reading = value.toLocaleString("de-CH", {maximumFractionDigits:2}) + " %";
   const prefix = mode === "test" ? "TEST – " : "LIVE – ";
   if (!alarm && value >= WARN) {
       alarm = true;
       event = {payload:prefix + "WARNUNG: Luftfeuchtigkeit zu hoch (" + reading + ").", topic:"humidity/warning", ui_update:{color:"#d32f2f", displayTime:15}};
   } else if (alarm && value < CLEAR) {
       alarm = false;
       event = {payload:prefix + "ENTWARNUNG: Luftfeuchtigkeit wieder unter 65 % (" + reading + ").", topic:"humidity/clear", ui_update:{color:"#2e7d32", displayTime:15}};
   }
   context.set("alarm", alarm);
   node.status({fill:alarm?"red":"green", shape:"dot", text:mode + " | " + reading + (alarm?" | Warnung":" | Normal")});
   return [{payload: mode === "test" ? "TEST – Simulation" : "LIVE – DHT-Sensor"},
           {payload:reading}, {payload:alarm?"WARNUNG AKTIV":"NORMAL"}, event];

Funktionstest und Nachweis
-------------------------

Live-Modus
~~~~~~~~~~

Im Live-Modus empfängt der Flow reale Messwerte des DHT-Sensors über MQTT.
Im Screenshot beträgt die relative Luftfeuchtigkeit 31 %. Der Alarmstatus
steht auf NORMAL. Damit ist die Anzeige des realen Sensorwerts nachgewiesen.

.. figure:: ../../../_static/img/sem4/iot//Video_Portfolio_Beispiel_in_Node_Red/02_dashboard_live_modus.png
   :alt: Live-Modus mit 31 Prozent Luftfeuchtigkeit und normalem Alarmstatus.
   :width: 100%

   Live-Modus mit realem DHT-Messwert von 31 %.

Warnmeldung im Testmodus
~~~~~~~~~~~~~~~~~~~~~~~~

Über die Schaltfläche Testmodus starten wird die Simulation aktiviert.
Mit dem Testwert 80 % wird die Warnung ausgelöst. Das Dashboard zeigt
WARNUNG AKTIV und eine rote Benachrichtigung mit dem simulierten Messwert.

.. figure:: ../../../_static/img/sem4/iot//Video_Portfolio_Beispiel_in_Node_Red/03_dashboard_test_warnung.png
   :alt: Rote Warnmeldung bei simulierten 80 Prozent Luftfeuchtigkeit.
   :width: 100%

   Erfolgreiche Warnmeldung bei einem simulierten Wert von 80 %.

Entwarnung im Testmodus
~~~~~~~~~~~~~~~~~~~~~~~

Nach der Warnung wird ein Wert von 60 % simuliert. Dieser liegt unter
65 %. Der Alarmstatus wechselt auf NORMAL und die grüne Entwarnung
erscheint. Die Simulation kann anschliessend über Live-Modus beendet werden.

.. figure:: ../../../_static/img/sem4/iot//Video_Portfolio_Beispiel_in_Node_Red/04_dashboard_test_entwarnung.png
   :alt: Grüne Entwarnung bei simulierten 60 Prozent Luftfeuchtigkeit.
   :width: 100%

   Erfolgreiche Entwarnung bei einem simulierten Wert von 60 %.

Testergebnisse
~~~~~~~~~~~~~~

.. list-table:: Nachgewiesene Funktionstests
   :header-rows: 1
   :widths: 25 50 25

   * - Messwert
     - Beobachtetes Ergebnis
     - Betriebsart
   * - 31 %
     - NORMAL, realer Messwert angezeigt
     - Live
   * - 80 %
     - WARNUNG AKTIV, rote Meldung angezeigt
     - Test
   * - 60 %
     - NORMAL, grüne Entwarnung angezeigt
     - Test

Für einen ergänzenden Grenzwerttest kann nach dem Start des Testmodus
nacheinander 60 %, 70 %, 80 %, 65 % und 64 % ausgewählt werden. Gemäss
Programmcode wird bei 70 % die Warnung ausgelöst, bei 80 % und 65 %
bleibt sie ohne erneute Meldung aktiv und bei 64 % folgt die Entwarnung.
Diese exakte Grenzwertsequenz ist hier als erwartetes Verhalten des Codes
beschrieben und nicht separat durch Screenshots belegt.

Videonachweis
-------------

Das folgende Video ergänzt die Screenshots um eine Demonstration der
Luftfeuchtigkeitswarnung im laufenden Betrieb.

.. youtube:: UhNvqgmAL8Q


Vollständiger Node-RED-Flow (JSON)
---------------------------------

Die folgende JSON-Datei enthält die vollständige Erweiterung mit dem
Function-Node, allen Ein- und Ausgaben sowie der neuen Dashboard-Seite
und deren Gruppen. Sie setzt die bereits beschriebenen gemeinsamen
Broker- und Dashboard-Konfigurationen voraus.

:download:`luftfeuchtigkeitswarnung_import.json <code/Video_Portfolio_Beispiel_in_Node_Red/luftfeuchtigkeitswarnung_import.json>`

.. literalinclude:: ../../../_static/code/Video_Portfolio_Beispiel_in_Node_Red/luftfeuchtigkeitswarnung_import.json
   :language: json
   :linenos:

Quellen
-------

* Modulunterlagen, Kapitel 8: Node Red.
* `FlowFuse – Notification <https://dashboard.flowfuse.com/nodes/widgets/ui-notification.html>`_
* Verwendete Node-RED-Konfiguration und eigene Screenshots vom 10.12.2026.
