Realisierungsbericht – Smart Window
===================================

.. list-table::
   :class: meta-header-grid
   :widths: 65 35

   * - **Autor:** Haiko Nuding

       **Logo-Design:** Caroline Hodel

       **Modul:** IoT – Semester 04

       **Datum:** 17.12.2026

       **Version:** 0.14.0

       **Status:** Zwei Sensorknoten funktional integriert; Warnlogik, Endmontage und Abnahme offen.
     - .. image:: ../../../_static/img/sem4/iot/Smart_Window/tofu_smart_window_logo.jpg
          :alt: Smart Window – Projektlogo
          :width: 330px

Ich realisiere ein IoT-System zur unabhängigen Überwachung zweier Fenster
und des Raumklimas. Home Assistant visualisiert die Sensordaten; eine
eigene Python-Anwendung soll daraus später Warnungen und Erinnerungen
ableiten. Massgebend sind die Anforderungen A01–A10 und Testfälle T01–T18
im :doc:`Konzeptbericht <Konzept>`. Die formelle Konzeptfreigabe ist noch
nicht nachgewiesen.

**Ergebnis am 17.12.2026:** Beide gelöteten Sensorknoten liefern gleichzeitig
Fensterzustand, Temperatur und relative Luftfeuchtigkeit an Home Assistant.
Die Hardware ist funktional, aber noch nicht im endgültigen Gehäuse montiert.

.. contents:: Kapitelübersicht
   :depth: 2
   :local:

Realisierungsübersicht
----------------------

.. list-table:: Meilensteine und Projektstand
   :header-rows: 1
   :widths: 22 38 40

   * - Datum
     - Arbeitspakete
     - Ergebnis
   * - 12.–13.12.2026
     - AP01–AP02: Material und Entwicklungsumgebung
     - Material erfasst; USB, Docker, WLAN, API und OTA erprobt.
   * - 13.12.2026
     - AP03–AP05: Prototyp
     - Beide Reedkontakte am Breadboard funktional geprüft.
   * - 15.12.2026
     - AP05.1: Architekturentscheid
     - Zwei eigenständige ESP32 mit identischer GPIO-Belegung.
   * - 15.–16.12.2026
     - AP06 / AP06.1: Sensorintegration und Fertigung
     - Zwei Streifenrasterplatinen gefertigt; beide SHT31 funktional geprüft.
   * - 15.–16.12.2026
     - AP07–AP07.2: Visualisierung
     - Digital Twin und Dashboard mit realen Sensorwerten.
   * - Offen
     - AP08: Eigene Software
     - Warnregeln, Zustellkanal und Fehlerbehandlung.
   * - Offen
     - AP09: Montage und Abnahme
     - Gehäuse, Dauerbetrieb, Gesamttests.
   * - Bis 18.12.2026 (geplant)
     - AP10: Dokumentation (09A)
     - Realisierungsbericht in Finalisierung.

Der Bericht dokumentiert die realisierte Lösung. Frühere Anschlussentwürfe,
Build-Protokolle und wiederkehrende Befehle sind nicht Teil der aktuellen
Hardwarebeschreibung. Die Bedienabläufe stehen in :doc:`Entwickler_Workflows`.

Material und Systemarchitektur (AP01–AP05.1)
--------------------------------------------

Materialbestand (AP01)
~~~~~~~~~~~~~~~~~~~~~~

Am 12.12.2026 habe ich die Bestellung von Bastelgarage anhand des
Lieferscheins kontrolliert. Alle sieben Artikelpositionen waren vorhanden;
die elf Inventarfotos belegen den Wareneingang, nicht die elektrische
Funktion oder einzeln gezählte Set-Inhalte.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/01_material/00_lieferschein.png
   :alt: Lieferschein von Bastelgarage mit sieben Artikelpositionen
   :width: 85%
   :align: center

   Lieferschein vom Wareneingang als Grundlage des Soll-Ist-Abgleichs.

.. list-table:: Beschaffte Hardware und tatsächlicher Einsatz
   :header-rows: 1
   :widths: 25 35 40

   * - ID / Artikel
     - Bestand
     - Einsatz
   * - HW-01 / 420016
     - 1 × Breadboard MB-102
     - Prototyp; nicht in der Endlösung.
   * - HW-02 / 420027
     - 1 × Dupont-Set, 60 Stück, 10 cm
     - Prototyp und Verbindungsleitungen.
   * - HW-03 / 420310
     - 3 × Reedkontakt-Set
     - 2 im Einsatz, 1 Reserve.
   * - HW-04 / 420538
     - 1 × LIYY 2 × 0,25 mm², 10 m
     - Für die Verlängerung bei der Endmontage vorgesehen.
   * - HW-05 / 421574
     - 2 × SHT31, wetterfeste Ausführung
     - Je ein Sensor pro Knoten.
   * - HW-06 / 421926
     - 2 × FireBeetle ESP32-E (DFR0654-F)
     - Beide im Einsatz; kein Reservecontroller.
   * - HW-07 / 425430
     - 1 × Widerstandsset, 600 Stück, ¼ W, 1 % laut Bestellung
     - 10 kΩ als Pull-up-Sollwert; tatsächliche Werkstattbauteile separat prüfen.

**Fotografischer Inventarnachweis**

Die elf Originalaufnahmen dokumentieren sämtliche bestellten
Artikelpositionen. Die Bildnummern bei HW-03, HW-05 und HW-06 kennzeichnen
separat fotografierte Exemplare, nicht deren spätere WIN-Zuordnung.
Die Fotos sind zur besseren Übersicht in zwei Bildtafeln zusammengefasst.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/01_material/material_fotoinventar_01.jpg
   :alt: Sechs Originalfotos: Breadboard, Dupont-Kabel, drei Fensterkontakt-Sets und LIYY-Kabel
   :width: 85%
   :align: center

   Wareneingang, Teil 1: Prototypmaterial und drei Fensterkontakte (HW-01 bis HW-04).

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/01_material/material_fotoinventar_02.jpg
   :alt: Fünf Originalfotos: zwei SHT31, zwei FireBeetle und ein Widerstandsset
   :width: 85%
   :align: center

   Wareneingang, Teil 2: Sensorik, Mikrocontroller und Widerstände (HW-05 bis HW-07).

Ergänzende Hilfsmittel (AP02.1)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Am 12.12.2026 beschaffte bzw. organisierte ich zusätzliches Zubehör.
Die IDs bleiben als Referenzen für die Endmontage erhalten.

.. list-table:: Ergänzende Hilfsmittel und Einsatz
   :header-rows: 1
   :widths: 13 39 48

   * - ID
     - Zubehör / Bestand
     - Einsatz und Abgrenzung
   * - HM-01
     - USB-A-auf-USB-C-Datenkabel, 1 m
     - Erstprogrammierung am Windows-PC.
   * - HM-02
     - WAGO 221-412, 16 Stück laut Verpackung
     - Für Leitungsverlängerungen vorgesehen; nicht als SHT31-Breadboard-Adapter verwendet.
   * - HM-04
     - Zwei Apple-USB-Netzteile (USB-A und USB-C)
     - Separate 5-V-Versorgung; konkrete Typenschilder und Dauerbetrieb noch prüfen.
   * - HM-05
     - Zwei Rollen Steffen Isolierband, je 15 mm × 10 m
     - Ergänzender Leitungsschutz; kein Ersatz für Zugentlastung.
   * - HM-06
     - tesa Powerstrips Small, 14 Stück laut Verpackung
     - Lösbare Montage von Reedkontakten und Magneten vorgesehen; Haftung am Fenster prüfen.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/01_material/material_hilfsmittel_fotoinventar.jpg
   :alt: Fünf Originalfotos: USB-Kabel, WAGO-Klemmen, Apple-Netzteile, Isolierband und Powerstrips
   :width: 85%
   :align: center

   Zusätzlich organisierte Hilfsmittel vom 12.12.2026 (HM-01, HM-02, HM-04 bis HM-06).

