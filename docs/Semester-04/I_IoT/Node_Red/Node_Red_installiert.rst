Node Red installiert
====================

.. important::
   Node Red installiert

Ausgangslage
------------

Für diese Aufgabe habe ich Node-RED als Community-App in meinem bestehenden
Home Assistant installiert. Node-RED ist ein browserbasierter Editor, mit
welchem sich einzelne Funktionsbausteine (Nodes) zu Flows verbinden lassen.
Damit möchte ich in den nächsten Aufgaben die MQTT-Sensordaten meines ESP32
``haiko`` verarbeiten und die LEDs über ein Dashboard steuern.

Installation
------------

Unter Einstellungen → Apps → App-Store habe ich nach Node-RED gesucht und
die Community-App installiert. Anschliessend habe ich den automatischen
Systemstart und den Watchdog aktiviert. Dadurch kann die App beim Systemstart
automatisch gestartet und bei einem Absturz neu gestartet werden.

.. figure:: ../../../_static/img/sem4/iot/Node_Red_installiert/00_node_red_installation.png
   :alt: Installierte Node-RED-App (Version 22.2.1) beim ersten Start.
   :width: 100%

   Installierte Node-RED-App (Version 22.2.1) beim ersten Start.

Troubleshooting – Fehlendes SSL-Zertifikat
------------------------------------------

Beim ersten Start ist ein Fehler aufgetreten. Auch nach einem Neustart
meines Laptops konnte ich Node-RED nicht starten. Zunächst vermutete ich
zu wenig verfügbare Ressourcen. Anschliessend habe ich das Protokoll der
App überprüft, um die eigentliche Ursache zu finden.

.. figure:: ../../../_static/img/sem4/iot/Node_Red_installiert/00b_node_red_startfehler.png
   :alt: Die installierte App meldet nach dem Startversuch den Status Fehler.
   :width: 100%

   Die installierte App meldet nach dem Startversuch den Status Fehler.

Im Reiter Protokoll waren folgende Fehlermeldungen ersichtlich (Auszug):

.. code-block:: text

   FATAL: Please ensure the certificate file exists and
   FATAL: is placed in the '/ssl/' directory.
   s6-rc: warning: unable to start service init-nginx: command exited 1

Das erwartete SSL-Zertifikat war nicht vorhanden. Der Dienst ``init-nginx``
konnte dadurch nicht starten und der Container wurde gestoppt. Die
Fehlermeldung lieferte einen konkreten Hinweis auf die Konfiguration,
nicht auf einen Mangel an Arbeitsspeicher.

.. figure:: ../../../_static/img/sem4/iot/Node_Red_installiert/01_node_red_ssl_fehler.png
   :alt: Node-RED-Protokoll mit der Fehlermeldung zum fehlenden SSL-Zertifikat.
   :width: 100%

   Node-RED-Protokoll mit der Fehlermeldung zum fehlenden SSL-Zertifikat.

Zur Behebung habe ich unter Konfiguration den Schalter ``ssl`` deaktiviert,
die Änderung gespeichert und die App erneut gestartet. Die vorhandenen
Dateinamen ``fullchain.pem`` und ``privkey.pem`` blieben unverändert.

.. code-block:: yaml

   ssl: false

Für dieses lokale Testnetz verwende ich die in Home Assistant eingebundene
Weboberfläche (Ingress). Ich benötige dafür kein separates Zertifikat in
der Node-RED-App. Ein direkter HTTP-Zugriff ist nicht verschlüsselt und
sollte nicht ins Internet freigegeben werden.

.. figure:: ../../../_static/img/sem4/iot/Node_Red_installiert/02_node_red_ssl_konfiguration.png
   :alt: Konfiguration der Node-RED-App nach dem Deaktivieren von SSL.
   :width: 100%

   Konfiguration der Node-RED-App nach dem Deaktivieren von SSL.

Erfolgreicher Start
-------------------

