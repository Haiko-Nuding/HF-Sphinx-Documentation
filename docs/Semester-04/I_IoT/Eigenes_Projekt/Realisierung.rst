Realisierungsbericht – Smart Window
===================================

:Autor: Haiko Nuding
:Modul: IoT – Semester 04
:Datum: 12.12.2026
:Version: 0.4.2
:Status: Docker-Deployment, Home-Assistant-Ersteinrichtung und ESPHome-Konfiguration bestätigt; Firmwareinstallation offen

Ausgangslage
------------

Auf Basis meines Initialisierungs- und Konzeptberichts beginne ich am
12.12.2026 mit der dokumentierten Realisierung von Smart Window. Die
bestellte Hardware ist gemäss meiner Rückmeldung angekommen. Ziel ist
es, die beiden Fenster in meinem Zimmer unabhängig zu überwachen,
das Raumklima zu erfassen und Warnungen bzw. Erinnerungen über Home
Assistant und eine eigene Softwareintegration zuzustellen.

Die Anforderungen A01–A10 und die Testfälle T01–T18 aus dem
Konzeptbericht bleiben die Grundlage der Realisierung. Die formelle
Konzeptfreigabe ist im bisherigen Bericht noch als ausstehend vermerkt;
eine neue Bestätigung liegt diesem Zwischenstand nicht zugrunde.

Dieser Zwischenstand umfasst den Wareneingang, die ergänzende
Materialbeschaffung, die USB-Inbetriebnahme des FireBeetle und das
lokale Docker-Deployment, die Home-Assistant-Ersteinrichtung sowie die
validierte ESPHome-Grundkonfiguration. Sensorschaltungen wurden noch nicht aufgebaut
oder getestet. Die spätere Migration auf einen Ubuntu Server und die
Integration in TofuBox sind nicht Teil dieser Realisierungsabgabe.

Aktualisierter Zeitplan
-----------------------

Der folgende Zeitplan ist ein Planungsentwurf ab dem 12.12.2026.
Die ursprünglich geplanten Termine bleiben im Konzeptbericht erhalten.
Die tatsächlichen Aufwände werden erst bei der Durchführung erfasst.

.. list-table:: Arbeitspakete der Realisierung
   :header-rows: 1
   :widths: 20 50 30

   * - Zeitraum
     - Arbeitspaket
     - Status am 12.12.2026
   * - 12.12.2026
     - AP01: Wareneingang und fotografisches Hardwareinventar
     - Fotos vollständig; Detailprüfungen offen
   * - 12.–13.12.2026
     - AP02–AP04: Arbeitsumgebung, Schaltplan, erster Fensterkontakt
     - AP02.1: Zubehör erfasst; AP02.2: Docker-Deployment und USB-Erkennung bestätigt; AP02.3: Home Assistant eingerichtet; AP02.4: YAML validiert, Firmwareinstallation offen; AP03–AP04 geplant
   * - 13.–14.12.2026
     - AP05–AP06: Zweiter Fensterkontakt, SHT31, ESPHome
     - Geplant
   * - 13.–14.12.2026
     - AP08: Früher Schnittstellenprototyp und Wahl des Zustellkanals
     - Geplant
   * - 14.–15.12.2026
     - AP07: Home Assistant, Dashboard und Automationen
     - Geplant
   * - 14.–16.12.2026
     - AP08: Eigene Softwareintegration und Fehlerbehandlung
     - Geplant
   * - 16.–17.12.2026
     - AP09: Montage, Gesamttests und Fehlerbehebung
     - Geplant
   * - 12.–18.12.2026
     - AP10: Fortlaufende Dokumentation und Abschluss der Realisierung (09A)
     - Begonnen; Abgabe am 18.12.2026 geplant

Die Beschaffung fehlender Hilfsmittel ist eine Abhängigkeit für den
Hardwareaufbau. Der Plan ist bei Verzögerungen oder technischen
Problemen anzupassen. Die Einführungsbereitschaft ist erst nach den
Tests und der Risikobeurteilung zu beurteilen.

Wareneingang und Materialkontrolle
----------------------------------

Lieferumfang und Vorgehen
~~~~~~~~~~~~~~~~~~~~~~~~~

Am 12.12.2026 habe ich die Lieferung mit dem Konzeptbericht und dem
Lieferschein abgeglichen und elf eigene Fotos der gelieferten Artikel
aufgenommen. Jede Aufnahme zeigt gemäss meiner Zuordnung eine andere
gelieferte Einheit bzw. ein anderes Set. Es gibt keine Doppelaufnahmen.
Ich verwende die IDs HW-01 bis HW-07 als feste Referenzen für den
weiteren Aufbau, den Schaltplan und die Fehlersuche.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/01_material/00_lieferschein.png
   :alt: Lieferschein mit sieben Artikelpositionen, Artikelnummern und Mengen
   :width: 90%
   :align: center

   Lieferumfang von Bastelgarage als Grundlage des Soll-Ist-Abgleichs.

Hardwareinventar mit eigenen Fotos
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Die folgende Tabelle enthält den fotografisch dokumentierten Ist-Stand.
Die angegebenen technischen Funktionen entsprechen dem geplanten
Einsatz aus dem Konzeptbericht. Die Fotos belegen die vorhandenen
Einheiten und Verpackungen, nicht deren elektrische Funktionsfähigkeit.

