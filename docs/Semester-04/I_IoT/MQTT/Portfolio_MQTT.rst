Portfolio MQTT
==============

.. important::
   Einen Eintrag zu MQTT im Portfolio erfasst.

Was ist MQTT?
-------------

MQTT steht gemäss unseren Modulunterlagen für **Message Queuing Telemetry
Transport**. Es ist ein schlankes Nachrichtenprotokoll, das insbesondere für
IoT-Geräte und die Kommunikation zwischen Maschinen (M2M) geeignet ist.
MQTT wurde 1999 von Andy Stanford-Clark und Arlen Nipper entwickelt. Die
Version 3.1.1 wurde 2014 zum OASIS-Standard; MQTT 5.0 folgte 2019.

Im Gegensatz zu einer direkten Verbindung zwischen zwei Geräten verwendet
MQTT das Publish-Subscribe-Prinzip. Die Geräte kommunizieren über einen
zentralen Server, den MQTT-Broker. Dadurch muss ein Sensor nicht wissen,
welche Anwendungen seine Daten später verwenden.

Broker, Topic, Publish und Subscribe
------------------------------------

.. list-table:: Grundbegriffe
   :header-rows: 1
   :widths: 25 75

   * - Begriff
     - Bedeutung
   * - Broker
     - Nimmt Nachrichten entgegen und verteilt sie an passende Abonnenten.
   * - Client
     - Teilnehmer, beispielsweise ein ESP32, Node-RED oder Home Assistant.
   * - Topic
     - Hierarchischer Nachrichtenkanal, beispielsweise ``haiko/sensor/temperatur/state``.
   * - Publish
     - Eine Nachricht mit Topic und Payload veröffentlichen.
   * - Subscribe
     - Ein Topic abonnieren, um dazu passende Nachrichten zu erhalten.
   * - Payload
     - Inhalt der Nachricht, beispielsweise eine Temperatur oder ``ON``.

Mehrere Clients können dasselbe Topic abonnieren. Ein Client kann ausserdem
mehrere Topics abonnieren und gleichzeitig selbst Nachrichten veröffentlichen.

.. plantuml::

   @startuml
   left to right direction

   component "ESP32" as esp32
   component "Mosquitto" as mosquitto
   component "Node-RED" as nodered
   component "Home Assistant" as ha

   esp32 --> mosquitto : Publish
   mosquitto --> nodered : Zustellung
   mosquitto --> ha : Zustellung
   @enduml

Ein möglicher Anwendungsfall mit meinem bereits dokumentierten ESP32
``haiko`` ist die Veröffentlichung der Temperatur. Node-RED kann denselben
Messwert für eine Anzeige verwenden, während Home Assistant ihn für eine
weitere Verarbeitung empfängt. Die beiden Anwendungen müssen sich nicht
gegenseitig kennen. Das Beispiel beschreibt die Architektur, nicht einen
bereits durchgeführten MQTT-Test.

Topic-Regeln und Wildcards
--------------------------

Topics sind hierarchisch aufgebaut. Der Schrägstrich trennt die Ebenen.
Gross- und Kleinschreibung werden unterschieden. Gemäss unseren
Modulunterlagen sollten Topics kurz sein und keine Leerzeichen, unnötigen
Sonderzeichen oder führenden Schrägstriche enthalten.

- ``haiko/sensor/+/state`` abonniert genau eine beliebige Ebene zwischen
  ``sensor`` und ``state``.
- ``haiko/#`` umfasst alle Ebenen unterhalb von ``haiko``.
- ``#`` eignet sich zur Fehlersuche, um nahezu alle normalen Topics zu sehen.
  Topics mit führendem Dollarzeichen, etwa ``$SYS``, müssen separat
  abonniert werden.

Wildcards werden nur beim Abonnieren verwendet, nicht beim Publizieren.
Das Pluszeichen ersetzt eine einzelne Ebene; das Rautezeichen darf nur am
Ende eines Topic-Filters stehen.