Nach der Anpassung wurde Node-RED erfolgreich gestartet. Der grüne Status
«Wird ausgeführt» und die Schaltfläche zum Öffnen der Benutzeroberfläche
bestätigten, dass die App läuft. Eine Neuinstallation oder eine Änderung
an den VirtualBox-Ressourcen war für die Behebung dieses Fehlers nicht
notwendig.

.. list-table:: Tatsächliche App-Einstellungen und Status
   :header-rows: 1
   :widths: 45 55

   * - Parameter
     - Wert
   * - App-Version
     - 22.2.1
   * - Hostname
     - ``a0d7b954-nodered``
   * - Automatischer Systemstart
     - Aktiviert
   * - Watchdog
     - Aktiviert
   * - Automatische Updates
     - Deaktiviert
   * - SSL
     - Deaktiviert
   * - CPU-Auslastung (Momentaufnahme)
     - 0,1 %
   * - RAM-Nutzung (Momentaufnahme)
     - 4 %

.. figure:: ../../../_static/img/sem4/iot/Node_Red_installiert/03_node_red_erfolgreich_gestartet.png
   :alt: Erfolgreicher Start der App nach der SSL-Korrektur.
   :width: 100%

   Erfolgreicher Start der App nach der SSL-Korrektur.

Weboberfläche
-------------

Anschliessend habe ich Node-RED in der Seitenleiste von Home Assistant
angezeigt und den Editor geöffnet. Links befinden sich die Node-Palette
und der Flow-Explorer, in der Mitte die Arbeitsfläche und rechts unter
anderem die Debug-Nachrichten.

.. figure:: ../../../_static/img/sem4/iot/Node_Red_installiert/04_node_red_weboberflaeche.png
   :alt: Geöffneter Node-RED-Editor mit leerem Flow 1 und Eintrag in der HA-Seitenleiste.
   :width: 100%

   Geöffneter Node-RED-Editor mit leerem Flow 1 und Eintrag in der HA-Seitenleiste.

Erster Funktionstest – Hallo Welt
---------------------------------

Um neben der Installation auch die Funktion des Editors und der
Flow-Ausführung nachzuweisen, habe ich einen einfachen Test-Flow erstellt.
Dabei sendet ein Inject-Node eine Textnachricht an einen Debug-Node.

.. code-block:: text

   Inject (Hallo Welt) --> debug 1

1. Über die Node-Palette habe ich einen Inject-Node auf die Arbeitsfläche
   gezogen und dessen Namen auf ``Hallo Welt`` gesetzt.
2. Als ``msg.payload`` habe ich den Datentyp String und den Wert
   ``Hallo Welt`` eingestellt. Das Topic blieb leer und die Wiederholung
   war deaktiviert.

.. figure:: ../../../_static/img/sem4/iot/Node_Red_installiert/05_node_red_inject_konfiguration.png
   :alt: Inject-Node mit dem String Hallo Welt und ohne automatische Wiederholung.
   :width: 100%

   Inject-Node mit dem String Hallo Welt und ohne automatische Wiederholung.

3. Ich habe einen Debug-Node namens ``debug 1`` hinzugefügt und beide
   Nodes miteinander verbunden. Als Ausgabe habe ich ``msg.payload``
   gewählt.
4. Für die Ausgabe musste ich die Option Debug-Tab aktivieren. Der folgende
   Screenshot zeigt die Konfiguration vor dieser letzten Korrektur.

.. figure:: ../../../_static/img/sem4/iot/Node_Red_installiert/05b_node_red_debug_konfiguration.png
   :alt: Debug-Node mit msg.payload als Ausgabe; Debug-Tab zu diesem Zeitpunkt noch nicht ausgewählt.
   :width: 100%

   Debug-Node mit msg.payload als Ausgabe; Debug-Tab zu diesem Zeitpunkt noch nicht ausgewählt.

5. Mit «Übernahme (deploy)» habe ich den Flow aktiviert und über die
   Schaltfläche am Inject-Node die Nachricht manuell ausgelöst.

Testergebnis
~~~~~~~~~~~~

Der Test war erfolgreich. In den Debug-Nachrichten erschienen vier
Ausgaben mit dem Inhalt ``Hallo Welt``. Node-RED zeigte zusätzlich die
Bestätigung «Erfolgreich injiziert: Hallo Welt» an.