.. list-table:: Materialkontrolle vom 12.12.2026
   :header-rows: 1
   :widths: 11 23 16 23 27

   * - ID / Artikelnummer
     - Komponente / Menge
     - Eigene Fotos
     - Hauptfunktion / Einsatz
     - Prüfergebnis / offene Prüfung
   * - **HW-01**

       420016
     - **Breadboard Fullsize (Stellarsource MB-102)**

       Soll: 1 Stück

       Ist: 1 Steckplatine in Verpackung
     - .. image:: ../../../_static/img/sem4/iot/Smart_Window/01_material/hw01_breadboard.jpg
          :alt: MB-102 in Originalverpackung
          :width: 145px

       MB-102 in Originalverpackung
     - Lötfreier Aufbau und Verteilung der elektrischen Verbindungen. Einsatz: 1.
     - Modell lesbar; Kontaktreihen teilweise sichtbar. Durchgang und Stromschienen noch prüfen.
   * - **HW-02**

       420027
     - **Dupont-Jumperkabel, 10 cm**

       Soll: 1 Set (60 Stück)

       Ist: 1 Kabelset
     - .. image:: ../../../_static/img/sem4/iot/Smart_Window/01_material/hw02_jumperkabel.jpg
          :alt: Farbige Dupont-Jumperkabel
          :width: 145px

       Farbige Dupont-Jumperkabel
     - Verbindung zwischen FireBeetle, Steckplatine und Schaltung. Einsatz nach Bedarf.
     - Stift- und Buchsenanschlüsse sichtbar. Anzahl, Länge und Steckertypen noch einzeln prüfen.
   * - **HW-03**

       420310
     - **Magnetische Tür-/Fensterkontakte**

       Soll: 3 Sets

       Ist: 3 separat fotografierte Sets
     - .. image:: ../../../_static/img/sem4/iot/Smart_Window/01_material/hw03_fensterkontakt_01.jpg
          :alt: Fensterkontakt 01 in Verpackung
          :width: 145px

       Fensterkontakt 01 in Verpackung

       .. image:: ../../../_static/img/sem4/iot/Smart_Window/01_material/hw03_fensterkontakt_02.jpg
          :alt: Fensterkontakt 02 in Verpackung
          :width: 145px

       Fensterkontakt 02 in Verpackung

       .. image:: ../../../_static/img/sem4/iot/Smart_Window/01_material/hw03_fensterkontakt_03.jpg
          :alt: Fensterkontakt 03 in Verpackung
          :width: 145px

       Fensterkontakt 03 in Verpackung
     - Erkennung der beiden Fensterzustände über einen Reedkontakt. Einsatz: 2, Reserve: 1.
     - Artikelnummer auf allen drei Beuteln lesbar. Vollständigkeit der Sets und Schaltverhalten noch prüfen.
   * - **HW-04**

       420538
     - **LIYY-Kabel 2 x 0.25 mm²**

       Soll: 10 m

       Ist: 1 Kabelbund
     - .. image:: ../../../_static/img/sem4/iot/Smart_Window/01_material/hw04_liyy_kabel.jpg
          :alt: Graues Verbindungskabel im Beutel
          :width: 145px

       Graues Verbindungskabel im Beutel
     - Verlängerung der zweiadrigen Fensterkontaktleitungen. Einsatz nach Mass; Rest als Reserve.
     - Grauer Kabelbund sichtbar. Länge, Aderzahl und Querschnitt nicht anhand des Fotos verifiziert.
   * - **HW-05**

       421574
     - **SHT31, wetterfester Temperatur- und Feuchtesensor**

       Soll: 2 Stück

       Ist: 2 separat fotografierte Sensoren
     - .. image:: ../../../_static/img/sem4/iot/Smart_Window/01_material/hw05_sht31_01.jpg
          :alt: Erster Sensor in Antistatikverpackung
          :width: 145px

       Erster Sensor in Antistatikverpackung

       .. image:: ../../../_static/img/sem4/iot/Smart_Window/01_material/hw05_sht31_02.jpg
          :alt: Zweiter Sensor in Antistatikverpackung
          :width: 145px

       Zweiter Sensor in Antistatikverpackung
     - Messung von Raumtemperatur und relativer Luftfeuchtigkeit; geplante I2C-Anbindung. Einsatz: 1, Reserve: 1.
     - Sensoren in ESD-Verpackungen. Typzuordnung gemäss Bestellung und Bauform; Modellkennzeichnung, Aderbelegung und Funktion noch prüfen.
   * - **HW-06**

       421926
     - **DFRobot FireBeetle ESP32-E (DFR0654-F)**

       Soll: 2 Stück

       Ist: 2 separat fotografierte Boards
     - .. image:: ../../../_static/img/sem4/iot/Smart_Window/01_material/hw06_firebeetle_01.jpg
          :alt: Erstes FireBeetle-Board mit Verpackung und Anschlussleisten
          :width: 145px

       Erstes FireBeetle-Board mit Verpackung und Anschlussleisten

       .. image:: ../../../_static/img/sem4/iot/Smart_Window/01_material/hw06_firebeetle_02.jpg
          :alt: Zweites FireBeetle-Board mit Verpackung und Anschlussleisten
          :width: 145px

       Zweites FireBeetle-Board mit Verpackung und Anschlussleisten
     - Erfassung der Sensordaten, Verarbeitung und WLAN-Kommunikation mit ESPHome. Einsatz: 1, Reserve: 1.
     - Modell und Artikelnummer auf beiden Verpackungen lesbar. Angelötete Buchsenleisten am geöffneten Board sichtbar; USB-Erkennung bestätigt. Pinbelegung und Firmware-Kommunikation noch prüfen.
   * - **HW-07**

       425430
     - **Widerstandsset, 600 Stück, 1/4 W, 1 %**

       Soll: 1 Set

       Ist: 1 Widerstandsbox
     - .. image:: ../../../_static/img/sem4/iot/Smart_Window/01_material/hw07_widerstaende.jpg
          :alt: Widerstandsbox mit Wertetabelle und Artikeletikett
          :width: 145px

       Widerstandsbox mit Wertetabelle und Artikeletikett
     - Unter anderem zwei 10-kΩ-Pull-up-Widerstände für definierte Eingangspegel der Fensterkontakte.
     - Artikelnummer lesbar; laut Aufdruck 30 Werte zu je 20 Stück, darunter 10 kΩ. Inhalt und Messwerte noch prüfen.

