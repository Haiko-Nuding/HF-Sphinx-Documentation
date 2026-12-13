Realisierungsbericht – Smart Window
===================================

:Autor: Haiko Nuding
:Modul: IoT – Semester 04
:Datum: 13.12.2026
:Version: 0.5
:Status: Firmware-Inbetriebnahme, WLAN, Home-Assistant-Integration und verschlüsseltes OTA bestätigt; Sensoraufbau offen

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
validierte ESPHome-Grundkonfiguration sowie deren Installation, WLAN-Fehlerbehebung,
Home-Assistant-Integration und verschlüsselte OTA-Updates. Der separate
Stromversorgungstest wurde von mir als erfolgreich bestätigt.
Sensorschaltungen wurden noch nicht aufgebaut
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
     - Status am 13.12.2026
   * - 12.12.2026
     - AP01: Wareneingang und fotografisches Hardwareinventar
     - Fotos vollständig; Detailprüfungen offen
   * - 12.–13.12.2026
     - AP02–AP04: Arbeitsumgebung, Schaltplan, erster Fensterkontakt
     - AP02.1: Zubehör erfasst; AP02.2: Docker-Deployment und USB-Erkennung bestätigt; AP02.3: Home Assistant eingerichtet; AP02.4: Firmware, WLAN, API und OTA bestätigt; separater Versorgungstest gemeldet; AP03–AP04 geplant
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
     - Modell und Artikelnummer auf beiden Verpackungen lesbar. Angelötete Buchsenleisten am geöffneten Board sichtbar; USB-Erkennung bestätigt. Firmware-Kommunikation des Hauptboards bestätigt (13.12.2026); Pinbelegung und Reserveboard noch prüfen.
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
     - Modell, Ausgangsspannung und Stromstärke anhand der Typenschilder noch bestätigen. Separater USB-Versorgungstest am 13.12.2026 als erfolgreich gemeldet; konkretes Netzteilmodell, Dauerbetrieb und USB-C-auf-USB-C-Kompatibilität bleiben offen.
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
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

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

.. list-table:: Vorprüfung der USB-Inbetriebnahme (12.12.2026)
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
in beiden Dateien verwendet. Am 13.12.2026 stellte ich fest, dass die lokale
``.env`` noch ``stable`` enthielt, obwohl die Vorlage bereits angepasst war.
Nach Übernahme der Vorlage (``Copy-Item .env.example .env -Force``),
``docker compose config --images``, ``docker compose pull`` und
``docker compose up -d`` bestätigte ``docker compose ps`` beide
versionsspezifischen Image-Tags und laufende Container. Der ESPHome-
Healthcheck war unmittelbar danach noch in der Startphase; die spätere
Kompilierung und Gerätekommunikation bestätigen die Funktion des Dienstes.
Die bestehenden Docker-Projekte bleiben ausserhalb des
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

.. list-table:: Vorprüfung des Deployments (12.12.2026)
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
Zum Zeitpunkt der Validierung waren Kommunikation und Updatefunktion noch
nicht getestet. Die praktischen Nachweise vom 13.12.2026 folgen unten.

Zugangsdaten und Konfigurationsbereitstellung
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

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

.. list-table:: Vorprüfung der Firmwarekonfiguration (12.12.2026)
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
Die folgende Inbetriebnahme baut auf dieser validierten Konfiguration auf.

Firmware-Inbetriebnahme und Kommunikation (AP02.4, 13.12.2026)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Kompilierung und Speicherbedarf
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Die validierte YAML-Datei wird durch ESPHome in C++-Quellcode umgesetzt
und mit ESP-IDF für den ESP32 kompiliert. Für diesen Schritt ist keine
USB-Verbindung erforderlich. Die Build-Artefakte entstehen unter
``/config/.esphome/build/smart-window/build/`` und sind dank Bind Mount
auch unter ``data/esphome/.esphome/build/smart-window/build/`` verfügbar.

.. code-block:: powershell

   docker compose exec esphome esphome compile /config/smart-window.yaml