Für die Fertigung kamen zwei Streifenrasterplatinen, steckbare
Schraubklemmen, Anschlussstifte, Drahtbrücken und Lötmaterial hinzu.
Die endgültige Verlängerung, Zugentlastung und Befestigung sind noch offen.

Erste USB-Inbetriebnahme (AP02, 12.12.2026)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Am 12.12.2026 packte ich den ersten FireBeetle ESP32-E (HW-06) aus
und verband ihn über das USB-A-auf-USB-C-Datenkabel (HM-01) mit meinem
Windows-PC. Die grüne LED leuchtete. Die bereits angelöteten Buchsenleisten
ermöglichten einen lötfreien Anschluss über Jumperkabel; die zusätzlich
gelieferten Stiftleisten benötigte ich dafür nicht. Zu diesem Zeitpunkt
waren weder das Breadboard noch Sensoren angeschlossen.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/02_hardwareaufbau/firebeetle_usb_erstinbetriebnahme.png
   :alt: FireBeetle mit angeschlossenem USB-C-Kabel, grüner LED und Anschlussleisten
   :width: 60%
   :align: center

   Erster USB-Testaufbau des FireBeetle ohne externe Sensorik (12.12.2026).

Im Windows-Geräte-Manager erschien ``USB-SERIAL CH340K (COM7)``.
Damit war die USB-Erkennung bestätigt; eine zusätzliche Treiberinstallation
war nicht erforderlich. Die eigene Firmware installierte ich anschliessend
über ESPHome Web (siehe Entwicklungsumgebung und Firmware).

Lötfreier Prototyp (AP03–AP05, 13.12.2026)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Die Kommunikationsgrundlage entstand bei der Firmware-Inbetriebnahme:
Nach ERR-01 wechselte ich vom 5-GHz-WLAN auf das vom ESP32 unterstützte
2,4-GHz-WLAN. Damit waren WLAN und verschlüsselte Native API verfügbar;
auch die anschliessenden verschlüsselten OTA-Updates waren erfolgreich.

**Erster Fensterkontakt (AP03–AP04):** Ich bereitete drei Jumperkabel
für 3V3, GND und GPIO25 vor und baute den Schaltkreis bei getrennter
Stromversorgung auf dem MB-102 auf. Den 10-kΩ-Pull-up-Widerstand
identifizierte ich anhand der Bündelbeschriftung und der Farbringe;
eine unabhängige Widerstandsmessung lag nicht vor. Die Anschlussdrähte
bog ich vorsichtig und steckte die Reedkontaktleitungen direkt ins
Breadboard. Löten oder zusätzliche Verbindungsklemmen waren für diesen
Versuch nicht erforderlich.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/02_hardwareaufbau/breadboard_window_contact_1.png
   :alt: MB-102 mit Widerstand, Jumperkabeln und angeschlossenem Reedkontakt
   :width: 60%
   :align: center

   Erster vollständiger Sensoraufbau auf dem Breadboard (13.12.2026).

Beim wiederholten Betätigen des Magneten erkannte ESPHome die Zustandswechsel.
Auch Home Assistant zeigte Open und Closed wie erwartet an. Das
Aktivitätsprotokoll enthält sechs aufeinanderfolgende Zustandsmeldungen;
es belegt die Zustandsfolge, nicht die Übertragungslatenz.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/04_esphome/homeassistant_window_contact_1_test.png
   :alt: Home-Assistant-Geräteseite mit Sensor Window Contact 1 und wiederholten Open- und Closed-Meldungen
   :width: 85%
   :align: center

   Erster durchgängiger Funktionstest vom Reedkontakt bis Home Assistant (13.12.2026, frühere Prototypphase).

**Zweiter Fensterkontakt (AP05):** Anschliessend erweiterte ich denselben
Tischaufbau um einen zweiten Reedkontakt, einen weiteren 10-kΩ-Pull-up
und ein zusätzliches Jumperkabel. Beide Kontakte funktionierten am
Breadboard mit einem ESP32. Die getrennten Signalknoten ermöglichten
unabhängige Zustandswechsel beider Kontakte.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/02_hardwareaufbau/breadboard_two_window_contacts.png
   :alt: Erweiterter Tischaufbau mit FireBeetle, Breadboard und zwei Reedkontakten
   :width: 60%
   :align: center

   Erweiterter Breadboard-Prototyp mit zwei Fensterkontakten (13.12.2026).

Architekturentscheid: zwei autonome Knoten (AP05.1)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Architekturwechsel (AP05.1):** Wegen der getrennten Fensterpositionen
und der kurzen Sensorleitungen entschied ich mich am 15.12.2026 für die
**Variante B aus dem Konzept**: einen eigenständigen Sensorknoten je Fenster.
Nachdem WIN2 an GPIO26 dauerhaft Closed meldete (ERR-02), vereinheitlichte
ich beide Knoten auf GPIO25. Der Wiederholungstest war erfolgreich.

Für die Einzeltests verwendete ich das vorhandene Breadboard nacheinander
mit beiden FireBeetle. Damit konnte ich die gleiche Schaltung an beiden
Controllern prüfen, bevor ich die endgültigen Baugruppen fertigte.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/02_hardwareaufbau/ap05_1_beide_firebeetle_20261215.jpg
   :alt: Zwei FireBeetle ESP32-E neben dem gemeinsam genutzten MB-102-Breadboard
   :width: 85%
   :align: center

   Beide FireBeetle beim Architekturwechsel (15.12.2026); der Tischaufbau dokumentiert die Einzeltests, noch nicht den gleichzeitigen Sensorbetrieb.

**Übergang zur Platine (AP06.1):** Die Aderendhülsen der SHT31 liessen sich
am MB-102 nicht zuverlässig anschliessen. Deshalb überführte ich die
erprobte Reedkontakt-Schaltung am 16.12.2026 auf zwei Streifenrasterplatinen
mit steckbaren Schraubklemmen. Erst dort konnten beide Klimasensoren
vollständig funktional geprüft werden.

Beide Controller nutzen denselben elektrischen Aufbau. Das reduziert
Verdrahtungsvarianten und erleichtert Wartung sowie Fehlersuche. Jeder
Knoten hat eine eigene Geräteidentität, einen eigenen API-Schlüssel und
einen eigenen I2C-Bus. Die Knoten werden nicht elektrisch miteinander
verbunden; Home Assistant führt ihre Daten zusammen.

