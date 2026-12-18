Realisierungsbericht – Smart Window
===================================

.. list-table::
   :class: meta-header-grid
   :widths: 65 35

   * - **Autor:** Haiko Nuding

       **Logo-Design:** Caroline Hodel

       **Modul:** IoT – Semester 04

       **Datum:** 18.12.2026

       **Version:** 0.15.1

       **Status:** Abgeschlossen – IoT-Projekt erfolgreich realisiert und präsentiert.
     - .. image:: ../../../_static/img/sem4/iot/Smart_Window/tofu_smart_window_logo.jpg
          :alt: Smart Window – Projektlogo
          :width: 330px

Ich realisiere ein IoT-System zur unabhängigen Überwachung zweier Fenster
und des Raumklimas. Home Assistant visualisiert die Sensordaten; eine
eigene Python-Anwendung leitet daraus Warnungen und Erinnerungen ab. Massgebend sind die Anforderungen A01–A10 und Testfälle T01–T18
im :doc:`Konzeptbericht <Konzept>`. Die formelle Konzeptfreigabe ist noch
nicht nachgewiesen.

**Ergebnis am 18.12.2026:** Beide gelöteten Sensorknoten liefern gleichzeitig
Fensterzustand, Temperatur und Luftfeuchtigkeit an Home Assistant. Die eigene
Vue-PWA zeigt Live-Daten, Digital Twin und Warnereignisse; FastAPI wertet
Regeln aus und persistiert Ereignisse in SQLite. Endmontage und externe
Smartphone-Zustellung sind noch nicht abschliessend nachgewiesen.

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
   * - 17.–18.12.2026
     - AP08: Eigene Software
     - FastAPI, Vue, Digital Twin, Warnlogik, PWA, Authentifizierungsarchitektur und lokales Deployment realisiert; Smartphone-Zustellung offen.
   * - Offen
     - AP09: Montage und Abnahme
     - Gehäuse, Dauerbetrieb, Gesamttests.
   * - 18.12.2026
     - AP10: Dokumentation und Präsentation (09A)
     - Projektpräsentation erfolgreich durchgeführt; Modulprojekt abgeschlossen.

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
nutzen diese Entitäten. Die eigene Warnlogik ist in AP08 implementiert.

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

**Ursprüngliches Deployment:** Beide IoT-Container laufen im separaten Bridge-Netzwerk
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
Fenstersteuerung. Eine unabhängige Auswertung dieses älteren Videos steht noch aus. Die neue
PWA-Demonstration vom 18.12.2026 zeigt auch Kitchen-Zustandswechsel; ein
synchroner physischer Kitchen-3D-Livetest bleibt separat zu protokollieren.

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

   Diese Darstellung hält den historischen Stand vom 16.12.2026 fest.
   Die eigene Warnlogik ist inzwischen implementiert; ihr Standard für
   Geräteausfall beträgt 120 s und entspricht T11. Der HA-Dashboard-Wert
   von 10 min ist nicht die aktive PWA-Regel.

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

   Die Dashboard-YAML fehlt weiterhin im bereitgestellten Git-Archiv. Das
   Logo ist inzwischen in ``frontend/public/branding/tofu_smart_window_logo.jpg``
   vorhanden (Kopie bei den neuen Nachweisen). Die HA-Laufzeitablage und
   vollständige Wiederherstellung des Dashboards bleiben zu prüfen.

Eigene Softwareentwicklung (AP08)
---------------------------------

Am 17. und 18.12.2026 entstand aus der Sensorintegration eine eigene
Anwendung. Home Assistant bleibt die IoT-Plattform; die selbst entwickelte
Software übernimmt Auswertung, Verwaltung und Darstellung der Daten.
Statt eines separaten Chatbots wählte ich eine responsive Web-App mit
PWA-Funktionen. Dieselbe Oberfläche ist am PC und im mobilen Browser
verwendbar.

.. list-table:: Entwicklungsschritte
   :header-rows: 1
   :widths: 28 72

   * - Arbeitsschritt
     - Ergebnis
   * - API und Vue
     - Health-Endpunkt, sechs Live-Entitäten und mobile Oberfläche.
   * - AP08.6.2 – Digital Twin
     - Wiederverwendung des Floorplan-3D-Renderers ausserhalb von Home Assistant.
   * - AP08.7 – Warnlogik
     - Einstellungen, Python-Zustandsmaschine, Monitoring, SQLite und Aktionen.
   * - AP08.8.1–AP08.8.3
     - PWA, Authentifizierungsarchitektur und lokales Nginx-Deployment.
   * - Netzwerkfix
     - Explizites Docker-Subnetz nach Diagnose des Hotspot-Routingkonflikts.

Systemarchitektur und Schnittstellen
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. plantuml::
   :caption: Aktuelle Systemarchitektur im lokalen Nginx-Betrieb

   @startuml
   skinparam componentStyle rectangle
   skinparam shadowing false
   node "Kitchen\nSmart Window 01" as W1
   node "Living Room\nSmart Window 02" as W2
   node "Windows-Laptop / Docker Desktop" {
     rectangle "Bridge 10.203.47.0/24" {
       component "ESPHome\n6052" as ESP
       component "Home Assistant\n8123" as HA
       component "FastAPI 0.7.0\n8000 (intern)" as API
       component "Nginx + Vue PWA\n8080 (intern)" as WEB
       database "SQLite" as DB
     }
   }
   actor Browser as User
   ESP ..> W1 : Firmware / OTA
   ESP ..> W2 : Firmware / OTA
   HA <--> W1 : verschlüsselte ESPHome-API
   HA <--> W2 : verschlüsselte ESPHome-API
   API --> HA : REST + WebSocket
   API --> DB : Zustände / Meldungen
   User --> WEB : localhost:18080
   WEB --> API : /api/
   @enduml