.. code-block:: text
   :caption: Auszug aus dem ersten erfolgreichen Build

   RAM:   [==        ]  24.3% (used 43916 bytes from 180736 bytes)
   Flash: [====      ]  39.9% (used 731783 bytes from 1835008 bytes)
   INFO Successfully compiled program.

.. list-table:: Speicherstatistik der Grundfirmware
   :header-rows: 1
   :widths: 35 25 25 15

   * - Bereich
     - Belegt (Bytes)
     - Gesamt (Bytes)
     - Belegt
   * - DRAM
     - 43'916
     - 180'736
     - 24.3 %
   * - IRAM
     - 77'111
     - 131'072
     - 58.83 %
   * - Flash (App-Partition)
     - 731'783
     - 1'835'008
     - 39.9 %

Die Werte beschreiben den statischen Build, nicht die dynamische
Heap-Auslastung oder den gesamten physischen Flash-Speicher. Die
Toolchain verwendet ESP-IDF 5.5.6, esptool 4.14.0 und CMake 3.30.2.
Die Factory-Datei wurde mit ``Get-Item`` unter Windows nachgewiesen:
797'440 Bytes, Änderungsdatum 13.12.2026, 12:51 Uhr. Der interne
Build-Zeitstempel des ersten Logs stammt vom 12.12.2026; der
Dateinachweis und die später installierte Firmware belegen den Stand
vom 13.12.2026. Nach Einbindung der Sensorik prüfe ich den Speicherbedarf erneut.

.. list-table:: Erzeugte Firmwaredateien
   :header-rows: 1
   :widths: 40 60

   * - Datei
     - Funktion
   * - firmware.factory.bin
     - Erstinstallation über USB, einschliesslich Bootloader und Partitionstabelle
   * - firmware.ota.bin / smart-window.bin
     - Anwendungsfirmware für spätere Updates; der Upload verwendete smart-window.bin
   * - firmware.elf
     - Programmdatei mit zusätzlichen Informationen für Debugging

Die Build-Dateien können Zugangsdaten enthalten und werden nicht in Git
oder in die Schulabgabe aufgenommen.

USB-Erstinstallation
^^^^^^^^^^^^^^^^^^^^

Der Linux-Container hat keinen direkten Zugriff auf den Windows-COM-Port.
Deshalb verwende ich ESPHome Web im Browser und installiere die bereits
kompilierte Factory-Datei über die serielle USB-Verbindung. Eine generische
Ersteinrichtungsfirmware oder zusätzliche USB-Durchreichung ist nicht nötig.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/04_esphome/esphome_web_connected.png
   :alt: ESPHome Web zeigt Verbunden
   :width: 90%
   :align: center

   Serielle Verbindung zwischen Browser und FireBeetle.


.. figure:: ../../../_static/img/sem4/iot/Smart_Window/04_esphome/esphome_web_factory_image.png
   :alt: Auswahl der Factory-Binärdatei
   :width: 90%
   :align: center

   Auswahl der selbst kompilierten Datei firmware.factory.bin.


.. figure:: ../../../_static/img/sem4/iot/Smart_Window/04_esphome/esphome_web_installation_success.png
   :alt: ESPHome Web meldet Installation abgeschlossen
   :width: 90%
   :align: center

   Erfolgreiche Erstinstallation der eigenen Firmware.

WLAN-Fehleranalyse und Wiederholungstest (ERR-01)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Die erste Firmware startete, konnte aber keine Verbindung zum WLAN
aufbauen. Die seriellen Logs meldeten wiederholt ``Probe Request
Unsuccessful``, ``Connecting to network failed`` und ``No networks found``.
Der konfigurierte WLAN-Name gehörte zum 5-GHz-Netz. Das FireBeetle ESP32-E
unterstützt nur 2.4 GHz. Mit ``netsh wlan show networks mode=bssid``
identifizierte ich das eigene 2.4-GHz-Netz auf Kanal 11 (WPA2-Personal,
CCMP). Ich korrigierte die lokale SSID, stellte die Secrets erneut bereit,
kompilierte die Firmware nochmals und installierte sie erneut über USB.
Der API-Schlüssel blieb unverändert. Die WLAN-Daten sind nicht versioniert.