Geplante Topic-Struktur für ``haiko``
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. list-table:: Geplante Topics für den ESP32 ``haiko``
   :header-rows: 1
   :widths: 35 15 20 10 20

   * - Topic
     - Richtung
     - Payload
     - QoS
     - Retain
   * - ``haiko/status``
     - Publish
     - ``online`` / ``offline``
     - 1
     - Ja (Birth & LWT)
   * - ``haiko/sensor/temperatur/state``
     - Publish
     - Zahl, z. B. ``21.4``
     - 0
     - Optional
   * - ``haiko/led/command``
     - Subscribe
     - ``ON`` / ``OFF``
     - 1
     - Nein
   * - ``haiko/led/state``
     - Publish
     - ``ON`` / ``OFF``
     - 1
     - Ja

Quality of Service (QoS)
------------------------

QoS beschreibt, mit welcher Zuverlässigkeit eine MQTT-Nachricht zwischen
zwei MQTT-Teilnehmern übertragen wird.

.. list-table:: QoS-Stufen
   :header-rows: 1
   :widths: 20 30 25 25

   * - QoS
     - Zustellung
     - Vorteil
     - Nachteil
   * - 0
     - Höchstens einmal
     - Wenig Aufwand und geringe Latenz
     - Nachrichten können verloren gehen
   * - 1
     - Mindestens einmal
     - Empfang wird bestätigt; geeignet für wichtige Zustände
     - Duplikate sind möglich
   * - 2
     - Genau einmal auf der jeweiligen MQTT-Verbindung
     - Verhindert doppelte MQTT-Zustellung auf dieser Verbindung
     - Mehr Protokollnachrichten und höherer Aufwand

Bei QoS 0 gibt es keine Empfangsbestätigung. Bei QoS 1 bestätigt der
Empfänger die Nachricht mit ``PUBACK``. QoS 2 verwendet zusätzlich den
Ablauf ``PUBREC``, ``PUBREL`` und ``PUBCOMP``. Der QoS-Wert einer einzelnen
Verbindung ist keine Garantie dafür, dass ein physischer Aktor erfolgreich
reagiert hat. Dafür braucht es bei Bedarf eine Zustandsrückmeldung.

Für regelmässige Temperaturwerte kann QoS 0 ausreichen. Für LED-Befehle
ist QoS 1 mit expliziten Zuständen wie ``ON`` und ``OFF`` sinnvoll, da die
Wiederholung desselben Befehls den gewünschten Zustand nicht verändert.

Retained Messages und Persistent Session
----------------------------------------

Eine Retained Message ist der zuletzt gespeicherte Nachrichtenwert eines
Topics. Ein neuer Abonnent bekommt ihn direkt nach der Anmeldung. Das
ist etwa bei Temperaturwerten und Schalterzuständen nützlich. Es handelt
sich aber nicht um einen vollständigen Messwertverlauf. Ein gespeicherter
Wert kann veraltet sein.

Eine persistente Session hält unter MQTT 3.1.1 die Sitzung mit ihrer
Client-ID und ihren Abonnements über Verbindungsabbrüche hinweg aufrecht.
Dazu wird ``Clean Session`` auf ``false`` gesetzt. Der Broker kann während
der Abwesenheit passende QoS-1- und QoS-2-Nachrichten für die Sitzung
speichern. Eine persistente Session ist also nicht dasselbe wie eine
Retained Message. MQTT 5 verwendet dafür unter anderem Clean Start und
Session Expiry Interval.

Birth, Death und Last Will and Testament
----------------------------------------

- **Birth Message:** Der Client meldet seine erfolgreiche Verbindung,
  beispielsweise mit ``online`` auf ``haiko/status``.
- **Death Message:** Eine Nachricht, die den Offline-Zustand eines Geräts
  anzeigt, beispielsweise ``offline``. Beim geordneten Trennen kann der
  Client sie vor dem Verbindungsende selbst veröffentlichen.