* **Home Assistant:** Liefert sechs Sensorentitäten über die REST-API.
  Das Backend besitzt einen Long-Lived Access Token in der Laufzeitumgebung;
  der Browser erhält weder diesen Token noch ESPHome-Secrets.
* **FastAPI:** Liest Entitäten parallel und vereinheitlicht ihre Zustände.
  ``on`` / ``off`` werden zu ``open`` / ``closed``; unbekannte Zustände bleiben
  ``unknown``, nichtnumerische oder nicht endliche Klimawerte werden ``null``.
  Pro Raum wird die Vollständigkeit der drei Werte ausgewiesen.
* **Vue / TypeScript:** Ruft die eigene API über relative URLs ab.
  Hash-Routing erlaubt drei Ansichten innerhalb derselben HTML-Seite.
* **SQLite:** Persistiert Regeln, Fensterhistorie, Warnungen und Ausnahmen.

.. list-table:: Zentrale REST-Endpunkte (Präfix ``/api/v1``)
   :header-rows: 1
   :widths: 14 41 45

   * - Methode
     - Pfad
     - Zweck
   * - GET
     - ``/health``, ``/auth/me``
     - Dienststatus, Version und Identität.
   * - GET
     - ``/status``
     - Live-Zustände beider Räume.
   * - GET
     - ``/floorplan``
     - Modell, Revision und Zuordnung.
   * - GET, PUT
     - ``/settings``
     - Regeln lesen und validiert speichern.
   * - GET
     - ``/monitoring?include_alerts=true``
     - Raumzustände und konsistenter Meldungssnapshot.
   * - GET
     - ``/alerts``, ``/alerts/active``
     - Historie und aktive Warnungen.
   * - POST
     - ``/alerts/{event_id}/acknowledge``
     - Warnung bestätigen.
   * - GET, PUT, DELETE
     - ``/rooms/{room_id}/override``
     - Nachtausnahme abfragen, setzen oder beenden.
   * - GET
     - ``/rooms/{room_id}/history``
     - Beobachtete Öffnungsperioden.

Smart Window PWA und Bedienung
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Die Gestaltung orientiert sich am Projektlogo von Caroline Hodel:
weisser Hintergrund, Orange als Akzent, Mint für aktive Navigation,
Grün für offene und Rot für geschlossene Fenster. Nunito Sans wird
über ein lokal eingebundenes Fontsource-Paket bereitgestellt.
Die Navigation umfasst **Dashboard**, **3D View** und **Warnlogik**.

Die Screenshots vom 18.12.2026 zeigen die responsive Smartphone-Ansicht
im iPhone-15-Pro-Format. Sie belegen nicht für sich allein die Installation
auf einem physischen Smartphone oder eine Push-Zustellung.

Das Dashboard zeigt Online-Status, offene Fenster, verfügbare Entitäten,
Klimawerte, laufende Öffnungsdauer bzw. letzte Öffnungsperiode und den
Warnungsindikator. Die Anwendung aktualisiert sich bei geöffneter Ansicht
alle fünf Sekunden. Nicht bekannte Öffnungszeiten werden als unbekannt
ausgewiesen, nicht aus einer angenommenen Startzeit berechnet.

.. list-table:: Dashboard – Übersicht und Zustandswechsel
   :widths: 33 34 33

   * - .. figure:: ../../../_static/img/sem4/iot/Smart_Window/07_software/app_01_dashboard_start.png
          :align: center
          :width: 85%
          :alt: Dashboard mit Online-Status und 6/6 Entitäten

          Online, 6/6 Entitäten.

     - .. figure:: ../../../_static/img/sem4/iot/Smart_Window/07_software/app_03_dashboard_beide_offen.png
          :align: center
          :width: 85%
          :alt: Beide Räume offen, Warnungsindikatoren

          Beide Fenster offen.

     - .. figure:: ../../../_static/img/sem4/iot/Smart_Window/07_software/app_04_dashboard_living_room_geschlossen.png
          :align: center
          :width: 85%
          :alt: Living Room geschlossen, letzte Öffnungsdauer

          Living Room geschlossen; letzte Öffnungsdauer.

Im Videonachweis wechseln die Fensterzustände beider Räume; bei rund
24 Sekunden ist Kitchen geschlossen, bei rund 16 Sekunden Living Room.
Der Bildschirm zeigt sechs verfügbare Entitäten. Damit ist die
Zustandsdarstellung der PWA sichtbar belegt; die Zeit vom physischen
Kontaktwechsel bis zur Anzeige lässt sich aus dem Video nicht sicher messen.

Digital Twin in der eigenen Anwendung
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Die bestehende Floorplan-3D-Integration v0.13.0 bleibt in Home Assistant
die Quelle der Geometrie. Das Backend authentifiziert sich am HA-WebSocket,
liest mit ``floorplan_3d/get`` die Modelldaten (Schema 1) und liefert
Revision, Geometrie und die sechs projektspezifischen Sensorbindungen.
Das aktuelle Modell v0.5 wurde als Revision 2 mit acht Räumen und neun
Öffnungen ausgelesen.