.. list-table:: Zuordnung der realisierten Sensorknoten
   :header-rows: 1
   :widths: 34 33 33

   * - Merkmal
     - WIN1
     - WIN2
   * - Gerätename
     - Smart Window 01
     - Smart Window 02
   * - Home-Assistant-Bereich
     - Kitchen
     - Living Room
   * - Hostname
     - ``smart-window-01.local``
     - ``smart-window-02.local``
   * - Fenstersensor
     - Window Contact 1
     - Window Contact 2
   * - Klimasensor
     - SHT31: Temperature / Humidity
     - SHT31: Temperature / Humidity

Der Datenfluss ist für beide Knoten gleich: Reedkontakt und SHT31 liefern
Signale an den FireBeetle; ESPHome stellt sie über WLAN und die verschlüsselte
Native API in Home Assistant bereit. Das Dashboard und der Digital Twin
nutzen diese Entitäten. Die eigene Warnlogik wird in AP08 ergänzt.

Entwicklungsumgebung und Firmware (AP02, AP06)
----------------------------------------------

Containerbetrieb und Konfiguration
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Anstelle der bisherigen Home-Assistant-OS-Umgebung in VirtualBox betreibe
ich das Projekt lokal auf Windows mit Docker Desktop (WSL 2) und Docker
Compose. Das separate Git-Repository ``smart-window`` enthält die
versionierte Konfiguration; die laufende Instanz heisst TofuHome.
Die spätere Migration auf Ubuntu Server bleibt ausserhalb des bisherigen
Abgabeumfangs.

.. list-table:: Eingesetzte Software
   :header-rows: 1
   :widths: 40 60

   * - Komponente
     - Version / Konfiguration
   * - Docker CLI / Compose
     - 29.1.3 / v2.40.3-desktop.1
   * - Docker Desktop
     - Linux-Container mit WSL 2
   * - Home Assistant
     - 2026.12.2
   * - ESPHome
     - 2026.11.3 (Device Builder 1.28.2)
   * - ESP-IDF
     - 5.5.6 (frühere aufgelöste Konfiguration)
   * - Floorplan 3D
     - 0.13.0

**Deployment:** Beide Container laufen im separaten Bridge-Netzwerk
``smart-window-network``. Die Weboberflächen sind an die Loopback-Adresse
des Windows-PCs gebunden; die Zeitzone ist ``Europe/Zurich``. Die
Image-Versionen sind in ``.env.example`` festgelegt. Die lokale ``.env``
musste bei der Erstinbetriebnahme von ``stable`` auf diese Versionen
angepasst werden.

.. list-table:: Dienste und persistente Konfiguration
   :header-rows: 1
   :widths: 25 37 38

   * - Dienst
     - Lokale Weboberfläche
     - Bind-Mount
   * - Home Assistant
     - ``http://localhost:8123``
     - ``./data/homeassistant:/config``
   * - ESPHome
     - ``http://localhost:6052``
     - ``./data/esphome:/config``

* **Quellen:** ``esphome/`` und ``homeassistant/`` im Git-Repository.
* **Laufzeit:** ``data/`` enthält Containerkonfigurationen, Metadaten und
  Build-Artefakte; es erfolgt keine automatische Synchronisation.
* **Secrets:** WLAN-Daten und individuelle 32-Byte-API-Schlüssel
  (Base64-kodiert) stehen in der lokalen ``secrets.yaml``. Die Vorlage
  enthält nur Platzhalter. ``.env``, Zugangsdaten, Firmware-Binaries und
  private Backups gehören nicht ins Repository.

.. important::

   Änderungen zuerst in den Quelldateien pflegen und anschliessend gezielt
   in das Laufzeitverzeichnis kopieren. Ein Container-Neustart ersetzt
   keine Dateien in den Bind-Mounts. Persistente Home-Assistant-Daten
   dürfen nicht pauschal gelöscht werden.

Firmware der beiden Sensorknoten
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Erstinstallation (12.–13.12.2026):** Da der Linux-Container keinen
direkten Zugriff auf den zuvor erkannten Windows-COM-Port hatte,
installierte ich die selbst kompilierte ``firmware.factory.bin`` über
ESPHome Web im Browser. Eine
zusätzliche USB-Durchreichung war nicht erforderlich. Weitere Updates
führte ich verschlüsselt per OTA durch.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/04_esphome/esphome_web_installation_success.png
   :alt: ESPHome Web mit Erfolgsmeldung nach der USB-Installation
   :width: 85%
   :align: center

   Erfolgreiche Erstinstallation der eigenen Firmware über USB (13.12.2026).

**Umstellung auf zwei Geräte (15.12.2026):** Ich legte zwei eigenständige
YAML-Konfigurationen mit getrennten Geräteidentitäten und Schlüsseln an.
Nach der zweiten USB-Installation waren beide Geräte gleichzeitig im
ESPHome Device Builder online. Dieser Zwischenstand belegt die
Kommunikation, noch nicht den gleichzeitigen Betrieb aller Sensoren.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/04_esphome/ap05_1_both_nodes_online.png
   :alt: ESPHome Device Builder mit Smart Window 01 und 02 im Online-Status
   :width: 50%
   :align: center

   Beide eigenständigen ESPHome-Geräte gleichzeitig online, 15.12.2026.

Die GPIO-Belegung wurde nach der Fehlerdiagnose ERR-02 vereinheitlicht.

Die aktuellen Dateien ``esphome/smart-window-01.yaml`` und
``esphome/smart-window-02.yaml`` enthalten die folgenden gemeinsamen
Sensorabschnitte. Der Ausschnitt stammt aus der Konfiguration von WIN1;
bei WIN2 ändern sich nur Name und ID des Fensterkontakts.

.. code-block:: yaml
   :caption: Aktuelle Sensor-Konfiguration (WIN1; WIN2 mit eigener Sensor-ID)

   binary_sensor:
     - platform: gpio
       name: "Window Contact 1"
       id: window_contact_1
       device_class: window
       pin:
         number: GPIO25
         mode: INPUT
         inverted: false
       filters:
         - delayed_on_off: 50ms

   i2c:
     sda: GPIO21
     scl: GPIO22
     scan: true
     frequency: 50kHz

   sensor:
     - platform: sht3xd
       address: 0x44
       temperature:
         name: "Temperature"
         id: room_temperature
       humidity:
         name: "Humidity"
         id: room_humidity
       update_interval: 5s

**Konfigurationsstand:** I2C-Adresse ``0x44``, Busfrequenz 50 kHz,
Messintervall 5 s, GPIO25 als Eingang mit externem Pull-up und
Entprellung 50 ms. Die verschlüsselte Native API nutzt TCP 6053, verschlüsseltes
OTA TCP 3232. Die Schlüsselreferenzen heissen ``api_encryption_key_01``
und ``api_encryption_key_02``.

.. note::

   Das aktuelle YAML konfiguriert ein Intervall von 5 s; der Konzepttest
   T03 und die README nennen noch 30 s. Der tatsächlich geflashte Stand
   und das gemessene Aktualisierungsintervall sind separat zu bestätigen.
   Ein aufgezeichnetes I2C-Startscan-Protokoll liegt nicht vor.

