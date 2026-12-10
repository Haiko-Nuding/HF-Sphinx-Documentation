Video /Portfolio weiterer Sensor
================================

.. important::
   Eigene Idee, ein weiterer Sensor, vielleicht haben sie sogar was, z.B. Abwaschmaschine usw.  in HA eingebunden, oder eine coole Erweiterung installiert, 

Ausgangslage und Ziel
---------------------

Als eigene Erweiterung habe ich einen **System Health Monitor** für meine
Home-Assistant-Installation in VirtualBox eingerichtet. Bei der früheren
Einrichtung von Node-RED hatte ich zunächst eine Überlastung meines Laptops
vermutet. Die tatsächliche Ursache war damals eine fehlende SSL-Konfiguration.
Eine Ressourcenübersicht ist trotzdem sinnvoll, um die Auslastung der
Home-Assistant-Umgebung im laufenden Betrieb beobachten zu können.

Die offizielle Integration ``System Monitor`` liefert zusätzliche
Software-Sensoren für Prozessor, Arbeitsspeicher, Massenspeicher und
Systemstart. Die Messwerte werden direkt in einem eigenen Home-Assistant-
Dashboard angezeigt und automatisch bewertet. Zusätzliche Hardware,
Änderungen an der ESPHome-Firmware oder an den vorhandenen Node-RED-Flows
sind nicht erforderlich.

Die erfassten Werte beziehen sich auf die Home-Assistant-Umgebung in der
VM und den ausgewählten Mountpoint ``/config``. Es handelt sich nicht um
eine Überwachung des gesamten Windows-Hosts oder aller seiner Datenträger.

Systemarchitektur
-----------------

.. plantuml::

   @startuml
   skinparam shadowing false
   skinparam componentStyle rectangle
   rectangle "Windows-Host" {
     rectangle "VirtualBox / Home Assistant OS" {
       component "System Monitor" as Monitor
       component "HA-Entitäten" as Entities
       database "Recorder / Verlauf" as Recorder
       component "System Health Dashboard" as Dashboard
       Monitor --> Entities : Systemmesswerte
       Entities --> Dashboard : aktuelle Werte / Jinja
       Entities --> Recorder : Zustandsverlauf
       Recorder --> Dashboard : letzte 60 Minuten
     }
   }
   actor Benutzer
   Benutzer --> Dashboard : Browser / HA-Seitenleiste
   @enduml

Die Integration stellt die Messwerte als Home-Assistant-Entitäten bereit.
Die Dashboard-Karten lesen diese Zustände direkt aus. Historische Daten
werden über den Home-Assistant-Verlauf dargestellt, sofern der Recorder
die betreffenden Entitäten aufzeichnet. Ein MQTT-Datenweg ist für diese
Erweiterung nicht notwendig.

Installation der Integration
-----------------------------

Unter **Einstellungen → Geräte & Dienste → Integration hinzufügen** nach
``System Monitor`` suchen und die Integration hinzufügen. In meiner
Installation wurden 84 Entitäten angelegt. Die benötigten Entitäten müssen
anschliessend aktiviert werden.

.. figure:: ../../../_static/img/sem4/iot/Video_Portfolio_weiterer_Sensor/01_system_monitor_integration.png
   :alt: Installierte System-Monitor-Integration mit 84 Entitäten.
   :width: 100%

   Erfolgreich hinzugefügte System-Monitor-Integration.

Sensoren aktivieren
~~~~~~~~~~~~~~~~~~~

Über den Link **84 Entitäten** die Entitätsliste öffnen. Die gewünschten
Einträge über die Kontrollkästchen auswählen und über das Drei-Punkte-Menü
aktivieren. Zur Kontrolle kann die Liste nach Aktivierungsstatus gruppiert
werden.

.. figure:: ../../../_static/img/sem4/iot/Video_Portfolio_weiterer_Sensor/02_system_monitor_entitaeten_auswahl.png
   :alt: Vier ausgewählte System-Monitor-Entitäten vor der Aktivierung.
   :width: 100%

   Auswahl der ersten vier Entitäten.

.. figure:: ../../../_static/img/sem4/iot/Video_Portfolio_weiterer_Sensor/03_system_monitor_vier_entitaeten.png
   :alt: Erste vier aktivierte Entitäten.
   :width: 100%

   Aktivierte Sensoren für RAM, belegten Massenspeicher, Betriebszeit und CPU.

Bei der Auswahl des Massenspeichers ist die Einheit wichtig: **Belegter
Massenspeicher /config** liefert einen absoluten Wert in GiB. Für die
prozentuale Gauge-Anzeige wird zusätzlich **Massenspeicher-Auslastung
/config** benötigt. Beide Sensoren bleiben aktiv und werden im Dashboard
verwendet.

.. figure:: ../../../_static/img/sem4/iot/Video_Portfolio_weiterer_Sensor/04_system_monitor_fuenf_entitaeten.png
   :alt: Fünf aktivierte Entitäten einschliesslich Massenspeicher-Auslastung.
   :width: 100%

   Endgültige Auswahl der fünf System-Monitor-Entitäten.