.. code-block:: powershell

   Copy-Item esphome/secrets.yaml data/esphome/secrets.yaml -Force
   docker compose exec esphome esphome compile /config/smart-window.yaml


.. figure:: ../../../_static/img/sem4/iot/Smart_Window/04_esphome/esphome_wifi_error.png
   :alt: Serielle Logs mit WLAN-Verbindungsfehlern
   :width: 90%
   :align: center

   Fehlgeschlagener WLAN-Verbindungsaufbau vor der Korrektur (SSID anonymisiert).


.. figure:: ../../../_static/img/sem4/iot/Smart_Window/04_esphome/esphome_device_builder_online.png
   :alt: Smart Window im Device Builder online
   :width: 90%
   :align: center

   Erfolgreicher Wiederholungstest: Smart Window ist über das Netzwerk erreichbar.

Die drahtlosen Logs im Device Builder bestätigten anschliessend
``Connected: YES``, Kanal 11, Signalstärke -50 dBm sowie die Native API
auf TCP 6053 mit ``Noise encryption: YES``. Die OTA-Schnittstelle auf
TCP 3232 meldete ``Encryption: required``. Die IP-Adresse wurde per
Laufzeitprotokoll ermittelt; sie kann sich bei DHCP-Zuteilung ändern.
Der Laptop kann weiterhin das 5-GHz-Netz verwenden, sofern beide Geräte
im gegenseitig erreichbaren lokalen Netzwerk liegen. ERR-01 ist nach
dem erfolgreichen Wiederholungstest behoben. Ein Langzeit- und
Montagestandorttest bleibt offen.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/04_esphome/esphome_wireless_api_logs.png
   :alt: Drahtloses Protokoll mit WLAN und Verschlüsselungsstatus
   :width: 90%
   :align: center

   WLAN-Verbindung, Signalstärke, Native API und OTA-Konfiguration (Netzwerkdaten anonymisiert).

Home-Assistant-Integration
^^^^^^^^^^^^^^^^^^^^^^^^^^

In TofuHome fügte ich unter Settings, Devices & services die Integration
ESPHome hinzu. Dazu verwendete ich die ermittelte ESP32-IP-Adresse,
Port 6053 und den bestehenden API-Verschlüsselungsschlüssel. Das Gerät
Smart Window wurde der Area Kitchen zugeordnet. Die Geräteseite bestätigt
Espressif ESP32 und die Firmware 2026.11.3 mit Build-Zeitstempel
13.12.2026, 13:11:09 Uhr (+0100). Da noch keine Sensoren konfiguriert
sind, enthält das Gerät erwartungsgemäss noch keine Entitäten.
Home Assistant kommuniziert direkt mit dem ESP32; der Device Builder
ist für Entwicklung, Updates und Diagnose zuständig.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/04_esphome/homeassistant_esphome_kitchen.png
   :alt: Smart Window der Area Kitchen zugeordnet
   :width: 90%
   :align: center

   Gerätezuordnung bei der Einrichtung der ESPHome-Integration.


.. figure:: ../../../_static/img/sem4/iot/Smart_Window/04_esphome/homeassistant_smart_window_device.png
   :alt: Registriertes Smart-Window-Gerät ohne Entitäten
   :width: 90%
   :align: center

   Erfolgreich registriertes Gerät in Home Assistant (MAC-Adresse anonymisiert).

Verschlüsselte OTA-Updates und separate Stromversorgung
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Ich übertrage die bereits kompilierte Firmware erneut über WLAN,
um die Updatefunktion ohne zusätzliche Funktionsänderungen zu prüfen.
Der Befehl verwendet den vorhandenen Build und die IP-Adresse des
Geräts, nicht die serielle Schnittstelle. Die Adresse ist im folgenden
Beispiel anonymisiert und muss lokal ersetzt werden.