Der wiederverwendete Renderer wird über ein lokales Skript bereitgestellt.
Der TypeScript-Adapter bildet die sechs Live-Entitäten in dessen erwarteten
Szenenkontext ab, ohne HA-Zugangsdaten oder Steuerungsrechte weiterzugeben.
Das Modell ist **nur lesbar**; Mehrgeschossmodelle werden im Prototyp
nicht unterstützt.

.. list-table:: Digital Twin – Navigation und Fensterzustände
   :widths: 33 34 33

   * - .. figure:: ../../../_static/img/sem4/iot/Smart_Window/07_software/app_06_3d_modell.png
          :align: center
          :width: 85%
          :alt: 3D-Modell mit Klimawerten und Werkzeugleiste

          3D mit Klimawerten.

     - .. figure:: ../../../_static/img/sem4/iot/Smart_Window/07_software/app_07_3d_beide_offen.png
          :align: center
          :width: 85%
          :alt: 3D-Liveansicht, beide Fenster offen

          Beide Fenster offen.

     - .. figure:: ../../../_static/img/sem4/iot/Smart_Window/07_software/app_09_3d_living_room_geschlossen.png
          :align: center
          :width: 85%
          :alt: 3D-Liveansicht, Living Room geschlossen

          Living Room geschlossen.

In den beiden Ansichten sind die Raumtemperaturen und wechselnden
Fensterzustände sichtbar. Der Warnhinweis bei nicht vollständig bestätigten
Fensterzuständen verhindert eine verlässliche Interpretation der
3D-Fensterposition bei fehlenden Daten.

.. list-table:: Digital Twin – 2D-Ansicht und Datenqualität
   :widths: 33 34 33

   * - .. figure:: ../../../_static/img/sem4/iot/Smart_Window/07_software/app_10_2d_uebersicht.png
          :align: center
          :width: 85%
          :alt: Digital Twin, 2D-Übersicht mit Branding

          2D-Modellübersicht.

     - .. figure:: ../../../_static/img/sem4/iot/Smart_Window/07_software/app_11_2d_kitchen_geschlossen.png
          :align: center
          :width: 85%
          :alt: 2D-Liveansicht, Kitchen geschlossen, Living Room offen

          Kitchen geschlossen.

     - .. figure:: ../../../_static/img/sem4/iot/Smart_Window/07_software/app_19_3d_unbestaetigte_fenster.png
          :align: center
          :width: 85%
          :alt: Warnhinweis bei nicht vollständig bestätigten Fensterzuständen

          Warnhinweis bei unbestätigten Fensterzuständen.

.. note::

   Die Aufnahmen zeigen Kitchen im Digital Twin geschlossen und Living
   Room offen sowie den umgekehrten Zustand in einer weiteren Ansicht. Ein synchron protokollierter Kitchen-Kontakttest mit
   nachgewiesener Latenz steht noch aus. Im Git-Archiv sind weder der
   private Modell-Export noch das lokal bezogene Renderer-JavaScript
   enthalten; diese müssen zur Wiederherstellung lokal bereitgestellt werden.

Warnlogik, Einstellungen und Ereignisse (AP08.7)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Die Warnlogik läuft unabhängig vom geöffneten Browser im Backend. Der
Monitoring-Dienst liest die Räume im Fünf-Sekunden-Takt ein; die reine
Python-Funktion ``evaluate()`` bewertet pro Raum einen Messwertsatz,
Zeitpunkt, Einstellungen und vorherigen Zustand. Sie enthält weder
Netzwerkzugriffe noch eine reale Uhr und ist dadurch reproduzierbar testbar.

.. list-table:: Startwerte der implementierten Regeln (konfigurierbar)
   :header-rows: 1
   :widths: 40 60

   * - Regel
     - Standard und Verhalten
   * - Abendmeldung
     - 21:00 Uhr (Europe/Zurich), einmal pro Raum und Tag bei offenem Fenster.
   * - Normale Temperaturwarnung
     - Unter 22 °C bei offenem Fenster, Wartezeit 300 s.
   * - Kritische Temperaturwarnung
     - Unter 19 °C bei offenem Fenster, Wartezeit 60 s; direkte Auslösung oder Eskalation.
   * - Rücksetzung
     - Fenster geschlossen oder Temperatur mindestens Normalgrenze + 0,5 °C.
   * - Geräteausfall
     - 120 s fehlender Fenster- oder Klimawerte, auch bei aktiver Nachtausnahme.
   * - Nachtausnahme
     - Pro Raum bis zur nächsten konfigurierten Endzeit, Standard 07:00 Uhr.

Ein vorübergehender Wegfall der Temperaturbedingung setzt den jeweiligen
Timer zurück; bei längerer Datenlücke (> 15 s) werden die Timer ebenfalls
neu beurteilt. Kritische Warnungen ersetzen aktive normale Warnungen.
Eine Bestätigung markiert ein Ereignis, beendet es aber nicht automatisch.
Eine Nachtausnahme löst temperatur- und abendbezogene Meldungen auf,
während die Störungsüberwachung aktiv bleibt. Beim Ende der Ausnahme
starten die Temperatur-Wartezeiten neu. Beim Schliessen bleibt die
beobachtete Fensterhistorie erhalten.