Ergebnis der fotografischen Kontrolle
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Alle sieben bestellten Artikelpositionen sind auf den elf Fotos
vertreten. Drei Fensterkontakt-Sets, zwei Sensoren und zwei FireBeetle-
Boards sind jeweils separat fotografiert. Eine fehlende Artikelposition
ist nicht erkennbar. Die Einzellängen, die genaue Stückzahl innerhalb
der Kabel- und Widerstandssets sowie verdeckte Bestandteile wurden
noch nicht überprüft. Die Sichtkontrolle ausgepackter Bauteile und die
elektrische Funktionsprüfung sind ebenfalls offen.

Die Verpackung des Widerstandssets weist 10 kΩ als verfügbaren Wert aus.
Damit ist der für die Fenstereingänge vorgesehene Widerstandswert laut
Aufdruck enthalten. Die tatsächlich verwendeten Widerstände werden vor
dem Einbau identifiziert und nach Möglichkeit gemessen.

Einsatz- und Ersatzkomponenten
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Gemäss Konzept benötige ich zwei Fensterkontakte, einen SHT31 und
einen FireBeetle ESP32-E. Jeweils ein weiterer Fensterkontakt, ein
SHT31 und ein FireBeetle sind als Reserve vorgesehen. Die Bildnummern
01, 02 und 03 dienen zur eindeutigen Zuordnung der Lieferfotos; die
physische Kennzeichnung der Einsatz- und Reservegeräte erfolgt erst
beim Aufbau. Die Reservegeräte bleiben bis zur Verwendung geschützt
verpackt.

Zusätzlich benötigte Hilfsmittel
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Am 12.12.2026 habe ich weiteres Zubehör organisiert und fünf eigene
Fotos aufgenommen. Zwei bereits vorhandene Apple-Netzteile sind auf
einem gemeinsamen Foto abgebildet. Die Mengen der verpackten Sets
entsprechen den Verpackungsangaben und wurden nicht einzeln gezählt.
Ich ergänze das Inventar mit festen IDs für die vorhandenen Hilfsmittel.

.. list-table:: Ergänzende Hilfsmittel (12.12.2026)
   :header-rows: 1
   :widths: 10 23 16 23 28

   * - ID
     - Zubehör / Menge
     - Eigenes Foto
     - Hauptfunktion
     - Beurteilung / offene Prüfung
   * - **HM-01**
     - **Migros Electronics USB-A-auf-USB-C-Kabel**

       1 Stück, 1 m
     - .. image:: ../../../_static/img/sem4/iot/Smart_Window/01_material/hm01_usb_datenkabel.jpg
          :alt: Migros Electronics USB-A-auf-USB-C-Kabel
          :width: 145px
     - USB-Verbindung zum PC für Stromversorgung und Programmierung.
     - Steckertypen und Länge erkennbar. USB-Geräteerkennung am PC bestätigt; serielle Kommunikation mit dem Mikrocontroller noch prüfen.
   * - **HM-02**
     - **WAGO 221-412 Verbindungsklemmen**

       1 Packung, 16 Stück laut Aufdruck
     - .. image:: ../../../_static/img/sem4/iot/Smart_Window/01_material/hm02_wago_221_412.jpg
          :alt: WAGO 221-412 Verbindungsklemmen
          :width: 145px
     - Lötfreie Verlängerung der Fensterkontaktleitungen. Je Ader eine separate Klemme.
     - Für LIYY mit 0.25 mm² geeignet. Feindrähtig 0.14–4 mm², massiv/mehrdrähtig 0.2–4 mm²; Abisolierlänge 11 mm. Querschnitt der Sensoradern und fester Sitz noch prüfen.
   * - **HM-04**
     - **Apple USB-Netzteile**

       2 Stück, links USB-C, rechts USB-A; USB-C-auf-USB-C-Kabel laut eigener Angabe vorhanden
     - .. image:: ../../../_static/img/sem4/iot/Smart_Window/01_material/hm04_apple_netzteile.jpg
          :alt: Apple USB-Netzteile
          :width: 145px
     - Spätere separate 5-V-Stromversorgung des FireBeetle. Bevorzugt USB-C-Netzteil.
     - Modell, Ausgangsspannung und Stromstärke anhand der Typenschilder noch bestätigen. Dauerbetrieb und USB-C-auf-USB-C-Kompatibilität praktisch prüfen.
   * - **HM-05**
     - **Steffen Isolierband (7084 119)**

       2 Rollen, je 15 mm × 10 m laut Aufdruck
     - .. image:: ../../../_static/img/sem4/iot/Smart_Window/01_material/hm05_isolierband.jpg
          :alt: Steffen Isolierband (7084 119)
          :width: 145px
     - Ergänzender Schutz und provisorische Bündelung von Niederspannungsleitungen.
     - Vorhanden; kein Ersatz für eine sichere Klemme, Zugentlastung oder dauerhafte Befestigung.
   * - **HM-06**
     - **tesa Powerstrips Small (57550-00014)**

       1 Packung, 14 Stück laut Aufdruck
     - .. image:: ../../../_static/img/sem4/iot/Smart_Window/01_material/hm06_powerstrips.jpg
          :alt: tesa Powerstrips Small (57550-00014)
          :width: 145px
     - Lösbare Montage der beiden Reedkontakte und Magnete ohne Bohren.
     - Vier Klebestreifen vorgesehen. Eignung der Fensteroberfläche, Abstand der Kontakte und frei zugängliche Abziehlaschen noch prüfen.