Der wiederkehrende Ablauf (Synchronisation, Validierung, Build und OTA)
ist in :doc:`Entwickler_Workflows` beschrieben. Als Nachweis der
Kommunikationsgrundlage sind erfolgreiche USB-Installationen, WLAN/API-
Verbindungen und fünf verschlüsselte OTA-Uploads aus der Entwicklungsphase
dokumentiert.

Hardware-Realisierung auf Streifenrasterplatinen (AP06.1)
---------------------------------------------------------

Am **16.12.2026** arbeitete ich mit Michel Hodel in seiner Werkstatt.
Dort lernte ich die mechanische Vorbereitung, das Löten, die optische
Kontrolle und die elektrische Prüfung einer Streifenrasterplatine.

Wir fertigten zwei baugleiche Platinen mit steckbaren Schraubklemmen.
Die folgende Aufnahme zeigt die ursprünglichen SHT31-Anschlussenden,
die sich auch mit kurzen Dupont-Stiften nicht zuverlässig verbinden
liessen.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/04_esphome/ap06_sht31_aderendhuelsen.jpg
   :alt: SHT31-Sensorleitung mit vier farbigen Adern und Aderendhülsen
   :width: 60%
   :align: center

   Originalanschluss des SHT31: Die Aderendhülsen waren der Grund für den Wechsel auf eine steckbare Schraubklemme.

Mechanische Planung und Vorbereitung
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Für beide Platinen führten wir dieselben Arbeitsschritte durch:

#. Bauteilpositionen, Klemmenorientierung und Befestigungspunkte planen.
#. Streifenrasterplatine (Raster 2,54 mm) ausmessen, zuschneiden und die
   Schnittkanten schleifen.
#. Vier Befestigungsbohrungen pro Platine vorbereiten und entgraten.
#. Die achtpolige steckbare Schraubklemme mechanisch für den vorgesehenen
   Aufbau anpassen.

Die Klemme ermöglicht den Austausch eines Sensors ohne erneutes Löten
an der Platine. Im Gehäuse müssen der Steckverbinder und die Schrauben
zugänglich bleiben; eine Zugentlastung schützt die Leitungen.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/06_hardware_realisierung/ap06_1_klemme_montage.jpg
   :alt: Mechanisch vorbereitete Streifenrasterplatine mit Klemme und vier Bohrungen
   :width: 60%
   :align: center

   Vorbereitete Platine: Befestigungsbohrungen und steckbare Schraubklemme.

Elektrische Planung und Anschlussbelegung
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Die durchgehenden Kupferstreifen auf der Lötseite bilden die Basis der
Verdrahtung. Durch definierte Leiterbahnunterbrechungen und Drahtbrücken
entstehen die benötigten elektrischen Netze. Beide Knoten verwenden den
gleichen Anschlussplan. K1 liegt auf der Seite der roten SHT31-Ader,
K8 am gegenüberliegenden Ende.

.. list-table:: Klemmenbelegung je Sensorknoten (Planabgleich)
   :header-rows: 1
   :widths: 13 20 32 35

   * - Klemme
     - Signal
     - Sensorader
     - FireBeetle
   * - K1
     - 3,3 V
     - Rot (SHT31)
     - 3V3; Versorgung und Pull-up
   * - K2
     - GND
     - Schwarz (SHT31)
     - GND
   * - K3
     - SCL
     - Gelb (SHT31)
     - GPIO22 / SCL
   * - K4
     - SDA
     - Grün (SHT31)
     - GPIO21 / SDA
   * - K5
     - Fensterkontakt
     - Weiss / Grau (Reedkontakt)
     - GPIO25 / D2
   * - K6
     - GND
     - Weiss / Grau (Reedkontakt)
     - GND
   * - K7
     - Reserve
     - –
     - Nicht belegt laut Plan
   * - K8
     - Reserve
     - –
     - Nicht belegt laut Plan

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/06_hardware_realisierung/ap06_1_klemmenplan.svg
   :alt: Klemmen K1 bis K8 mit Versorgung, I2C und Reedkontakt
   :width: 60%
   :align: center

   Anschlussplan der realisierten Baugruppen mit externem 10-kΩ-Pull-up (logische Darstellung).

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/06_hardware_realisierung/ap06_1_firebeetle_pinplan.svg
   :alt: FireBeetle-Pinplan in Rückseitenansicht
   :width: 60%
   :align: center

   FireBeetle ESP32-E: Pinbelegung in Rückseitenansicht, USB-C oben.

**Signalprinzip des Reedkontakts:** Der externe Pull-up (Sollwert 10 kΩ)
verbindet GPIO25 mit 3V3. Bei geschlossenem Kontakt zieht der Reedkontakt
den Eingang auf GND; bei geöffnetem Kontakt hält der Widerstand ihn auf
HIGH. ESPHome verwendet keine Signalumkehr.

.. list-table:: Zuordnung der Fensterzustände
   :header-rows: 1
   :widths: 25 25 25 25

   * - Magnet
     - Reedkontakt
     - GPIO25
     - Home Assistant
   * - Am Kontakt
     - Geschlossen
     - LOW / OFF
     - Closed
   * - Entfernt
     - Offen
     - HIGH / ON
     - Open

.. note::

   Der Anschlussplan ist anhand der übergebenen Werkstattpläne und der
   YAML-Dateien abgeglichen. Die exakten Rasterkoordinaten aller
   Leiterbahntrennungen, Widerstandswerte und Durchgangsmessungen sind
   nicht vollständig dokumentiert. Vor einem Nachbau oder Sensortausch
   die tatsächliche Belegung und Polarität prüfen.

Leiterbahnunterbrechungen, Bestückung und Reinigung
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

#. **Leiterbahntrennung:** Kupferstreifen mit einem Bohrer gezielt
   unterbrechen, ohne die Trägerplatine vollständig zu durchbohren.
   Michel zeigte mir die kontrollierte Tiefenbegrenzung; die genaue
   Einstellung bzw. Vorrichtung wurde nicht protokolliert.
#. **Optische Kontrolle:** Trennstellen mit einer Kamera vergrössert
   prüfen, insbesondere auf verbliebene Kupferreste.
#. **Bestückung und Löten:** Anschlussstifte, Schraubklemmen, Widerstände
   und Drahtbrücken gemäss den benötigten Netzen einsetzen und verlöten.
   Auf unbeabsichtigte Lötbrücken achten.
#. **Nachbearbeitung:** Bearbeitungsreste und Grate entfernen, Platinen
   reinigen und als WIN1 bzw. WIN2 kennzeichnen.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/06_hardware_realisierung/ap06_1_loetseite.jpg
   :alt: Kupferstreifen, Lötstellen und bearbeitete Trennstellen auf der Rückseite
   :width: 60%
   :align: center

   Lötseite einer Baugruppe nach der Bearbeitung und Reinigung.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/06_hardware_realisierung/ap06_1_detail_win2.jpg
   :alt: WIN2 mit FireBeetle, Schraubklemme, Widerständen und Verbindungsleitungen
   :width: 60%
   :align: center

   Detail von WIN2: bestückte Platine mit steckbarer Sensorverbindung.