.. list-table:: Ergebnisse des Funktionstests vom 10.12.2026
   :header-rows: 1
   :widths: 45 55

   * - Parameter
     - Ergebnis
   * - Nachricht
     - ``Hallo Welt``
   * - Eigenschaft
     - ``msg.payload``
   * - Datentyp
     - ``string[10]``
   * - Sichtbare Ausführungen
     - 4
   * - Zeitpunkte (lokal)
     - 01:11:25, 01:11:35, 01:11:46 und 01:11:49 Uhr

.. figure:: ../../../_static/img/sem4/iot/Node_Red_installiert/06_node_red_test_flow.png
   :alt: Erfolgreich ausgeführter Inject-Debug-Flow mit vier Hallo-Welt-Nachrichten.
   :width: 100%

   Erfolgreich ausgeführter Inject-Debug-Flow mit vier Hallo-Welt-Nachrichten.

Fazit
-----

Node-RED ist installiert, läuft in Home Assistant und kann über die
Seitenleiste geöffnet werden. Das Startproblem konnte anhand des
Protokolls auf die SSL-Konfiguration zurückgeführt und behoben werden.
Der Test-Flow bestätigt, dass Nachrichten zwischen Nodes verarbeitet
und im Debug-Bereich angezeigt werden. Die Verbindung von Node-RED mit
MQTT und die Darstellung der Sensordaten im Dashboard folgen in der
nächsten Aufgabe; sie waren nicht Gegenstand dieses Funktionstests.

Quellen
-------

* Modulunterlagen, Kapitel 8 (Node Red).
* `Node-RED Community App – Dokumentation <https://github.com/hassio-addons/app-node-red/blob/main/node-red/DOCS.md>`_
* Eigene Screenshots und eigener JSON-Export des Test-Flows.

Konfiguration und vollständiger Programmcode
--------------------------------------------

Node-RED-App-Konfiguration (nachgewiesener Auszug)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Die folgenden Werte sind in der Konfigurationsansicht sichtbar. Es handelt
sich um einen Auszug und nicht um einen vollständigen Export der App-
Konfiguration. Nicht überprüfte Optionen und Zugangsdaten werden nicht
aufgeführt.

.. code-block:: yaml
   :linenos:

   theme: default
   ssl: false
   certfile: fullchain.pem
   keyfile: privkey.pem

Vollständiger JSON-Export (Flow 1)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Der folgende Code enthält den vollständigen, tatsächlich exportierten
Test-Flow. Der JSON-Code wurde lediglich zur besseren Lesbarkeit
formatiert. Über die Import-Funktion von Node-RED kann er nachgebaut
werden. Die Einstellung ``tosidebar: true`` bestätigt die aktivierte
Debug-Ausgabe.

.. code-block:: json
   :linenos:

   [
     {
       "id": "3115c87194964bac",
       "type": "tab",
       "label": "Flow 1",
       "disabled": false,
       "info": "",
       "env": []
     },
     {
       "id": "190aa16e59e5ba55",
       "type": "inject",
       "z": "3115c87194964bac",
       "name": "Hallo Welt",
       "props": [
         {
           "p": "payload"
         },
         {
           "p": "topic",
           "vt": "str"
         }
       ],
       "repeat": "",
       "crontab": "",
       "once": false,
       "onceDelay": 0.1,
       "topic": "",
       "payload": "Hallo Welt",
       "payloadType": "str",
       "x": 320,
       "y": 320,
       "wires": [
         [
           "c3ced3b51919b966"
         ]
       ]
     },
     {
       "id": "c3ced3b51919b966",
       "type": "debug",
       "z": "3115c87194964bac",
       "name": "debug 1",
       "active": true,
       "tosidebar": true,
       "console": false,
       "tostatus": false,
       "complete": "payload",
       "targetType": "msg",
       "statusVal": "",
       "statusType": "auto",
       "x": 620,
       "y": 320,
       "wires": []
     }
   ]