Stromversorgung und Arbeitsumgebung
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Für die Erstprogrammierung verwende ich HM-01 zwischen PC und
FireBeetle. Die USB-Geräteerkennung ist erfolgreich (siehe technische
Arbeitsumgebung). Ein separates Netzteil ist hierfür nicht nötig. Für den späteren Dauerbetrieb bevorzuge ich das vorhandene
Apple-USB-C-Netzteil mit USB-C-auf-USB-C-Kabel, sofern das Typenschild
und der Funktionstest die Eignung bestätigen. Das FireBeetle DFR0654-F
ist laut Hersteller für 5 V DC am USB-C-Anschluss ausgelegt. Im
Schaltplan V1.0 sind die USB-C-Erkennungswiderstände vorhanden.
Ein standardkonformes USB-PD-Netzteil liefert ohne Aushandlung keine
höhere Spannung als 5 V. Die üblichen Apple-18-/20-W-Netzteile bieten
5 V / 3 A; das übliche USB-A-5-W-Modell 5 V / 1 A. Die konkreten
Modelle meiner Netzteile sind noch nicht bestätigt. Das USB-A-Netzteil
ist eine mögliche Alternative, deren Stabilität unter Last zu prüfen ist.

Anpassung des Prüf- und Beschaffungsvorgehens
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Ich wähle einen pragmatischen, schrittweisen Aufbau mit den vorhandenen
Hilfsmitteln. Ein Multimeter ist für diesen Zwischenstand nicht als
vorhanden bestätigt. Für den ersten Prototyp plane ich daher die
Identifikation der 10-kΩ-Widerstände anhand der Sortimentsbeschriftung
und Farbringe, die Überprüfung der Fensterkontakte anhand der
GPIO-Zustände und die Überprüfung der Sensorkommunikation über ESPHome
und I2C. Diese Methoden ersetzen keine unabhängige Widerstands-,
Spannungs- oder Durchgangsmessung. Falls die Fehlersuche oder ein
Testnachweis solche Messungen erfordert, organisiere ich ein Multimeter,
vorzugsweise leihweise. Nicht durchführbare Messungen kennzeichne ich
explizit. Die Anforderungen A01–A10 und Testfälle T01–T18 bleiben bestehen.

Für die Verlängerung des LIYY-Kabels benötige ich noch ein geeignetes Werkzeug
zum Abmanteln und Abisolieren sowie bei Bedarf einen Kabelschneider.
Für die Erstprogrammierung und den ersten Versuch mit kurzen,
vorgefertigten Leitungen ist dies kein Hindernis. Die Eignung der
Anschlussenden und Klemmstellen wird vor der Verdrahtung geprüft.
Ein Referenzthermometer bleibt optional und ist noch nicht bestätigt.

Ich verwende die Verbindungsklemmen und das Isolierband ausschliesslich
für die Niederspannungsschaltung; Netzteile werden nicht geöffnet oder
verändert. Verdrahtungsarbeiten erfolgen bei getrennter Stromversorgung.

Technische Arbeitsumgebung
--------------------------

Erste USB-Inbetriebnahme (12.12.2026)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Ich habe einen FireBeetle ESP32-E (HW-06) ausgepackt und mit dem
USB-A-auf-USB-C-Kabel (HM-01) an meinen Windows-PC angeschlossen.
Die grüne LED leuchtet. Die bereits angelöteten Buchsenleisten sind
sichtbar und ermöglichen den lötfreien Anschluss über Jumperkabel.
Die zusätzlich gelieferten Stiftleisten werden dafür nicht benötigt.
Sensoren und Breadboard sind noch nicht angeschlossen.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/02_hardwareaufbau/firebeetle_usb_erstinbetriebnahme.png
   :alt: FireBeetle mit USB-C-Verbindung, grüner LED und angelöteten Buchsenleisten
   :width: 320px
   :align: center

   Erster USB-Testaufbau des FireBeetle ohne externe Sensorik.