Die weissen axialen Widerstände sind auf der Aufnahme erkennbar. Ihre
genaue Bauart und der tatsächlich verbaute Nennwert sind ohne Aufdruck
oder Messung nicht sicher bestimmt. Auch das verwendete Reinigungsmittel
wurde nicht protokolliert.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/06_hardware_realisierung/ap06_1_beide_knoten.jpg
   :alt: Zwei fertig bestückte Streifenrasterplatinen mit angeschlossenen Sensorleitungen
   :width: 60%
   :align: center

   WIN1 und WIN2 nach der Fertigung am 16.12.2026; die Gehäusemontage steht noch aus.

Elektrische Prüfung und Inbetriebnahme
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Gemeinsam prüften wir die Anschlüsse und Funktionen beider Platinen.
Nach der in der Fehlerdiagnose beschriebenen Störung funktionierten
beide Baugruppen.

.. warning::

   Vor Arbeiten an den Anschlüssen die Stromversorgung vollständig
   trennen. Vor dem Einschalten Polarität, Kurzschlussfreiheit und
   Durchgang der vorgesehenen Netze prüfen. Eine optische Kontrolle
   ersetzt keine elektrische Messung. Die Werkstattprüfung ist bestätigt,
   jedoch fehlen Einzelmesswerte und ein vollständiges Messprotokoll.

Visualisierung in Home Assistant (AP07–AP07.2)
----------------------------------------------

Digital Twin (AP07.1)
~~~~~~~~~~~~~~~~~~~~~

Am 15.–16.12.2026 realisierte ich zusätzlich zum klassischen Dashboard
ein räumliches Modell der Wohnung. Ziel war, Sensorwerte unmittelbar
den Räumen und Fenstern zuzuordnen.

**Vom LiDAR-Grundriss zum digitalen Modell:**

#. Die Karte meines Dreame L40 Ultra CE mit dem Dreame Map Exporter in
   einer separaten Docker-Umgebung exportieren. Nach Installation der
   fehlenden Python-Abhängigkeit ``mini-racer`` und Auswahl der Cloud-Region
   ``eu`` erhielt ich PNG, JSON-Zusammenfassung und DXF in Millimetern.
#. Kartengeometrie in das JSON-Format von Floorplan 3D überführen,
   unregelmässige LiDAR-Konturen korrigieren und Wände begradigen.
#. Räume benennen, Balkon vom Wohnzimmer trennen und Türen, Durchgänge,
   Fenster sowie einen kleinen Abstellraum ergänzen. Das Modell v0.5 mit
   acht Bereichen wurde visuell bestätigt; die Masse sind Näherungswerte.
#. Floorplan 3D v0.13.0 zunächst in TestHome (Port 8097) erproben.
   Nach erfolgreichem Import die Integration in TofuHome (Port 8123)
   übernehmen. Im Planner über **Draw by hand → Import** die JSON-Datei
   v0.5 laden und speichern.

Der Dreame-Exporter und seine Cloud-Zugangsdaten werden im laufenden
Smart-Window-System nicht benötigt. Die separate Testumgebung hielt
Experimente von der eigentlichen Projektinstanz fern.

**Sensorzuordnung:** Temperatur und Feuchtigkeit werden dem jeweiligen
Raum zugeordnet, der Reedkontakt direkt dem Fensterobjekt. Die Option
``Exterior (open = warning)`` visualisiert ein offenes Fenster, ersetzt
aber keine zeitgesteuerte Warnlogik. Im Planner ordnete ich dem
Fensterobjekt über **Contact sensor** die jeweilige Entität zu.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/05_digital_twin/ap07_1_kitchen_sensorzuordnung.png
   :alt: Planner-Einstellungen für Kitchen mit Temperatur-, Feuchtigkeits- und Fensterkontaktentität
   :width: 60%
   :align: center

   Kitchen: Zuordnung der Raumklimaentitäten und von Window Contact 1 im Planner (16.12.2026).

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/05_digital_twin/ap07_1_living_room_sensorzuordnung.png
   :alt: Planner-Einstellungen für Living Room mit Temperatur-, Feuchtigkeits- und Fensterkontaktentität
   :width: 60%
   :align: center

   Living Room: Zuordnung der Raumklimaentitäten und von Window Contact 2 im Planner (16.12.2026).

Die beiden Einstellungsnachweise entstanden vor der Hardwarefertigung.
Die Klimaentitäten waren damals noch nicht verfügbar; der angezeigte
Status ``Not saved`` belegt noch keine dauerhafte Speicherung aller
Zuordnungen. Die späteren Live-Nachweise zeigen die funktionale Integration.

.. list-table:: Zuordnung im Wohnungsmodell
   :header-rows: 1
   :widths: 22 39 39

   * - Raum
     - Klimaentitäten
     - Fensterentität
   * - Kitchen
     - Smart Window 01: Temperature / Humidity
     - Window Contact 1 (Aussenfenster)
   * - Living Room
     - Smart Window 02: Temperature / Humidity
     - Window Contact 2 (Fenster zum Balkon)

Am 16.12.2026 betätigte ich den realen Reedkontakt von WIN2. Gemäss meiner
Rückmeldung wurde das Schliessen im 3D-Modell sichtbar dargestellt. Das
Video dokumentiert die Zustandsvisualisierung, keine motorische
Fenstersteuerung. Eine unabhängige Auswertung des Videos und der
entsprechende Kitchen-Livetest stehen noch aus.

.. youtube:: z-IsiVhNZ0Q

.. note::

   Der private Plan wurde in ``data/`` gesichert. Der gespeicherte
   Zuordnungsstand und die Area-Zuordnung von Living Room im Planner
   müssen noch überprüft werden. Editierbare Grundriss- und Cloud-Daten
   bleiben ausserhalb von Git; vor öffentlicher Verwendung des
   Dashboard-Screenshots die Freigabe prüfen.

Dashboard und gemeinsamer Funktionsnachweis (AP07, AP07.2)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Das Dashboard Smart Window ist über die Seitenleiste und lokal unter
``http://localhost:8123/smart-window/home`` erreichbar. Es kombiniert
die 3D-Ansicht mit den Statuskarten für Kitchen, Living Room und
Nachtüberwachung.

**Vorlauf vor der Hardwarefertigung:** Nach dem Import des Digital-Twin-
Modells v0.5 korrigierte ich die überlappenden Karten in Dashboard v0.4
mit einem dreispaltigen Layout und automatischer Kartenhöhe. Der
Projektkopf kombinierte das von Caroline Hodel gestaltete Logo mit Titel
und Beschreibung. Die Fensterzustände waren bereits sichtbar: Kitchen
meldete Open, Living Room Closed. Die SHT31 waren noch nicht angeschlossen;
ihre Werte erschienen als Gedankenstrich (``-``) im Dashboard bzw. als
``not available`` im Planner.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/05_digital_twin/ap07_smart_window_dashboard_v0_4.png
   :alt: Dashboard v0.4 mit Projektlogo, 3D-Wohnungsmodell und drei Statuskarten
   :width: 85%
   :align: center

   Gestaltungsmeilenstein v0.4 am 16.12.2026: integrierter Digital Twin und korrigiertes Kartenlayout, noch ohne gültige Klimawerte.

Die Floorplan-3D-Karte nutzt das gespeicherte Modell; die Markdown-Karten
finden die Sensoren über ``device_id()``, ``device_entities()`` und
Geräteklassen. Fehlende Klimawerte werden nicht durch erfundene
Messwerte ersetzt.