Entitäts-IDs ermitteln
~~~~~~~~~~~~~~~~~~~~~~

Die tatsächlichen Entitäts-IDs können in den Entwicklerwerkzeugen im Reiter
**Template** mit folgendem Jinja-Code ausgelesen werden. Das Template liest
nur Zustände aus und verändert keine Konfiguration.

.. code-block:: jinja
   :linenos:

   {% for entity in integration_entities('systemmonitor') | sort %}
     {% if has_value(entity) %}
   {{ state_attr(entity, 'friendly_name') }}
   ID: {{ entity }}
   Wert: {{ states(entity) }} {{ state_attr(entity, 'unit_of_measurement') or '' }}

     {% endif %}
   {% endfor %}

.. list-table:: Tatsächlich verwendete Sensoren
   :header-rows: 1
   :widths: 29 53 18

   * - Entität
     - Entitäts-ID
     - Einheit
   * - Prozessornutzung
     - ``sensor.system_monitor_prozessornutzung``
     - %
   * - Arbeitsspeicherauslastung
     - ``sensor.system_monitor_arbeitsspeicherauslastung``
     - %
   * - Massenspeicher-Auslastung /config
     - ``sensor.system_monitor_massenspeicher_auslastung_config``
     - %
   * - Belegter Massenspeicher /config
     - ``sensor.system_monitor_belegter_massenspeicher_config``
     - GiB
   * - Betriebszeit
     - ``sensor.system_monitor_betriebszeit``
     - Zeitstempel

Die Betriebszeit-Entität enthält den Zeitpunkt des letzten Systemstarts.
Die Template-Ausgabe lieferte den Wert ``2026-12-10T22:26:55+00:00``
(23:26:55 Uhr Schweizer Lokalzeit). Home Assistant stellt den Zeitpunkt
im Dashboard relativ zur aktuellen Zeit dar, beispielsweise als
«1 Stunde» seit dem letzten Start.

Dashboard einrichten
--------------------

Unter **Einstellungen → Dashboards → Dashboard hinzufügen** ein neues
Dashboard von Grund auf erstellen. Der Titel lautet ``System Health``,
das Symbol ``mdi:monitor-dashboard``. Das Dashboard wird in der Seitenleiste
angezeigt. In den Dashboard-Einstellungen kann der Zugriff auf Administratoren
beschränkt werden.

Das neue Dashboard öffnen, den Bearbeitungsmodus aktivieren und über das
Drei-Punkte-Menü den RAW-Konfigurationseditor aufrufen. Dort den vollständigen
YAML-Code aus dem Abschnitt «Vollständiger YAML-Code» einfügen und speichern.
Ausschliesslich die Konfiguration des neuen Dashboards ersetzen, damit die
bestehende Übersicht unverändert bleibt. Bei einem Nachbau mit abweichenden
Entitäts-IDs sind die Referenzen im YAML entsprechend anzupassen.

Die Oberfläche verwendet ausschliesslich integrierte Home-Assistant-Karten:

* Markdown-Karte für Titel, Name und automatische Statusbewertung.
* Drei Gauge-Karten für CPU, RAM und Massenspeicher-Auslastung.
* Entities-Karte für den letzten Systemstart und den belegten Speicher.
* History-Graph-Karte für den Ressourcenverlauf der letzten 60 Minuten.

.. figure:: ../../../_static/img/sem4/iot/Video_Portfolio_weiterer_Sensor/05_system_health_dashboard_bearbeitungsmodus.png
   :alt: Neu erstelltes Dashboard im Bearbeitungsmodus mit echten Messwerten.
   :width: 100%

   Dashboard nach dem Speichern der YAML-Konfiguration.

Automatische Ressourcenbewertung
--------------------------------

Ein Jinja-Template liest die drei prozentualen Auslastungswerte aus und
bewertet sie nach dem höchsten Schweregrad. Fehlende oder nicht numerische
Werte werden mit ``float(none)`` erkannt. In diesem Fall erscheint ein
Hinweis statt einer grünen Statusmeldung. Die Gauge-Karten verwenden
dieselben Schwellen für ihre farbigen Bereiche.

.. list-table:: Konfigurierte Anzeigegrenzen
   :header-rows: 1

   * - Ressource
     - Grün
     - Gelb ab
     - Rot ab
   * - CPU
     - Unter 70 %
     - 70 %
     - 85 %
   * - RAM
     - Unter 70 %
     - 70 %
     - 85 %
   * - Massenspeicher
     - Unter 75 %
     - 75 %
     - 90 %

Diese Schwellen sind selbst gewählte Anzeigegrenzen für das Portfolio,
keine allgemeingültigen technischen Grenzwerte. Es handelt sich um eine
visuelle Statusbewertung, nicht um eine externe Alarmierung oder eine
automatische Abschaltung.