.. plantuml::
   :caption: Temperaturwarnstufen pro Raum (vereinfacht; Ausfall und Abendmeldung separat)

   @startuml
   [*] --> KeineWarnung
   KeineWarnung --> Normal : offen, T < Normalgrenze\nNormalzeit abgelaufen
   KeineWarnung --> Kritisch : offen, T < Kritischgrenze\nKritischzeit abgelaufen
   Normal --> Kritisch : Kritischzeit abgelaufen\nNormalereignis auflösen
   Normal --> KeineWarnung : Schliessen / Erholung /\nAusnahme / Regelwechsel
   Kritisch --> KeineWarnung : Schliessen / Erholung /\nAusnahme / Regelwechsel
   note right of KeineWarnung
     Je Raum eigene Timer.
     Fehlende Temperatur:
     Timer zurücksetzen,
     aktive Warnung nicht erfinden
     oder automatisch quittieren.
   end note
   @enduml

.. list-table:: Warnungszyklus – Wartezeit, aktive Meldung und Historie
   :widths: 33 34 33

   * - .. figure:: ../../../_static/img/sem4/iot/Smart_Window/07_software/app_12_warnlogik_wartezeit.png
          :align: center
          :width: 85%
          :alt: Warnlogik mit laufender Wartezeit

          Wartezeit läuft.

     - .. figure:: ../../../_static/img/sem4/iot/Smart_Window/07_software/app_20_aktive_temperaturwarnungen.webp
          :align: center
          :width: 85%
          :alt: Aktive normale Temperaturwarnungen für beide Räume, 10:50 Uhr

          Zwei aktive Temperaturwarnungen, 10:50 Uhr.

     - .. figure:: ../../../_static/img/sem4/iot/Smart_Window/07_software/app_15_meldungshistorie.png
          :align: center
          :width: 85%
          :alt: Aufgelöste Temperatur- und Ausfallmeldungen

          Historie aufgelöster Warnungen.

**Live-Nachweis am 18.12.2026:** Um 10:50 Uhr erscheinen zwei aktive
normale Temperaturwarnungen: Kitchen mit 22,89 °C und Living Room mit
23,16 °C zum Auslösezeitpunkt. Die vorherige Testkonfiguration zeigt einen Normalgrenzwert von 25 °C
(statt des Standardwerts 22 °C); die angezeigten Temperaturen sind damit
vereinbar. Die Aufnahmen belegen die Meldung, nicht die exakte verstrichene
Wartezeit oder den zeitgleichen gespeicherten Grenzwert. Die Meldungen enthalten Raum, Zeitpunkt, Messwert
und Bestätigungsbutton. Die Historie zeigt zudem aufgelöste Warnungen
mit Grund «Fenster geschlossen» sowie wieder verfügbare Sensoren nach
Ausfällen.

.. list-table:: Einstellungen der Warnlogik (Testkonfiguration)
   :widths: 33 34 33

   * - .. figure:: ../../../_static/img/sem4/iot/Smart_Window/07_software/app_16_einstellungen_erinnerung_normal.png
          :align: center
          :width: 85%
          :alt: Abendzeit und normale Temperaturwarnung

          Abendzeit und Normalgrenze.

     - .. figure:: ../../../_static/img/sem4/iot/Smart_Window/07_software/app_17_einstellungen_kritisch_ausfall.png
          :align: center
          :width: 85%
          :alt: Kritische Temperaturwarnung und Ausfallfrist

          Kritische Grenze und Ausfallfrist.

     - .. figure:: ../../../_static/img/sem4/iot/Smart_Window/07_software/app_18_einstellungen_speichern.png
          :align: center
          :width: 85%
          :alt: Hysterese, Ausnahme-Endzeit und Speichern

          Hysterese, Ausnahme-Endzeit und Speichern.

Gültige Regeln werden ohne Firmware-Update gespeichert; Pydantic prüft
Wertebereiche, das Verhältnis der Temperaturgrenzen und Verzögerungen.
Die Screenshots zeigen abweichende Testwerte (z. B. kritische Grenze
0 °C, Abendzeit 16:00 Uhr und Ausnahme-Endzeit 21:00 Uhr). Diese sind
nicht mit den Standardwerten gleichzusetzen.

.. list-table:: Überwachung, Nachtausnahmen und Detailansicht
   :widths: 33 34 33

   * - .. figure:: ../../../_static/img/sem4/iot/Smart_Window/07_software/app_13_nachtausnahmen.png
          :align: center
          :width: 85%
          :alt: Raumbezogene Optionen für Nachtausnahmen (nicht aktiv)

          Nachtausnahmen pro Raum (nicht aktiviert).

     - .. figure:: ../../../_static/img/sem4/iot/Smart_Window/07_software/app_14_ueberwachung_einstellungen.png
          :align: center
          :width: 85%
          :alt: Überwachung und Beginn der Einstellungen

          Überwachung aktiv, Einstellungen.

     - .. figure:: ../../../_static/img/sem4/iot/Smart_Window/07_software/app_02_dashboard_kitchen.png
          :align: center
          :width: 85%
          :alt: Kitchen mit Öffnungsdauer und Messwerten

          Kitchen: aktuelle Öffnungsdauer.

Datenhaltung und konsistente UI
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Die SQLite-Datei liegt unter ``data/backend/smart-window.db`` auf dem
Host und ist im Backend unter ``/app/data`` eingebunden. Schreibvorgänge
für alle Räume eines Monitoring-Zyklus werden gemeinsam in einer
Transaktion durchgeführt; Ereignisse erhalten serverseitig UUIDs.