**Gemeinsamer Test am 16.12.2026:** Erst nach der Werkstattarbeit zeigte
das Dashboard neben den Fensterzuständen auch echte Temperatur- und
Feuchtigkeitswerte in Kitchen und Living Room. Damit gelang der erste
vollständige gemeinsame Funktionsnachweis aller sechs Sensorentitäten
mit angeschlossenen SHT31.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/06_hardware_realisierung/ap06_1_dashboard_live.png
   :alt: Smart-Window-Dashboard mit Digital Twin und sechs Sensorwerten
   :width: 85%
   :align: center

   Aktueller Dashboard-Nachweis: Kitchen geschlossen, Living Room geöffnet; beide Klimasensoren liefern Werte.

.. list-table:: Messwerte aus dem Dashboard (16.12.2026)
   :header-rows: 1
   :widths: 34 33 33

   * - Messgrösse
     - WIN1 / Kitchen
     - WIN2 / Living Room
   * - Fenster
     - Closed
     - Open
   * - Temperatur
     - 23,16 °C
     - 20,50 °C
   * - Relative Luftfeuchtigkeit
     - 37,16 %
     - 45,77 %
   * - Digital Twin (gerundet)
     - 23,2 °C / 37 %
     - 20,5 °C / 46 %

Die Messwerte sind aus dem Screenshot auf zwei Nachkommastellen
gerundet. Die Momentaufnahme belegt die Übertragung und Darstellung,
nicht die Messgenauigkeit, Latenz oder Dauerstabilität.

.. list-table:: Angezeigte Einstellungen der Nachtüberwachung (noch nicht aktiv)
   :header-rows: 1
   :widths: 55 45

   * - Parameter
     - Wert
   * - Temperaturüberwachung
     - 21:00 Uhr
   * - Fenstererinnerung
     - 23:00 Uhr
   * - Mindesttemperatur
     - 22 °C
   * - Kritische Temperatur
     - 19 °C
   * - Geräteausfall
     - 10 min

.. important::

   Die Nachtüberwachung zeigt erst geplante Einstellungen. Der Python-
   Service, die Benachrichtigungen und die Fehlerbehandlung sind noch nicht
   implementiert. Die angezeigten 10 Minuten für Geräteausfall weichen
   von den 2 Minuten in Konzepttest T11 ab; dieser Entscheid ist vor der
   Implementierung zu klären.

Wiederherstellung und Ablage (Dashboard v0.4)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

* **Dashboard-YAML:** ``smart-window-dashboard-v0.4.yaml`` ist für die
  Ablage im Schulrepository unter
  ``docs/_static/code/EigenesProjekt_smartwindow_dashboard/`` vorgesehen.
  Zur Wiederherstellung die YAML im Dashboard-Bearbeitungsmodus über das
  Drei-Punkte-Menü im **Raw configuration editor** einfügen. Floorplan 3D
  v0.13.0, das lokale Modell v0.5 und die passenden ESPHome-Entitäten
  müssen bereits vorhanden sein.
* **Projektlogo:** ``tofu_smart_window_logo.jpg`` im technischen Repository
  unter ``data/homeassistant/www/smart-window/`` ablegen. Die Markdown-Karte
  lädt es über ``/local/smart-window/tofu_smart_window_logo.jpg``.
  Für die Schuldokumentation ist die separate Ablage unter
  ``docs/_static/img/sem4/iot/Smart_Window/`` vorgesehen.

.. note::

   Beide Dateien fehlen in den bereitgestellten Archiven. Die Ablageorte
   sind vorgesehen, nicht als vorhandene Dateien bestätigt. Der Screenshot
   von v0.4 belegt das Layout, ersetzt aber keine exportierte Konfiguration.
   Die vollständige Wiederherstellung bleibt zu prüfen.

Fehlerdiagnose und technische Erkenntnisse
------------------------------------------

Die folgenden Probleme hatten Einfluss auf die realisierte Lösung.
Ich dokumentiere die wirksamen Massnahmen und unterscheide beobachtete
Symptome von nicht abschliessend nachgewiesenen Ursachen.

.. list-table:: Fehlerregister
   :header-rows: 1
   :widths: 23 30 47

   * - Referenz
     - Problem
     - Massnahme / Ergebnis
   * - ERR-01 / AP02
     - Keine WLAN-Verbindung im 5-GHz-Netz
     - 2,4-GHz-SSID gewählt, Secrets synchronisiert und Firmware per USB neu installiert. WLAN/API anschliessend erreichbar.
   * - AP05.1 / Secrets
     - Lokale Schlüsselgenerierung für WIN2 scheiterte
     - Reihenfolge und Arbeitsverzeichnis korrigiert; Validierung mit neuer Secret-Referenz erfolgreich. Keine Schlüsselwerte protokolliert.
   * - ERR-02 / AP05.1
     - WIN2 meldete dauerhaft Closed an GPIO26
     - Funktionierende Vergleichsschaltung getestet; auf GPIO25 vereinheitlicht. Zustandswechsel danach erfolgreich; physische Ursache offen.
   * - AP06.1 / SHT31
     - Fensterkontakt OK, Klima-Messwerte fehlen
     - Komponententausch und erneute Firmwareinstallation erfolgreich; Ursache offen.
   * - AP06.1 / WLAN
     - Keine Gerätekommunikation im Gast-WLAN
     - Mobiler Hotspot ermöglichte den Betrieb. Client-Isolation ist plausibel, aber nicht verifiziert.
   * - AP06.1 / Docker
     - Netzwerkänderungen nicht direkt übernommen
     - Persistente Konfiguration, Secrets und Zieladressen als mögliche Einflussfaktoren identifiziert; reproduzierbarer Wechsel noch offen.
   * - AP07 / Export
     - Kartenexport zunächst fehlgeschlagen
     - Python-Abhängigkeit ``mini-racer`` installiert, Cloud-Region ``eu`` gesetzt; Export erfolgreich.
   * - AP07 / Layout
     - Sensorkarten überlappten die 3D-Ansicht
     - Drei Spalten und automatische Kartenhöhe; in v0.4 korrigiert.

Vereinheitlichung der GPIO-Belegung (ERR-02)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Bei WIN2 blieb der Fensterzustand an GPIO26 trotz Vergleich mit der
funktionierenden Schaltung von WIN1 auf Closed. Ich verglich die
Quell- und Laufzeitkonfigurationen und verwendete anschliessend GPIO25
wie bei WIN1. Der Wiederholungstest am 15.12.2026 zeigte sieben
abwechselnde ON-/OFF-Meldungen in ESPHome und passende Open-/Closed-
Wechsel in Home Assistant. Damit war die Änderung funktional bestätigt;
ein physischer Defekt von GPIO26 wurde nicht nachgewiesen.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/04_esphome/ap05_1_gpio25_ha.png
   :alt: Home-Assistant-Geräteansicht von Smart Window 02 mit Zustandswechseln
   :width: 60%
   :align: center

   Wiederholungstest nach der GPIO25-Umstellung: Smart Window 02 mit erfolgreicher Open-/Closed-Aktivität.