Im Windows-Geräte-Manager wird unter «Anschlüsse (COM & LPT)»
``USB-SERIAL CH340K (COM7)`` angezeigt. Damit ist die USB-Erkennung
nachgewiesen. Eine zusätzliche Treiberinstallation ist für diesen
Stand nicht erforderlich. Die Kommunikation mit dem ESP32 selbst
und die Firmware-Inbetriebnahme sind noch nicht nachgewiesen.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/02_hardwareaufbau/windows_ch340k_com7.png
   :alt: Windows-Geräte-Manager mit USB-SERIAL CH340K am Anschluss COM7
   :width: 90%
   :align: center

   Erkennung der USB-Seriell-Schnittstelle am Windows-PC.

.. list-table:: Vorprüfung der USB-Inbetriebnahme
   :header-rows: 1
   :widths: 35 45 20

   * - Prüfschritt
     - Ist-Ergebnis
     - Status
   * - USB-Stromversorgung
     - Grüne LED leuchtet; keine unabhängige Spannungsmessung.
     - Bestätigt
   * - USB-Geräteerkennung
     - USB-SERIAL CH340K (COM7) sichtbar.
     - Bestätigt
   * - Serielle Kommunikation mit ESP32 und Firmware
     - Noch nicht durchgeführt.
     - Offen

Diese Vorprüfung ersetzt keinen der Testfälle T01–T18 aus dem Konzept.

Containerbasierte Entwicklungsumgebung (12.12.2026)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Abweichend von der bisherigen Home-Assistant-OS-Umgebung in VirtualBox
betreibe ich Home Assistant und ESPHome lokal unter Windows mit Docker
Desktop (WSL 2) und Docker Compose. Die Konfiguration wird in einem
separaten Git-Repository namens ``smart-window`` versioniert. Dadurch
kann ich die Dienste unabhängig von der bisherigen Modulumgebung
betreiben und später auf eine andere Docker-Umgebung übertragen.
Die Migration auf Ubuntu Server ist nicht Gegenstand dieser Realisierung.

.. list-table:: Technische Arbeitsumgebung
   :header-rows: 1
   :widths: 35 40 25

   * - Komponente
     - Version / Konfiguration
     - Status
   * - Docker CLI
     - 29.1.3
     - Bestätigt
   * - Docker Compose
     - v2.40.3-desktop.1
     - Bestätigt
   * - Docker Desktop / WSL
     - Linux-Container, WSL 2
     - Läuft
   * - Home Assistant Container
     - 2026.12.2
     - Container läuft; Weboberfläche erreichbar
   * - ESPHome
     - 2026.11.3 (Device Builder 1.28.2)
     - Container healthy; Weboberfläche erreichbar

Die Laufzeitdaten liegen unter ``data/`` und sind gemäss der vorgesehenen
Git-Konfiguration von der Versionsverwaltung ausgeschlossen. Die
versionierten Verzeichnisse ``esphome/`` und ``homeassistant/`` dienen
als Quelle für projektrelevante Konfigurationen; sie sind nicht
automatisch mit den Laufzeitverzeichnissen synchronisiert. Die erste
ESPHome-Konfiguration ist bereits erstellt und validiert. Die lokale
Datei ``.env`` wird nicht versioniert, die Vorlage ``.env.example``
enthielt beim ersten Deployment die Zeitzone ``Europe/Zurich`` und
die beiden Image-Tags ``stable``. Die tatsächlich installierten Versionen
wurden per Kommandozeile ermittelt. Für reproduzierbare Deployments
werden die Tags ``2026.12.2`` (Home Assistant) und ``2026.11.3`` (ESPHome)
in beiden Dateien vorgesehen. Der erneute Start mit den fixierten
Tags ist zu diesem Stand noch nicht bestätigt. Die bestehenden Docker-Projekte bleiben ausserhalb des
Smart-Window-Compose-Projekts.

.. code-block:: yaml
   :caption: compose.yaml – lokales Deployment

   name: smart-window

   services:
     homeassistant:
       image: ghcr.io/home-assistant/home-assistant:${HA_VERSION:-stable}
       restart: unless-stopped
       stop_grace_period: 60s
       environment:
         TZ: ${TZ:-Europe/Zurich}
       ports:
         - "127.0.0.1:8123:8123"
       volumes:
         - ./data/homeassistant:/config
       networks:
         - smart-window-network

     esphome:
       image: ghcr.io/esphome/esphome:${ESPHOME_VERSION:-stable}
       restart: unless-stopped
       environment:
         TZ: ${TZ:-Europe/Zurich}
         ESPHOME_DASHBOARD_USE_PING: "true"
       ports:
         - "127.0.0.1:6052:6052"
       volumes:
         - ./data/esphome:/config
       networks:
         - smart-window-network

   networks:
     smart-window-network:
       driver: bridge

Die beiden Weboberflächen sind vorerst ausschliesslich über die lokale
Loopback-Adresse des Windows-PCs erreichbar. Das separate Bridge-Netzwerk
trennt das Projekt von den anderen Compose-Netzwerken. Die Kommunikation
mit dem ESP32 im WLAN und die automatische Geräteerkennung sind noch
nicht getestet; bei Bedarf wird die Integration über die Geräte-IP
vorgenommen.