.. plantuml::
   :caption: SQLite-Schema, logische Beziehung über room_id (keine Fremdschlüssel)

   @startuml
   hide circle
   entity settings {
     * id : INTEGER
     --
     payload : TEXT
     updated_at : TEXT
   }
   entity alert_states {
     * room_id : TEXT
     --
     payload : TEXT
   }
   entity alert_events {
     * id : TEXT
     --
     room_id : TEXT
     kind / severity : TEXT
     created_at : TEXT
     acknowledged_at : TEXT
     resolved_at : TEXT
     resolution / payload : TEXT
   }
   entity window_history {
     * id : INTEGER
     --
     room_id : TEXT
     opened_at / closed_at : TEXT
     observed_at : TEXT
     duration_seconds : REAL
     timing_uncertain : INTEGER
   }
   entity room_overrides {
     * room_id : TEXT
     --
     created_at : TEXT
     suppressed_until : TEXT
   }
   alert_states ||..o{ alert_events : room_id
   alert_states ||..o{ window_history : room_id
   alert_states ||..o| room_overrides : room_id
   @enduml

Bei Neustart oder unklarem Kontaktverlauf wird keine fiktive
Öffnungsdauer ermittelt; bereits gespeicherte Ereignisse bleiben erhalten.
Bei einer Änderung relevanter Temperaturregeln werden alte Warnphasen
mit ``settings_changed`` abgeschlossen.

Während der UI-Tests am 17.12.2026 verschwanden aktualisierte Warnungen
zunächst aus der aktiven Ansicht. Der API-Verlauf belegte unter anderem
regelkonforme Auflösungen nach Einstellungsänderung. Der zusammengefasste
Monitoring-Snapshot enthält heute Raumzustände, aktive Ereignisse und
Historie in einer Antwort. Der Vue-Client vermeidet parallele Abrufe,
unterbricht überholte Abfragen bei Aktionen und kennzeichnet einen
fehlgeschlagenen Abruf statt die Daten stillschweigend zu leeren.

.. plantuml::
   :caption: Datenfluss und Anzeige einer Warnung

   @startuml
   participant ESP32
   participant "Home Assistant" as HA
   participant "FastAPI / Monitoring" as API
   database SQLite as DB
   participant "Vue PWA" as UI
   ESP32 -> HA : Sensorwerte / Fensterzustand
   loop Monitoring alle 5 s
     API -> HA : REST: sechs Entitäten lesen
     HA --> API : Zustände
     API -> API : Regeln und bisherige Zustände auswerten
     API -> DB : Transaktion: Zustand + Ereignisse
   end
   UI -> API : GET /monitoring?include_alerts=true
   API -> DB : konsistente Leseabfrage
   API --> UI : Snapshot und aktive Meldungen
   UI -> API : POST acknowledge (bei Benutzeraktion)
   API -> DB : Bestätigung speichern
   UI -> API : Snapshot aktualisieren
   @enduml

PWA und Authentifizierung (AP08.8)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Das Manifest enthält App-Name, Standalone-Darstellung und Icons,
einschliesslich Maskable Icon. Der Service Worker speichert nur eine
öffentliche Offline-Seite. API-Aufrufe, private Live-Daten,
Schreiboperationen sowie Renderer-Ressourcen werden nicht gecacht.
Bei einem Netzfehler beim Aufruf der Startseite zeigt der Service Worker
den Offline-Hinweis;
HTTP-Fehler und Login-Weiterleitungen werden nicht verdeckt.

Die Authentifizierungsarchitektur ist von der Fachlogik getrennt:

* **Lokaler Modus:** Development-Provider ohne echte Anmeldung,
  ausschliesslich für Loopback-Tests.
* **Cloudflare-Modus:** Globales API-Gate mit Prüfung des Access-JWT
  (RS256, Issuer, Audience, Ablaufzeit und Signaturschlüssel); fehlende
  oder ungültige Identitäten werden abgelehnt. Schreibzugriffe prüfen
  zusätzlich den erlaubten Origin. Nur der minimale Health-Endpunkt
  bleibt im Backend absichtlich öffentlich.
* **Noch nicht live:** Access Application, Tunnel und echte HTTPS-Anmeldung
  müssen konfiguriert und am Smartphone nachgewiesen werden.

.. plantuml::
   :caption: Authentifizierungsgrenze im geplanten externen Betrieb (noch nicht live)

   @startuml
   actor Nutzer
   participant "Cloudflare Access" as CF
   participant "Tunnel / Nginx" as N
   participant "FastAPI Auth-Gate" as A
   participant "API-Fachlogik" as F
   Nutzer -> CF : HTTPS / Anmeldung
   CF -> N : autorisierte Anfrage + Access-JWT
   N -> A : /api/ + JWT
   A -> A : Signatur, Issuer, Audience, Ablauf prüfen
   alt gültige Identität (und bei Schreibzugriff erlaubter Origin)
     A -> F : Request
     F --> Nutzer : fachliche Antwort über Proxy
   else ungültig / nicht verfügbar
     A --> Nutzer : 401 / 403 / 503 über Proxy
   end
   @enduml

.. important::

   **Warnungsanzeige ist nicht gleich Push-Zustellung.** Die Anwendung
   speichert und zeigt Warnereignisse an; ein Web-Push-Handler und
   Smartphone-Zustellung bei geschlossener App sind noch nicht
   implementiert bzw. nicht nachgewiesen. A09/T16 und der Rückfalltest T18
   werden dadurch nicht pauschal als erfüllt gewertet.

Docker Compose und Betrieb
~~~~~~~~~~~~~~~~~~~~~~~~~~~

Das technische Repository trennt Firmware-Quellen, Laufzeitdaten,
Backend und Frontend. Der lokale Produktionsaufbau verwendet Nginx
statt des Vite-Entwicklungsservers und schaltet den direkten
Backend-Port auf dem Host ab. Alle Dienste nutzen das dedizierte
Bridge-Netzwerk ``smart-window-network`` mit dem Subnetz
``10.203.47.0/24``.

.. list-table:: Container und Portzuordnung im lokalen Nginx-Betrieb
   :header-rows: 1
   :widths: 24 36 40

   * - Service
     - Erreichbarkeit
     - Aufgabe / persistente Daten
   * - homeassistant
     - ``127.0.0.1:8123 → 8123``
     - IoT-Plattform; ``./data/homeassistant:/config``.
   * - esphome
     - ``127.0.0.1:6052 → 6052``
     - Firmware und OTA; ``./data/esphome:/config``.
   * - backend
     - ``backend:8000`` nur Docker-intern
     - Uvicorn/FastAPI; ``./data/backend:/app/data``.
   * - frontend
     - ``127.0.0.1:18080 → 8080``
     - Unprivilegierter Nginx, statische Vue-Dateien, Reverse Proxy nach Backend.

.. list-table:: Compose-Konfigurationen
   :header-rows: 1
   :widths: 40 60

   * - Datei
     - Funktion
   * - ``compose.yaml``
     - Basisdienste, Bind-Mounts, Netz und Entwicklungsports.
   * - ``compose.production.yaml``
     - Produktionsimage, keine veröffentlichten Frontend-/Backend-Ports, Cloudflare-Modus.
   * - ``compose.production-local.yaml``
     - Lokaler Nginx-Test mit Development-Provider und Loopback-Port 18080.
   * - ``compose.auth-dev.yaml`` / ``compose.pwa.yaml``
     - Separate Entwicklungs-/PWA-Tests; nicht mit dem lokalen Produktionsaufbau mischen.

Nginx bedient die Web-App und leitet ``/api/`` an ``backend:8000`` weiter.
Unbekannte Pfade, fehlende Ressourcen und öffentliche Swagger-Routen
liefern im Nginx-Betrieb 404. Der Backend-Health-Check ist über
``http://localhost:18080/api/v1/health`` erreichbar.

.. code-block:: powershell
   :caption: Vollständigen lokalen Stack mit Nginx starten (Renderer zuvor lokal bereitstellen)

   docker compose -f compose.yaml -f compose.production.yaml -f compose.production-local.yaml up -d

Für einen frischen Build muss das lokal installierte Floorplan-3D-
JavaScript mit dem Skript ``scripts/setup-floorplan-renderer.ps1``
bereitgestellt werden. Das Produktions-Dockerfile verweigert den Build
ohne diese Datei. Der Git-Export enthält zudem kein separates
Frontend-Entwicklungs-Dockerfile; das Basis-Compose allein ist deshalb
mit dem vorliegenden Archiv nicht vollständig reproduzierbar.

Der lokale Stack zeigte am 18.12.2026 alle vier Container als laufend;
die Healthchecks von Frontend und ESPHome durchliefen die Startphase.
Die erweiterte Authentifizierung und der externe Tunnel sind keine
Voraussetzung für einen lokalen Funktionsnachweis. Der Quellcode
verwendet relative Pfade und Umgebungsvariablen; die spätere Linux-Migration
erfordert trotzdem eigene Tests, persistente Backups und Netzwerkplanung.


.. youtube:: KE75SEQLluo

:download:`Demovideo vom 18.12.2026 <../../../_static/img/sem4/iot/Smart_Window/07_software/app_demo_20261218.webm>`
(belegt Navigation, Live-Zustände, 3D-Modell und Wartezeiten).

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
   * - AP08 / UI
     - Aktive Warnung verschwindet nach Aktualisierung
     - Auflösungsgründe geprüft; konsistenter Snapshot und konkurrierende Abrufe behandelt.
   * - 18.12.2026 / Docker
     - ESP32 unter Windows erreichbar, aus HA nicht erreichbar
     - Überlappendes Subnetz erkannt; explizites IPAM-Subnetz in Git übernommen.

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

Docker-Subnetzkonflikt am 18.12.2026
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Nach dem Neustart des Stacks waren beide ESP32 aus Windows über TCP-Port
6053 erreichbar. Derselbe Test aus dem Home-Assistant-Container schlug
mit »Host is unreachable« fehl. Die Netzwerkinspektion ergab das
automatisch vergebene Docker-Subnetz 172.20.0.0/16, das den Hotspot-Bereich
172.20.10.0/28 einschloss.

**Massnahme:** In ``compose.yaml`` wurde per IPAM das Subnetz
10.203.47.0/24 definiert. Die Änderung ist im Repository enthalten.
Spätere UI-Aufnahmen zeigen wieder sechs verfügbare Entitäten; ein
separates TCP-Wiederholungsprotokoll nach dem Fix liegt nicht vor.

.. important::

   Ein erfolgreicher Host-Verbindungstest beweist keine Erreichbarkeit
   innerhalb eines Containers. Auch dessen Netzwerkroute prüfen.

Testnachweise und Abnahme (AP09)
--------------------------------

Die Inbetriebnahmeprüfungen zeigen, dass die technische Grundfunktion
besteht. Insbesondere sind wiederholte Open-/Closed-Wechsel für beide
Kontakte am Tisch sowie verschlüsselte API-Kommunikation und OTA-Updates
nachgewiesen. Nach der Fertigung wurde die Funktion aller sechs Entitäten
im gemeinsamen Dashboard bestätigt. Ein separater USB-Versorgungstest
wurde am 13.12.2026 als erfolgreich gemeldet; Netzteilmodell und
Dauerbetrieb beider Knoten sind noch nicht belegt.

Die Softwaretests wurden am 18.12.2026 auf dem bereitgestellten
Quellcode erneut ausgeführt. Sie verwenden Testdaten, simulierte Zeit
und temporäre Datenbanken; sie ersetzen keine physische Gesamtabnahme.

.. list-table:: Softwaretestnachweise
   :header-rows: 1
   :widths: 28 53 19

   * - Testgruppe
     - Prüfbereich
     - Ergebnis
   * - Backend (unittest)
     - Warnregeln, Persistenz, Aktionen, Settings, Floorplan, Snapshot, Auth.
     - 59/59 OK
   * - PWA (Node-Test-Runner)
     - Manifest, Icons, Cache, Offline-Fallback und HTTP-Fehler.
     - 6/6 OK
   * - Nginx-Smoke-Test (17.12.)
     - HTML, Ressourcen, API und erwartete 404-Antworten laut Konsolenausgabe.
     - 13/13 OK
   * - Live-UI (18.12.)
     - 20 Screenshots und Video, Sensorwerte, Zustände, Warnung und 3D.
     - Beobachtet

.. code-block:: powershell
   :caption: Wiederholbare automatisierte Tests bei installiertem Python- und Node-Stack

   cd backend
   python -m unittest discover -s tests -v
   cd ../frontend
   node --test tests/pwa.test.mjs

In der folgenden Matrix bedeutet **Teilnachweis**, dass noch nicht alle
Abnahmekriterien dokumentiert sind. **Software OK** bezeichnet bestandene
Softwaretests, nicht die vollständige Abnahme am Montageort.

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
     - Beide Kontakte einzeln getestet; PWA zeigt beide Zustandswechsel. Alle Kombinationen, Kippstellung und 5-s-Kriterium am Montageort prüfen.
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
     - Einmalige Tagesmeldung automatisiert geprüft; reale Fensterkombinationen und Zustellung noch prüfen.
     - Teilnachweis
   * - T05
     - Normale Temperaturwarnung
     - Grenzzeit und Duplikatschutz automatisiert geprüft; zwei aktive normale Warnungen am 18.12. sichtbar. Live-Verzögerung separat messen.
     - Teilnachweis
   * - T06
     - Abbruch der Warnbedingung
     - Timerabbruch in automatisiertem Test erfolgreich; Live-Szenario noch protokollieren.
     - Software OK
   * - T07
     - Kritische Warnung
     - Direkte kritische Stufe und Eskalation automatisiert geprüft; kritische Ereignisse am 17.12. in API-Historie beobachtet. Live-Zeitnachweis fehlt.
     - Teilnachweis
   * - T08
     - Duplikatschutz
     - Automatisierte Tests zu Grenzzeit, wiederholten Samples, Hysterese und Eskalation erfolgreich; realen Langzeittest ergänzen.
     - Software OK
   * - T09
     - Fenster geschlossen
     - Automatisierte Rücksetzung; PWA-Historie belegt Auflösung durch geschlossenes Fenster und letzte Öffnungsdauer.
     - Teilnachweis
   * - T10
     - Dashboard-Konfiguration
     - API-Roundtrip, persistente Regeln und ungültige Grenzwerte/Zeiten automatisiert getestet; Settings-UI sichtbar.
     - Software OK
   * - T11
     - Geräteausfall / Wiederanbindung
     - 120 s als Standard; Ausfall-Test auch bei Nachtausnahme bestanden, Historie belegt Wiederverfügbarkeit. Reale Meldungsfrist noch messen.
     - Teilnachweis
   * - T12
     - SHT31-Ausfall
     - Fehlende Werte behandelt; gezielter stromloser SHT31-Ausfall und erneuter Live-Test fehlen.
     - Teilnachweis
   * - T13
     - HA-Neustart
     - Monitoring-Neustart, Zeitlücken und Persistenz softwareseitig geprüft; HA-Neustart während Warnereignis noch testen.
     - Teilnachweis
   * - T14
     - Ersatzcontroller
     - Werkstatt-Komponententausch als Teilnachweis; kein Reservecontroller vorhanden. Vollständige Wiederherstellung mit Warnlogik und eindeutigen Gerätenamen testen.
     - Teilnachweis
   * - T15
     - Eigener Quellcode / API
     - Eigene Python-Auswertung erzeugt Meldungen mit Raum und Warnstufe; API-Historie und UI belegen Verarbeitung.
     - Software OK
   * - T16
     - Smartphone-Zustellung
     - Mobile UI und aktive normale Meldungen sichtbar; alle drei Meldungstypen auf physischem Smartphone nicht nachgewiesen.
     - Offen
   * - T17
     - Fehlerbehandlung
     - Tests zu Auth, fehlerhaften Regeln/Daten und Ereigniszuständen; Zustellfehler-/Retry-Test offen.
     - Teilnachweis
   * - T18
     - Rückfalllösung
     - Companion App als Ersatzkanal geplant; Empfang nach Deaktivierung des eigenen Kanals nicht belegt.
     - Offen

.. important::

   Die lokale Anwendung ist weitgehend realisiert, die Gesamtabnahme
   bleibt offen. Insbesondere fehlen Smartphone-Zustellnachweis (T16),
   Rückfalltest (T18), elektrische Detailmessungen, Referenzmessungen,
   Dauerbetrieb und Tests am Montageort.

Projektabschluss und verbleibende Arbeiten (AP09–AP10)
-------------------------------------------------------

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
     - DHCP und Wiederanbindung kontrolliert testen; Smartphone-Zustellung und Rückfallkanal nachweisen.
   * - Konfiguration und Abnahme
     - Offene Abklärungen unten abschliessen; T01–T18 vervollständigen und gespeichertes Modell prüfen.
   * - Dokumentation
     - Projektpräsentation erfolgreich durchgeführt; weitere technische Nachweise bleiben als mögliche Ergänzungen dokumentiert.

Projektpräsentation (AP10)
~~~~~~~~~~~~~~~~~~~~~~~~~~

Die Projektpräsentation wurde am 18.12.2026 erfolgreich durchgeführt.
Sie stellt Smart Window in zehn Folien vor und führt vom alltäglichen
Fensterproblem über die realisierte Hardware und Softwarearchitektur
zu den drei Ansichten der App
(Dashboard, 3D View und Warnlogik). Die Schlussfolie leitet zur
Live-Demonstration über.

* :download:`PowerPoint-Präsentation – Smart Window (.pptx) <../../../_static/img/sem4/iot/Smart_Window/07_software/smart_window_praesentation.pptx>`
* :download:`Demovideo als ergänzender Funktionsnachweis (.webm) <../../../_static/img/sem4/iot/Smart_Window/07_software/app_demo_20261218.webm>`

Das Projekt ist im Rahmen des Moduls IoT abgeschlossen. Die Präsentation
dokumentiert den lokalen Funktionsstand; noch nicht separat nachgewiesene
technische Abnahmekriterien und die externe Smartphone-Zustellung bleiben
als offene Nachweise transparent ausgewiesen.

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
   * - Smartphone-Zustellung noch nicht nachgewiesen.
     - Warnungen ausserhalb der geöffneten App werden möglicherweise nicht wahrgenommen.
     - Zustellkanal und Rückfalllösung einrichten und gemäss T16/T18 testen.

Offene Abklärungen vor dem Abschluss
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* **T03 – SHT31-Messintervall:** YAML 5 s, Konzept und README 30 s;
  Sollwert abstimmen und tatsächlich geflashten Stand sowie Messintervall prüfen.
* **T11 – Geräteausfall:** Alter HA-Dashboard-Entwurf 10 min; eigene
  Warnlogik standardmässig 120 s gemäss Konzept. Live-Frist noch prüfen.
* **AP07.1 – Digital Twin:** Kitchen-Zustandswechsel in der PWA sichtbar;
  physischer, zeitlich korrelierter Kitchen-3D-Livetest noch offen.
* **AP08–AP09:** Smartphone-Zustellung und Rückfallkanal nachweisen,
  Endmontage und technische Gesamtabnahme durchführen. AP10 ist mit der
  erfolgreich durchgeführten Projektpräsentation abgeschlossen.

**Ausblick:** Cloudflare Access und Tunnel (AP08.8.5) sowie Ubuntu-Server-
Migration sind Erweiterungen des lokalen Betriebs. Der geplante HTTPS-Zugang
unter smartwindow.tofubox.ch ist noch nicht live. Cloudflare allein
erzeugt keine Push-Zustellung. TofuBox-Integration evaluieren. Die vorhandene Eaton 3S Mini
UPS (36 W) ist eine mögliche Versorgungslösung. Ausgangsspannung,
Leistungsbedarf, Anschlusskompatibilität und ein verfügbares Signal
für kontrolliertes Herunterfahren müssen vor einer Integration geprüft
werden. Ein automatischer Shutdown ist noch nicht implementiert oder
nachgewiesen.

Fazit
-----

Die Realisierung hat den entscheidenden Schritt vom lötfreien Prototyp
zur wartbaren, gelöteten Hardware erreicht. Beide Sensorknoten besitzen
denselben Anschlussplan, austauschbare Sensoren und eine funktionierende
Home-Assistant-Anbindung. Der gemeinsame Dashboard-Nachweis bestätigt
alle sechs Sensorentitäten.

Besonders wertvoll waren für mich die praktische Fertigung mit Michel
Hodel, die kontrollierte Fehlersuche durch Komponententausch und die
Erkenntnisse zu Netzwerkgrenzen und persistenter Konfiguration. Die eigene
FastAPI/Vue-Anwendung erweitert die Sensorintegration um
Digital Twin, raumbezogene Warnlogik, Historie und Einstellungen.
65 erneut bestandene automatisierte Tests und UI-Nachweise bestätigen
den Softwarestand. Mit der erfolgreich durchgeführten Projektpräsentation
ist das Modulprojekt abgeschlossen. Die verbleibenden technischen
Abnahmekriterien und Erweiterungen sind separat dokumentiert.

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
  18.12.2026 (Commit ``70fbac7ba0af0c290677397e19da147101949095``; ``compose.yaml``, ``.env.example``, beide ESPHome-YAML-Dateien).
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

* Eigene UI-Screenshots und WEBM-Demovideo vom 18.12.2026; 20 benannte
  Originalaufnahmen im neuen Bildordner.
* Eigene Projektpräsentation vom 18.12.2026 (PowerPoint, zehn Folien)
  mit Hardware-, Software- und Live-Demo-Übersicht.
* Erneute Softwaretests auf demselben Repository-Stand: 59 Backend- und
  6 PWA-Tests.