Kontrollierter Komponententausch (AP06.1)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Beim ersten Test in der Werkstatt zeigte Home Assistant den Fensterzustand,
aber keine Klimawerte. Mit dem zweiten FireBeetle und funktional gleicher
Firmwarekonfiguration funktionierten alle Sensoren. Nach erneuter
Firmwareinstallation des ursprünglichen Controllers war auch dieser
funktionsfähig.

.. tip::

   Der Komponententausch mit einer bekannten funktionierenden Referenz
   grenzt die Fehlersuche ein. Ein permanenter Controllerdefekt ist weder
   bei diesem Fehler noch beim früheren GPIO26-Problem nachgewiesen.
   Ein unbeschalteter GPIO im INPUT-Modus ohne Pull-up ist undefiniert
   und allein kein Beleg für einen Defekt.

Netzwerkwechsel und persistente Daten (AP06.1)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Beim Wechsel vom Gast-WLAN auf den mobilen Hotspot zeigte sich, dass
korrekte WLAN-Zugangsdaten allein nicht ausreichen: PC und ESP32 müssen
sich im Netzwerk erreichen können. Ein PC im 5-GHz-Band kann mit einem
ESP32 im 2,4-GHz-Band kommunizieren, sofern das Netzwerk dies zulässt.

Im aktuellen Repository verwenden WIN1 und WIN2 die festen ESPHome-
Zieladressen ``use_address: 172.20.10.2`` bzw. ``172.20.10.3``. Diese
Einträge sind **keine statischen IP-Zuweisungen** an die Geräte. Bei einem
DHCP-Wechsel können sie veralten. Auch bleiben Änderungen an Quell-YAML
und Secrets ohne erneute Bereitstellung vom Container unberücksichtigt.
Welche Cache- oder Konfigurationsdateien während der Werkstattarbeit
bereinigt wurden, ist nicht protokolliert.

Die nächste technische Verbesserung ist deshalb ein reproduzierbarer
Netzwerkwechsel: Zieladresse und Erreichbarkeit prüfen, Quell- und
Laufzeitdateien gezielt synchronisieren und erst danach neu bauen oder
flashen. Ein pauschales Löschen der persistenten Verzeichnisse ist keine
geeignete Fehlerbehebung.

Testnachweise und Abnahme (AP09)
--------------------------------

Die Inbetriebnahmeprüfungen zeigen, dass die technische Grundfunktion
besteht. Insbesondere sind wiederholte Open-/Closed-Wechsel für beide
Kontakte am Tisch sowie verschlüsselte API-Kommunikation und OTA-Updates
nachgewiesen. Nach der Fertigung wurde die Funktion aller sechs Entitäten
im gemeinsamen Dashboard bestätigt. Ein separater USB-Versorgungstest
wurde am 13.12.2026 als erfolgreich gemeldet; Netzteilmodell und
Dauerbetrieb beider Knoten sind noch nicht belegt.

Die folgenden Testfälle stammen aus dem Konzept. **Teilnachweis** bedeutet,
dass eine relevante Funktion beobachtet wurde, aber die vollständigen
Abnahmekriterien noch nicht erfüllt bzw. protokolliert sind. Die übrigen
Tests sind offen; kein Test wird aufgrund eines Screenshots pauschal als
bestanden gewertet.

.. list-table:: Abnahmestand gemäss T01–T18
   :header-rows: 1
   :widths: 10 25 49 16
   :class: sphinx-datatable

   * - Test
     - Prüfgegenstand
     - Ist-Nachweis / noch erforderliche Prüfung
     - Status
   * - T01
     - Unabhängige Fensterzustände
     - Beide Kontakte einzeln getestet; alle Kombinationen, Kippstellung und 5-s-Kriterium am Montageort prüfen.
     - Teilnachweis
   * - T02
     - Stabile Kontakte / Kabellänge
     - Wiederholte Magnettests erfolgreich; endgültige Kabellänge und ruhende Kontakte testen.
     - Teilnachweis
   * - T03
     - I2C / Raumklima
     - Beide SHT31 liefern Werte; Startscan, 10-min-Verlauf, Intervallabgleich und Referenzmessung (≤ 1 °C gemäss Konzept) fehlen.
     - Teilnachweis
   * - T04
     - Abendmeldung
     - Fensterkombinationen und korrekte Bezeichnung der Meldung prüfen.
     - Offen
   * - T05
     - Normale Temperaturwarnung
     - Warnung erst nach 5 min prüfen.
     - Offen
   * - T06
     - Abbruch der Warnbedingung
     - Timerabbruch ohne Meldung prüfen.
     - Offen
   * - T07
     - Kritische Warnung
     - Eskalation nach 1 min prüfen.
     - Offen
   * - T08
     - Duplikatschutz
     - Erholung und erneutes Auslösen prüfen.
     - Offen
   * - T09
     - Fenster geschlossen
     - Keine weiteren fensterabhängigen Warnungen prüfen.
     - Offen
   * - T10
     - Dashboard-Konfiguration
     - Gültige und ungültige Grenzwerte ohne Flashen prüfen.
     - Offen
   * - T11
     - Geräteausfall / Wiederanbindung
     - WLAN/API/OTA als Kommunikationsgrundlage vorhanden; Ausfall, Nichtverfügbarkeit, Meldungsfrist und Wiederanbindung testen.
     - Teilnachweis
   * - T12
     - SHT31-Ausfall
     - Fehlende Klimawerte bei weiter auswertbarem Fensterzustand gezielt testen.
     - Offen
   * - T13
     - HA-Neustart
     - Zeitbedingungen neu bewerten, keine Duplikate prüfen.
     - Offen
   * - T14
     - Ersatzcontroller
     - Werkstatt-Komponententausch als Teilnachweis; kein Reservecontroller vorhanden. Vollständige Wiederherstellung mit Warnlogik und eindeutigen Gerätenamen testen.
     - Teilnachweis
   * - T15
     - Eigener Quellcode / API
     - Beispielereignis und Meldung mit Warnstufe verarbeiten.
     - Offen
   * - T16
     - Smartphone-Zustellung
     - Alle drei Meldungstypen am gewählten Kanal nachweisen.
     - Offen
   * - T17
     - Fehlerbehandlung
     - Ungültige Daten, Duplikate, API-Ausfall und begrenzte Wiederholungen prüfen; keine Secrets im Log.
     - Offen
   * - T18
     - Rückfalllösung
     - Companion App als Ersatzkanal testen.
     - Offen

.. important::

   Die funktionale Sensorintegration ist erreicht, die Gesamtabnahme
   nicht. Insbesondere fehlen elektrische Detailmessungen, Dauerbetrieb,
   Referenzmessungen, Benachrichtigungen und die Tests am Montageort.

Offene Realisierung und nächste Schritte (AP08–AP10)
----------------------------------------------------

Eigene Softwareintegration (AP08)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

ESPHome bleibt für Datenerfassung und Übertragung zuständig. Die
Anwendungslogik soll als eigener Python-Dienst unter ``services/``
entstehen und per Docker betrieben werden. Vorgesehen sind:

* Anbindung an die Home-Assistant-API (REST/WebSocket) mit lokalen Tokens
  und Ermittlung der tatsächlichen Entity-IDs.
* Zentral verwaltete Grenzwerte, Zeitbedingungen, individuelle
  Nachtausnahmen, Eskalation und Schutz vor wiederholten Meldungen.