.. code-block:: powershell

   docker compose exec esphome esphome upload /config/smart-window.yaml --device <ESP32-IP>

.. list-table:: OTA-Prüfungen vom 13.12.2026
   :header-rows: 1
   :widths: 50 25 25

   * - Prüfmerkmal
     - Erster Test
     - Wiederholung
   * - OTA-Protokoll
     - Version 2
     - Version 2
   * - Verschlüsselte Verbindung / Handshake
     - Erfolgreich
     - Erfolgreich
   * - Firmwaregrösse (Bytes)
     - 731'904
     - 731'904
   * - Komprimierte Grösse (Bytes, Deflate)
     - 511'452
     - 511'452
   * - Uploadzeit
     - 3.30 s
     - 4.31 s
   * - Gesamte Updatezeit
     - 3.73 s
     - 4.77 s
   * - Übertragungsfortschritt
     - 100 %
     - 100 %
   * - Ergebnis
     - OTA successful
     - OTA successful

Die komprimierte Übertragung reduzierte die Datenmenge um rund 30.1 %.
Die Gesamtdauer ist die vom Tool gemeldete Updatezeit, keine Messung
der vollständigen Wiederanbindung an Home Assistant.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/04_esphome/esphome_ota_update_success.png
   :alt: Erster OTA-Upload mit verschlüsselter Verbindung und Erfolgsmeldung
   :width: 90%
   :align: center

   Erster erfolgreicher verschlüsselter OTA-Upload.


.. figure:: ../../../_static/img/sem4/iot/Smart_Window/04_esphome/esphome_ota_update_repeat.png
   :alt: Erneuter verschlüsselter OTA-Upload mit Erfolgsmeldung
   :width: 90%
   :align: center

   Wiederholung des OTA-Tests; erfolgreiche Übertragung erneut bestätigt.

Anschliessend bestätigte ich den Test der separaten USB-Stromversorgung
als erfolgreich. Die erneute OTA-Übertragung belegt die Netzwerkerreichbarkeit
nach dem ersten Update. Das Foto dokumentiert das angeschlossene USB-Kabel
am Board; das andere Kabelende und das konkrete Netzteil sind nicht sichtbar.
Die unabhängige Versorgung ist deshalb als eigene Bestätigung erfasst,
nicht als vollständig fotografisch belegte Messung. Ein separater Nachweis
der Home-Assistant-Wiederverbindung nach dem letzten Neustart, die
Netzteil-Typenschildprüfung und der Dauerbetrieb unter Sensorlast bleiben offen.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/04_esphome/firebeetle_usb_versorgung.png
   :alt: FireBeetle mit angeschlossenem USB-C-Kabel
   :width: 320px
   :align: center

   FireBeetle im aktuellen Testaufbau ohne angeschlossene Sensoren.

.. list-table:: Inbetriebnahmeprüfungen (ergänzend zu T01–T18)
   :header-rows: 1
   :widths: 32 48 20

   * - Prüfschritt
     - Ist-Ergebnis / Nachweis
     - Status
   * - Firmware-Build und Erstinstallation
     - Build-Ausgabe und ESPHome-Web-Erfolgsmeldung
     - Bestanden
   * - WLAN und Fehlerbehebung ERR-01
     - Connected: YES, Kanal 11, Device Builder Online
     - Bestanden
   * - Native API und Geräteintegration
     - Drahtlose Logs, Noise-Verschlüsselung, Gerät in Kitchen registriert
     - Bestanden
   * - Verschlüsseltes OTA
     - Zwei erfolgreiche Uploads und verschlüsselter Handshake
     - Bestanden
   * - Separate USB-Stromversorgung
     - Eigene Bestätigung; Foto zeigt Board und USB-Kabel
     - Bestätigt
   * - Wiederanbindung nach letztem Neustart / Langzeitbetrieb
     - Noch kein separater HA-Statusnachweis und keine Dauerprüfung
     - Offen