Deployment und Funktionsnachweis
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Nach dem Start von Docker Desktop habe ich die Linux-Container-Umgebung
überprüft. Beide Images wurden mit ``docker compose pull`` erfolgreich
heruntergeladen. Anschliessend waren die beiden Weboberflächen erreichbar.
Die Screenshots belegen den ersten Start vor der Einrichtung der Geräte.
Die anschliessende Kontrolle mit ``docker compose ps`` bestätigt, dass
beide Container laufen. ESPHome wechselte von ``health: starting``
zu ``healthy``; für Home Assistant wurde der Status ``Up`` ausgegeben.
Die installierten Versionen wurden direkt in den Containern ermittelt.

.. code-block:: text
   :caption: Versionsprüfung am 12.12.2026 (PowerShell)

   PS> docker compose exec homeassistant python -m homeassistant --version
   2026.12.2
   PS> docker compose exec esphome esphome version
   Version: 2026.11.3

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/03_arbeitsumgebung/homeassistant_erststart.png
   :alt: Home Assistant Willkommensseite nach dem ersten Containerstart
   :width: 90%
   :align: center

   Home Assistant – Ersteinrichtung unter localhost:8123 erreichbar.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/03_arbeitsumgebung/esphome_erststart.png
   :alt: ESPHome Device Builder mit leerem Geräteverzeichnis
   :width: 90%
   :align: center

   ESPHome Device Builder – Weboberfläche unter localhost:6052 erreichbar.

.. list-table:: Vorprüfung des Deployments
   :header-rows: 1
   :widths: 35 45 20

   * - Prüfschritt
     - Ist-Ergebnis
     - Status
   * - Docker Engine erreichbar
     - Linux-Container; WSL-Distribution läuft.
     - Bestätigt
   * - Images herunterladen
     - Beide Images erfolgreich heruntergeladen.
     - Bestätigt
   * - Containerstatus
     - Home Assistant: Up; ESPHome: Up (healthy).
     - Bestätigt
   * - Softwareversionen
     - Home Assistant 2026.12.2; ESPHome 2026.11.3.
     - Bestätigt
   * - Home Assistant öffnen
     - Willkommensseite sichtbar.
     - Bestätigt
   * - ESPHome öffnen
     - Device Builder sichtbar.
     - Bestätigt
   * - ESP32-Anbindung / API / OTA
     - Noch nicht durchgeführt.
     - Offen

Diese Vorprüfung ist noch kein Nachweis der Sensor- und
Automationsfunktionen gemäss A01–A10.

Home-Assistant-Ersteinrichtung (AP02.3)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Am 12.12.2026 habe ich die lokale Home-Assistant-Instanz eingerichtet.
Die erfolgreiche Anmeldung und das erreichbare Dashboard sind durch
meinen Screenshot bestätigt. Die Instanz trägt den Namen ``TofuHome``;
das IoT-Projekt und das technische Repository heissen weiterhin
``smart-window``. Die spätere TofuBox-Integration bleibt ausserhalb
der aktuellen Realisierung.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/03_arbeitsumgebung/homeassistant_dashboard_eingerichtet.png
   :alt: Home-Assistant-Dashboard nach erfolgreicher Anmeldung
   :width: 90%
   :align: center

   Erreichbares Dashboard nach der Ersteinrichtung.

Die Oberfläche ist auf Englisch eingestellt. Als regionale Einstellungen
sind die Schweiz, CHF, metrische Einheiten (Celsius) und mitteleuropäische
Zeit sichtbar. Die Compose-Zeitzone lautet ``Europe/Zurich``. Die genaue
IANA-Zeitzone in Home Assistant wurde nicht separat per API geprüft.
Die Zeiteinstellungen sind für die spätere Abendautomatisierung relevant.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/03_arbeitsumgebung/homeassistant_region.png
   :alt: Regionale Einstellungen mit mitteleuropäischer Zeit, metrischen Einheiten und CHF
   :width: 60%
   :align: center

   Ausschnitt der regionalen Systemeinstellungen ohne Standortkarte.

ESPHome-Grundkonfiguration (AP02.4)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Ich entwickle die erste Firmware im technischen Git-Repository. Zunächst
konfiguriere ich nur den Mikrocontroller, das Logging, WLAN und die
Schnittstellen für Home Assistant und spätere Firmwareupdates. Sensoren
werden erst nach der erfolgreichen Grundinbetriebnahme integriert.

.. code-block:: yaml
   :caption: esphome/smart-window.yaml – validierte Grundkonfiguration

   esphome:
     name: smart-window
     friendly_name: Smart Window

   esp32:
     variant: ESP32
     framework:
       type: esp-idf

   logger:
     level: DEBUG

   api:
     encryption:
       key: !secret api_encryption_key

   ota:
     - platform: esphome
       encryption:

   wifi:
     ssid: !secret wifi_ssid
     password: !secret wifi_password

Der FireBeetle verwendet die klassische ESP32-Variante. Die Validierung
bestätigt das ESP-IDF-Framework und löst die vorgesehenen Standardwerte
auf. Die Native API ist für verschlüsselte Kommunikation konfiguriert;
die OTA-Konfiguration verwendet gemäss Validierung denselben Schlüssel.
Die tatsächliche Kommunikation und die Updatefunktion sind noch nicht
getestet.