* Zustellkanal, interaktive Benachrichtigungen, Rückfalllösung und
  verständliche Fehleranzeigen.

``Unknown`` und ``Unavailable`` dürfen nicht als Messwerte verarbeitet
werden. Für Softwaretests sind eindeutig gekennzeichnete Testdaten
zulässig.

Montage, Betrieb und Abschluss (AP09–AP10)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. list-table:: Offene Arbeiten
   :header-rows: 1
   :widths: 32 68

   * - Bereich
     - Nächster Schritt
   * - Gehäuse und Montage
     - Platinenabmessungen, Bohrabstände und Klemmenzugang nachmessen; Zugentlastung, Kabellängen und Sensorpositionen festlegen.
   * - Elektrische Prüfung
     - Durchgang, Isolation, Polarität, Pull-up-Nennwerte und Netzteil-Typenschilder prüfen; I2C-Scan dokumentieren.
   * - Netzwerk
     - Netzwerkwechsel vereinfachen, DHCP und Wiederanbindung testen; Smartphone-Zugriff prüfen.
   * - Konfiguration und Abnahme
     - Offene Abklärungen unten abschliessen; T01–T18 vervollständigen und gespeichertes Modell prüfen.
   * - Dokumentation
     - Finale Hardwaremontage, Gesamttests und Abschlussvideo ergänzen; Abgabe am 18.12.2026 geplant.

Verbleibende Projektrisiken
~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. list-table:: Risiken und Gegenmassnahmen
   :header-rows: 1
   :widths: 33 30 37

   * - Risiko / Ausgangslage
     - Mögliche Auswirkung
     - Gegenmassnahme
   * - Eigenes Multimeter nicht bestätigt; Werkstatt-Messprotokolle fehlen.
     - Elektrische Fehler bleiben unentdeckt.
     - Messgerät organisieren; Durchgang, Isolation und Versorgung protokollieren (AP09).
   * - Feste ``use_address``-Einträge bei DHCP-Wechsel.
     - ESPHome erreicht den Knoten nicht mehr.
     - Zieladressen prüfen, Netzwerkwechsel und Wiederanbindung testen (AP09).
   * - Getrennte Quell- und Laufzeitverzeichnisse.
     - Veraltete YAML oder Secrets werden verwendet.
     - Gezielte Synchronisation und Konfigurationsprüfung vor Build/Flash (AP09).
   * - Beide FireBeetle im Einsatz; kein Reservecontroller.
     - Ein Defekt unterbricht die Überwachung eines Fensters.
     - Ersatzbeschaffung vorbereiten und Wiederherstellung gemäss T14 prüfen (AP09).

Offene Abklärungen vor dem Abschluss
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* **T03 – SHT31-Messintervall:** YAML 5 s, Konzept und README 30 s;
  Sollwert abstimmen und tatsächlich geflashten Stand sowie Messintervall prüfen.
* **T11 – Geräteausfall:** Dashboard 10 min, Konzepttest 2 min;
  verbindliche Meldungsfrist vor Umsetzung der Warnlogik festlegen.
* **AP07.1 – Digital Twin:** Kitchen-3D-Livetest separat durchführen;
  der Living-Room-Test ist bereits durch meine Rückmeldung bestätigt.
* **AP08–AP10:** Warnlogik und Zustellung implementieren (AP08),
  Endmontage und Abnahme durchführen (AP09), Dokumentation und Nachweise
  abschliessen (AP10).

**Ausblick ausserhalb der bisherigen Abgabeabgrenzung:** Ubuntu-Server-
Migration und TofuBox-Integration evaluieren. Die vorhandene Eaton 3S Mini
UPS (36 W) ist eine mögliche Versorgungslösung. Ausgangsspannung,
Leistungsbedarf, Anschlusskompatibilität und ein verfügbares Signal
für kontrolliertes Herunterfahren müssen vor einer Integration geprüft
werden. Ein automatischer Shutdown ist noch nicht implementiert oder
nachgewiesen.

Zwischenfazit
-------------

Die Realisierung hat den entscheidenden Schritt vom lötfreien Prototyp
zur wartbaren, gelöteten Hardware erreicht. Beide Sensorknoten besitzen
denselben Anschlussplan, austauschbare Sensoren und eine funktionierende
Home-Assistant-Anbindung. Der gemeinsame Dashboard-Nachweis bestätigt
alle sechs Sensorentitäten.

Besonders wertvoll waren für mich die praktische Fertigung mit Michel
Hodel, die kontrollierte Fehlersuche durch Komponententausch und die
Erkenntnisse zu Netzwerkgrenzen und persistenter Konfiguration. Damit
besteht die technische Grundlage für die eigene Warnlogik und die
spätere Montage. Die Einführung ist erst nach den verbleibenden Tests
und der Risikobeurteilung freizugeben.

Quellen und Nachweise
---------------------

* :doc:`Initialisierungsbericht <Initialisierung>` und
  :doc:`Konzeptbericht <Konzept>`; Anforderungen A01–A10 und T01–T18.
* Eigene Materialkontrolle, Lieferschein, elf Inventarfotos und fünf
  Zubehörfotos vom 12.12.2026; Originalaufnahmen bleiben erhalten.
* Prototyp-, Firmware-, API-, OTA- und Magnettestnachweise vom 12.–15.12.2026;
  ausgewählte Originalfotos und Screenshots sind eingebunden. Weitere
  historische Nachweise befinden sich in der vorherigen Dokumentationsversion v0.10.0.
* Technisches Repository ``smart-window-main``, bereitgestellter Stand
  17.12.2026 (``compose.yaml``, ``.env.example``, beide ESPHome-YAML-Dateien).
* Eigene Werkstattnotizen, Fotos und zwei übergebene SVG-Anschlusspläne
  vom 16.12.2026; Zusammenarbeit mit Michel Hodel.
* Eigene Planner-Screenshots, Dashboard v0.4 und gemeinsamer
  Dashboard-Funktionsnachweis vom 16.12.2026; Digital-Twin-Video
  (Video-ID am 17.12.2026 ergänzt).
* `DFRobot – FireBeetle ESP32-E DFR0654-F <https://wiki.dfrobot.com/dfr0654-f>`_
  und `Schaltplan V1.0 <https://dfimg.dfrobot.com/nobody/wiki/fd28d987619c16281bdc4f40990e5a1c.PDF>`_.
* `DFRobot – Pinout <https://dfimg.dfrobot.com/62b2fb5caa613609f271523c/wiki/e25b0ab211e60424824371baad2c0c81_0x0.png.webp>`_.
* `Bastelgarage – SHT31 (421574) <https://www.bastelgarage.ch/temperatur/sht31-wetterfester-temperatur-und-feuchtesensor>`_.
* ESPHome: `CLI <https://esphome.io/guides/cli/>`_,
  `SHT3X-D <https://esphome.io/components/sensor/sht3xd/>`_ und
  `I2C <https://esphome.io/components/i2c/>`_.
* `Dreame Map Exporter <https://github.com/herculesggimenes/dreame-map-exporter>`_
  und `Floorplan 3D <https://github.com/Rafail-Mathiou/ha-floorplan-3d>`_.