.. plantuml::

   @startuml
   skinparam shadowing false
   start
   :CPU, RAM und Massenspeicher auslesen;
   if (Alle drei Werte numerisch?) then (ja)
     if (CPU >= 85 % oder RAM >= 85 %\noder Massenspeicher >= 90 %?) then (ja)
       :Rot – Hohe Auslastung;
     else (nein)
       if (CPU >= 70 % oder RAM >= 70 %\noder Massenspeicher >= 75 %?) then (ja)
         :Gelb – Erhöhte Auslastung;
       else (nein)
         :Grün – Ressourcen im grünen Bereich;
       endif
     endif
   else (nein)
     :Messwerte nicht verfügbar;
   endif
   stop
   @enduml

Funktionsnachweis
-----------------

Nach dem Speichern und Verlassen des Bearbeitungsmodus steht das fertige
Dashboard direkt über die Home-Assistant-Seitenleiste zur Verfügung.
Alle fünf Sensoren liefern Werte. Im finalen Screenshot sind folgende
Messwerte zu sehen:

.. list-table:: Ergebnis des praktischen Tests
   :header-rows: 1
   :widths: 42 30 28

   * - Funktion
     - Ergebnis
     - Bewertung
   * - CPU-Auslastung
     - 2 %
     - Grün
   * - RAM-Auslastung
     - 25,9 %
     - Grün
   * - Massenspeicher-Auslastung /config
     - 34,9 %
     - Grün
   * - Belegter Massenspeicher /config
     - 10,30 GiB
     - Sichtbar
   * - Letzter Systemstart
     - Vor ca. 1 Stunde
     - Sichtbar
   * - Ressourcenverlauf
     - Drei Kurven sichtbar
     - Funktioniert
   * - Statusbewertung
     - Ressourcen im grünen Bereich
     - Korrekt

.. figure:: ../../../_static/img/sem4/iot/Video_Portfolio_weiterer_Sensor/06_system_health_dashboard_final.png
   :alt: Fertiges System Health Dashboard mit drei Gauges, Systeminformationen und Verlauf.
   :width: 100%

   Fertiges System Health Dashboard im normalen Ansichtsmodus mit
   Live-Messwerten, automatischer Statusbewertung und Ressourcenverlauf.

Zwischen dem ersten Dashboard-Screenshot und der finalen Ansicht stieg die
RAM-Auslastung von 25,7 % auf 25,9 %. Das Verlaufsdiagramm zeigt zudem
Schwankungen der CPU-Auslastung. Damit ist die Aktualisierung der Messwerte
nachgewiesen. Da die Sensoren erst kurz zuvor aktiviert wurden, ist noch
nicht die gesamte dargestellte Stunde mit Daten gefüllt.

Die gelben und roten Schwellen sowie die Behandlung fehlender Werte sind
in der Konfiguration implementiert. Ein praktischer Belastungstest bis zu
diesen Schwellen wurde nicht durchgeführt. Für den Nachweis ist keine
absichtliche Überlastung der VM erforderlich.

Videonachweis
-------------

Das Demonstrationsvideo ergänzt die Screenshots. Es zeigt die installierte
Integration, die aktivierten Entitäten und das fertige Dashboard mit den
aktuellen Messwerten sowie dem Ressourcenverlauf.

.. youtube:: r1UoDVa56Q4

Fazit
-----

Mit System Monitor habe ich fünf zusätzliche Software-Sensoren in Home
Assistant integriert und ein eigenes System Health Dashboard erstellt.
Die Live-Anzeigen, der historische Verlauf und die grüne Statusbewertung
funktionieren in meiner VirtualBox-Umgebung. Damit kann ich die Ressourcen
von Home Assistant beobachten, ohne zusätzliche Hardware anzuschliessen
oder bestehende IoT-Flows zu verändern. Die technische Erweiterung ist
umgesetzt und mit Screenshots dokumentiert.

Vollständiger YAML-Code
-----------------------

Die nachfolgende Konfiguration entspricht dem für den praktischen Test
bereitgestellten Dashboard-Code mit den fünf tatsächlichen Entitäts-IDs.
Sie kann direkt im RAW-Konfigurationseditor eines neuen Dashboards
verwendet werden.

:download:`system_health_dashboard.yaml herunterladen <code/Video_Portfolio_weiterer_Sensor/system_health_dashboard.yaml>`

.. literalinclude:: ../../../_static/code/Video_Portfolio_weiterer_Sensor/system_health_dashboard.yaml
   :language: yaml
   :linenos:

Quellen
-------

* `Home Assistant – System Monitor <https://www.home-assistant.io/integrations/systemmonitor/>`_
* `Home Assistant – Dashboards <https://www.home-assistant.io/dashboards/dashboards/>`_
* `Home Assistant – Gauge Card <https://www.home-assistant.io/dashboards/gauge/>`_
* `Home Assistant – Markdown Card <https://www.home-assistant.io/dashboards/markdown/>`_
* `Home Assistant – History Graph Card <https://www.home-assistant.io/dashboards/history-graph/>`_