- **Last Will and Testament (LWT):** Der Client hinterlegt beim Verbinden
  eine Nachricht beim Broker. Bricht die Verbindung unerwartet ab, kann
  der Broker diese Nachricht automatisch veröffentlichen. Bei einer
  regulären MQTT-3.1.1-Abmeldung wird der Will nicht veröffentlicht.

Damit können andere Teilnehmer erkennen, ob ein Messwert möglicherweise
nicht mehr aktuell ist. Ein Offline-Zustand ist nicht dasselbe wie eine
gemessene Temperatur von null Grad.

.. plantuml::

   @startuml
   participant "ESP32 (haiko)" as esp32
   participant "Mosquitto (Broker)" as broker
   participant "Home Assistant" as ha

   esp32 -> broker : CONNECT (LWT: haiko/status = offline)
   broker --> esp32 : CONNACK
   esp32 -> broker : PUBLISH haiko/status = online (QoS 1)
   broker --> esp32 : PUBACK
   broker -> ha : PUBLISH haiko/status = online

   ... Normalbetrieb ...

   esp32 -> broker : PUBLISH haiko/led/state = ON (QoS 1)
   broker --> esp32 : PUBACK
   broker -> ha : PUBLISH haiko/led/state = ON

   ... Unerwarteter Verbindungsabbruch ...

   esp32 x-- broker : Verbindung bricht ab (Timeout)
   broker -> ha : PUBLISH haiko/status = offline (LWT)
   @enduml

Warum ist MQTT praktisch?
-------------------------

MQTT benötigt wenig Protokollaufwand und erlaubt die flexible Verbindung
unterschiedlicher Geräte und Software. Ein neuer Empfänger kann sich
anmelden, ohne dass der Sensor neu programmiert werden muss. Durch Topics,
QoS und Statusmeldungen können kleine IoT-Systeme schrittweise erweitert
werden. Der Broker ist dabei eine zentrale Abhängigkeit und sollte vor
unberechtigten Zugriffen geschützt werden. In produktiven Umgebungen
sind Authentifizierung, Zugriffsrechte und verschlüsselte Verbindungen
wichtig.

Für mein IoT-Portfolio ist der Vergleich mit der nativen ESPHome-API
besonders interessant: Die API bindet den ESP32 direkt in Home Assistant
ein, während MQTT denselben Datenaustausch auch mit anderen Anwendungen
wie Node-RED ermöglicht.

Sicherheit und nächste Schritte
-------------------------------

Für einen späteren produktiven Betrieb auf dem Broker (Mosquitto) sind
folgende Punkte vorgesehen:

- **Authentifizierung:** Eigener Benutzer und Passwort für ``haiko``,
  Node-RED und Home Assistant statt anonymem Zugriff.
- **Zugriffsrechte (ACL):** ``haiko`` darf nur unter ``haiko/#``
  publizieren und abonnieren.
- **Verschlüsselung:** TLS für Verbindungen ausserhalb des lokalen
  Testnetzes.

.. note::
   **Offener Test:** Die Verbindung zwischen ``haiko``, Mosquitto,
   Node-RED und Home Assistant wurde bisher nur architektonisch
   konzipiert. Ein praktischer Test mit ``mosquitto_sub`` sowie das
   Auslösen des Last Will durch Trennen der Stromversorgung stehen noch
   aus.

Quellen
-------

- Modulunterlagen, Kapitel 7 und 7.1 (MQTT und MQTT-Regeln).
- `MQTT.org – FAQ <https://mqtt.org/faq/>`_
- `OASIS – MQTT 3.1.1 <https://docs.oasis-open.org/mqtt/mqtt/v3.1.1/os/mqtt-v3.1.1-os.html>`_
- `ESPHome – MQTT Client Component <https://esphome.io/components/mqtt/>`_