Zugangsdaten und Konfigurationsbereitstellung
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Die Vorlage ``esphome/secrets.example.yaml`` enthält ausschliesslich
Platzhalter für WLAN-SSID, WLAN-Passwort und API-Schlüssel. Die reale
Datei ``esphome/secrets.yaml`` enthält die lokal hinterlegten Werte.
Den 256-Bit-API-Schlüssel erzeuge ich lokal mit einem kryptografischen
Zufallszahlengenerator und speichere ihn Base64-kodiert. Reale Secrets
werden weder in diesem Bericht noch in Git veröffentlicht. Die
``.gitignore`` ist dafür vorgesehen; die abschliessende Prüfung des
Git-Ausschlusses ist noch nicht durch eine Befehlsausgabe bestätigt.

.. code-block:: yaml
   :caption: esphome/secrets.example.yaml – Vorlage ohne Zugangsdaten

   wifi_ssid: "YOUR_WIFI_SSID"
   wifi_password: "YOUR_WIFI_PASSWORD"
   api_encryption_key: "YOUR_BASE64_ENCRYPTION_KEY"

Das Quellverzeichnis ``esphome/`` ist die massgebende Konfigurationsquelle.
Der Bind Mount ``./data/esphome:/config`` stellt dem Container dagegen
sein separates Laufzeitverzeichnis bereit. Ich kopiere die Konfiguration
und die zugehörigen lokalen Secrets dorthin. Dadurch bleiben generierte
Build-Dateien und Laufzeitmetadaten von den versionierten Quelldateien
getrennt. Nach Änderungen muss die Konfiguration erneut bereitgestellt
werden; Änderungen ausschliesslich im Device Builder würden nicht
automatisch ins Git-Repository zurückfliessen.

.. code-block:: powershell
   :caption: Bereitstellung und Validierung aus dem Projektverzeichnis

   Copy-Item esphome/smart-window.yaml data/esphome/smart-window.yaml
   Copy-Item esphome/secrets.yaml data/esphome/secrets.yaml
   docker compose exec esphome esphome config /config/smart-window.yaml

Validierung und Prüfergebnis
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Die Konfiguration wurde am 12.12.2026 mit ESPHome 2026.11.3 erfolgreich
validiert. Der folgende Auszug enthält nur die relevanten, nicht
sensiblen Zeilen der tatsächlichen PowerShell-Ausgabe.

.. code-block:: text
   :caption: Erfolgreiche ESPHome-Konfigurationsprüfung (Auszug)

   INFO ESPHome 2026.11.3
   INFO Reading configuration /config/smart-window.yaml...
   INFO Configuration is valid!

.. list-table:: Aufgelöste Konfigurationswerte
   :header-rows: 1
   :widths: 42 58

   * - Eigenschaft
     - Wert laut Validierung
   * - ESP32 / Framework
     - ESP32, ESP-IDF 5.5.6
   * - Flash-Grösse / CPU-Frequenz
     - 4 MB / 240 MHz (konfigurierte Werte, keine Hardwaremessung)
   * - Logger
     - DEBUG, 115200 Baud
   * - Native API
     - TCP 6053, Verschlüsselung konfiguriert
   * - OTA
     - TCP 3232, Version 2, Verschlüsselung konfiguriert
   * - WLAN
     - Mindestens WPA2; Zugangsdaten über Secrets

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/04_esphome/smart_window_konfiguration_offline.png
   :alt: Smart Window im ESPHome Device Builder mit Status Offline
   :width: 90%
   :align: center

   Die Konfigurationsdatei wird im Device Builder erkannt. Der Status
   Offline ist vor der ersten Firmwareinstallation erwartungsgemäss.

.. list-table:: Vorprüfung der Firmwarekonfiguration
   :header-rows: 1
   :widths: 37 43 20

   * - Prüfschritt
     - Ist-Ergebnis
     - Status
   * - Lokale Secrets eingerichtet
     - Vom Projektverantwortlichen bestätigt; Werte nicht veröffentlicht.
     - Bestätigt
   * - Konfiguration bereitgestellt
     - Kopierbefehle erfolgreich ausgeführt.
     - Bestätigt
   * - YAML validiert
     - Configuration is valid!
     - Bestätigt
   * - Device Builder
     - Smart Window sichtbar, Offline.
     - Bestätigt
   * - Kompilierung und USB-Installation
     - Noch nicht durchgeführt.
     - Offen
   * - WLAN, Native API und OTA
     - Noch nicht praktisch getestet.
     - Offen

Diese Vorprüfung ersetzt keinen der definierten Funktionstests T01–T18.
Der nächste Schritt ist die Kompilierung der Firmware im ESPHome-Container
und anschliessend die Erstinstallation über USB am Windows-PC.

Weitere Realisierung und Testnachweise
--------------------------------------

Der Schaltplan, die tatsächliche Pinbelegung, die Firmwareinstallation,
die Sensor- und Home-Assistant-Geräteintegration, die eigene
Softwareintegration und die Montage werden in den nachfolgenden
Zwischenständen anhand der real ausgeführten Arbeiten ergänzt.
Vor der Verdrahtung prüfe ich die Board-Version, die Anschlussbelegung
des SHT31 und die Kontaktfunktion. Ich verdrahte im spannungslosen
Zustand und schütze die Elektronik vor elektrostatischer Entladung.