Die Grundinbetriebnahme ist damit für den schrittweisen Hardwareaufbau
geeignet. Der vollständige Test T11 verlangt zusätzlich die korrekte
Nichtverfügbarkeit der Sensorwerte, Störungsmeldung und erneute
Zustandsprüfung. Diese Kriterien sind noch nicht getestet.

Weitere Realisierung und Testnachweise
--------------------------------------

Der Schaltplan, die tatsächliche Pinbelegung, die Sensorintegration,
die Automationen, die eigene Softwareintegration und die Montage werden in den nachfolgenden
Zwischenständen anhand der real ausgeführten Arbeiten ergänzt.
Vor der Verdrahtung prüfe ich die Board-Version, die Anschlussbelegung
des SHT31 und die Kontaktfunktion. Ich verdrahte im spannungslosen
Zustand und schütze die Elektronik vor elektrostatischer Entladung.

Die Testfälle T01–T18 gemäss Konzeptbericht sind noch nicht vollständig
durchgeführt; die Inbetriebnahmeprüfungen liefern einen Teilnachweis
für die Kommunikationsgrundlage von T11. Elektrische Messwerte,
Sensor- und Automationsnachweise stehen weiterhin aus. Die fotografische
Materialkontrolle und die Firmwaretests ersetzen keine Gesamtabnahme.

Vorläufige Einführungsrisiken
-----------------------------

.. list-table:: Offene Punkte vor dem Hardwareaufbau
   :header-rows: 1
   :widths: 35 50 15

   * - Risiko / Unsicherheit
     - Vorgesehene Massnahme
     - Status
   * - Fehlende Hilfsmittel
     - Zubehör erfasst; separater USB-Versorgungstest bestätigt. Abisolierwerkzeug organisieren, Netzteil-Typenschilder und Dauerbetrieb prüfen.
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
     - WLAN, API, manuelle IP-Integration und verschlüsseltes OTA nachgewiesen; DHCP-Adresswechsel, Wiederanbindung, Montageort und Smartphone-Zugriff separat prüfen.
     - Teilweise reduziert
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

Die fotografische Erfassung des Lieferumfangs und die technische
Grundinbetriebnahme des Hauptboards sind abgeschlossen. Die lokale
Docker-Infrastruktur läuft mit fixierten Image-Versionen. Die Firmware
wurde kompiliert, per USB installiert und nach Korrektur der WLAN-SSID
über das 2.4-GHz-Netz erfolgreich angebunden. Die verschlüsselte Native
API, die Geräteintegration in TofuHome (Kitchen) sowie zwei verschlüsselte
OTA-Uploads sind nachgewiesen. Der separate USB-Versorgungstest wurde
als erfolgreich bestätigt; Netzteilmodell und Dauerbetrieb bleiben offen.

Die technische Git-Befehlshistorie vom 12.12.2026 enthält die Commit- und
Push-Befehle für Infrastruktur und Firmwarekonfiguration; die jeweilige
Erfolgsausgabe und der Commit des Schulrepositorys liegen hier nicht vor.
Als Nächstes folgen AP03 (Pinbelegung und Schaltplan) und AP04 (erster
Fensterkontakt). Die elektrischen Detailprüfungen, Sensorik, Automationen,
eigene Softwareintegration und Gesamttests sind weiterhin offen. Eine
Einführung ist noch nicht freigegeben. TofuBox bleibt ein Folgeprojekt.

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

* Eigene PowerShell-Ausgaben zum Deployment mit fixierten Tags, zur Firmware-Kompilierung, zur Dateiprüfung und zum WLAN-Scan vom 13.12.2026.
* Eigene Screenshots der USB-Installation, WLAN-Fehleranalyse, drahtlosen Logs, Home-Assistant-Integration und beiden OTA-Uploads vom 13.12.2026; Foto des FireBeetle mit USB-Kabel. Netzwerk- und Benutzerdaten in neuen Nachweisen teilweise anonymisiert.