Die Testfälle T01–T18 gemäss Konzeptbericht sind noch nicht
durchgeführt. Es liegen keine elektrischen Messwerte, Firmware-Logs
oder Automationsnachweise vor. Die fotografische Materialkontrolle ist
kein Ersatz für diese Funktionstests.

Vorläufige Einführungsrisiken
-----------------------------

.. list-table:: Offene Punkte vor dem Hardwareaufbau
   :header-rows: 1
   :widths: 35 50 15

   * - Risiko / Unsicherheit
     - Vorgesehene Massnahme
     - Status
   * - Fehlende Hilfsmittel
     - Zubehör erfasst und USB-Erkennung bestätigt; Abisolierwerkzeug organisieren und Netzteil-Typenschilder prüfen.
     - Teilweise offen
   * - Fehlende unabhängige elektrische Messungen
     - Funktionsprüfungen dokumentieren; bei Bedarf Multimeter ausleihen, Messlücken ausdrücklich kennzeichnen.
     - Offen
   * - Unbestätigte Pin- und Aderbelegung
     - Bauteile auspacken, Herstellerunterlagen und Kennzeichnungen prüfen.
     - Offen
   * - Unbekannte elektrische Funktion
     - Einzelkomponenten prüfen; anschliessend schrittweiser Aufbau.
     - Offen
   * - WLAN-Kommunikation und Geräteerkennung unter Docker Desktop
     - ESP32-Verbindung, API und OTA testen; bei Bedarf manuelle IP-Integration. Smartphone-Zugriff separat prüfen.
     - Offen
   * - Unterschiedliche Quell- und Laufzeitkonfigurationen
     - Änderungen in Git pflegen, vor jedem Build bereitstellen und validieren.
     - Offen
   * - Zeitdruck und eigene Softwareintegration
     - Schnittstellenprototyp frühzeitig durchführen und Aufwand nachführen.
     - Offen

Eine abschliessende Risikobeurteilung ist erst nach der Realisierung
und den Tests möglich. Eine Einführung ist zum jetzigen Zeitpunkt
noch nicht freigegeben.

Zwischenfazit
-------------

Die fotografische Erfassung des Lieferumfangs ist abgeschlossen.
Die Hardware und wesentliche Hilfsmittel sind als Ausgangspunkt für den
geplanten Prototypen vorhanden. Ein geeignetes Abisolierwerkzeug,
Typenschild- und Detailprüfungen sowie elektrische Tests stehen noch aus.
Die erste USB-Geräteerkennung des FireBeetle am Windows-PC ist bestätigt.
Die lokale Docker-Umgebung mit Home Assistant und ESPHome ist
über den Browser erreichbar; beide Container laufen und der ESPHome-
Healthcheck ist erfolgreich. Die Softwareversionen sind bestätigt.
Home Assistant ist eingerichtet und die ESPHome-Grundkonfiguration
ist erfolgreich validiert. Als Nächstes kompiliere und installiere ich
die Firmware und prüfe WLAN- sowie API-Kommunikation. Der Neustart mit
fixierten Image-Tags und die aktuellen Git-Commits sind noch nicht
bestätigt. Die Sensorverdrahtung und die Funktionstests folgen danach.

Quellen und Nachweise
---------------------

* Initialisierungsbericht und Konzeptbericht meines Smart-Window-Projekts.
* Lieferschein der Hardwarebestellung von Bastelgarage (siehe oben).
* Elf eigene Aufnahmen der gelieferten Hardware vom 12.12.2026.
* Fünf eigene Aufnahmen der ergänzenden Hilfsmittel vom 12.12.2026.
* Eigene Aufnahme des USB-Testaufbaus und Screenshot des Windows-Geräte-Managers vom 12.12.2026.
* Eigene PowerShell-Ausgaben zur Docker-Umgebung, zum Image-Download, Containerstatus und zur Versionsprüfung, Compose-Konfiguration sowie zwei Screenshots der Weboberflächen vom 12.12.2026. Der ESPHome-Screenshot wurde um die Browserleiste gekürzt.
* `DFRobot – FireBeetle ESP32-E DFR0654-F <https://wiki.dfrobot.com/dfr0654-f>`_ (abgerufen am 12.12.2026).
* `DFRobot – Schaltplan DFR0654 V1.0 <https://dfimg.dfrobot.com/nobody/wiki/fd28d987619c16281bdc4f40990e5a1c.PDF>`_ (abgerufen am 12.12.2026).
* `WAGO – Verbindungsklemme 221-412 <https://www.wago.com/global/installation-terminal-blocks-and-connectors/splicing-connector-with-levers/p/221-412>`_ (abgerufen am 12.12.2026).
* `Apple – Wichtige Sicherheitsinformationen, Netzteilspezifikationen <https://support.apple.com/guide/iphone/important-safety-information-iph301fc905/ios>`_ (abgerufen am 12.12.2026).

* Eigene Screenshots der Home-Assistant-Ersteinrichtung und der ESPHome-Gerätekonfiguration sowie PowerShell-Ausgabe der YAML-Validierung vom 12.12.2026. Standortkarte nicht übernommen.
* `ESPHome – Command Line Interface <https://esphome.io/guides/cli/>`_ (abgerufen am 12.12.2026).
