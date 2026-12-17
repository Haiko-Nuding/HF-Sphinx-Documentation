Realisierungsbericht – Smart Window
===================================

.. image:: ../../../_static/img/sem4/iot/Smart_Window/tofu_smart_window_logo.jpg
   :alt: Smart Window – Projektlogo
   :width: 300px
   :align: center

:Autor: Haiko Nuding
:Logo-Design: Caroline Hodel
:Modul: IoT – Semester 04
:Datum: 17.12.2026
:Version: 0.9.0
:Status: AP06/AP06.1 beide Sensorknoten aufgebaut und funktional getestet; AP07 Dashboard mit realen Klimawerten; AP08 und Endmontage offen

Ausgangslage
------------

Wiederkehrende Befehle und Entwicklungsabläufe sind in
:doc:`Entwickler-Workflows <Entwickler_Workflows>` zusammengefasst.
Dieses Kapitel ergänzt die tatsächlichen Realisierungsnachweise.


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
Der erste Fensterkontakt wurde auf dem Breadboard aufgebaut, in ESPHome
integriert und durch einen Magnettest mit wiederholten Zustandswechseln
getestet. Die Anzeige des Sensorzustands und wiederholte Zustandswechsel
in Home Assistant sind ebenfalls nachgewiesen. Der zweite Fensterkontakt wurde ergänzt und beide Kontakte wurden am Tischaufbau funktional geprüft. Die spätere Migration
auf einen Ubuntu Server und die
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
     - Status am 17.12.2026
   * - 12.12.2026
     - AP01: Wareneingang und fotografisches Hardwareinventar
     - Fotos vollständig; Detailprüfungen offen
   * - 12.–13.12.2026
     - AP02–AP04: Arbeitsumgebung, Schaltplan, erster Fensterkontakt
     - AP02.1: Zubehör erfasst; AP02.2: Docker-Deployment und USB-Erkennung bestätigt; AP02.3: Home Assistant eingerichtet; AP02.4: Firmware, WLAN, API und OTA bestätigt; separater Versorgungstest gemeldet; AP03: erster Schaltkreis aufgebaut; AP04: Firmware, Magnettest in ESPHome und Home-Assistant-Sensortest erfolgreich; funktional abgeschlossen
   * - 13.–14.12.2026
     - AP05: Zweiter Fensterkontakt
     - 13.12.2026: aufgebaut, validiert, kompiliert, per OTA installiert und in ESPHome sowie Home Assistant funktional getestet
   * - 15.12.2026
     - AP05.1: Architekturwechsel zu zwei ESP32
     - Beide Knoten einzeln getestet; Pinbelegung vereinheitlicht; gemeinsamer Betrieb am 16.12. bestätigt
   * - 15.–16.12.2026
     - AP06: Zwei SHT31, ESPHome
     - Firmware installiert; beide SHT31 am 16.12. funktional in Betrieb genommen; Startscan-Protokolle fehlen.
   * - 16.12.2026
     - AP06.1: Mechanische und elektrische Realisierung auf Streifenrasterplatinen
     - Zwei gleichartige Baugruppen gefertigt und getestet; Gehäuse und Endmontage offen
   * - Ab 15.12.2026
     - AP08: Schnittstellenprototyp und Wahl des Zustellkanals
     - Offen; nach Firmwarebereitstellung als Nächstes
   * - Ab 15.12.2026
     - AP07: Home Assistant, Dashboard und Automationen
     - Dashboard mit Digital Twin, Fensterzuständen und realen Klimawerten beider Knoten; Automationen und Benachrichtigungen offen
   * - 15.–16.12.2026
     - AP07.1: Digital Twin (Floorplan 3D)
     - Kartenexport, Modell v0.5 und Import bestätigt; sechs Sensorzuordnungen sichtbar; Living-Room-Livetest erfolgreich (Eigenbestätigung), weiterer Test offen
   * - Ab 15.12.2026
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
Die Erststarts wurden während der Einrichtung kontrolliert.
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

AP03 – Hardwaregrundlagen und vorbereitende Verdrahtung
-------------------------------------------------------

Am 13.12.2026 begann ich mit der Vorbereitung des ersten Fensterkontakts.
Der FireBeetle besitzt bereits Buchsenleisten und wird neben dem Breadboard
platziert. Für die Verbindung bereitete ich drei Male-to-Male-Jumperkabel
in Rot, Schwarz und Gelb vor. Die Verdrahtung erfolgt ohne USB- oder
Batterieversorgung.

Nummerierter Pinplan
^^^^^^^^^^^^^^^^^^^^

Zur eindeutigen Identifikation nummeriere ich die Buchsenleisten in
Draufsicht (USB-C oben, Antenne unten) von oben nach unten: links L1–L18,
rechts R1–R14. Diese projektspezifischen Positionsnummern sind keine
GPIO-Nummern. Die Zuordnung wurde mit dem offiziellen DFRobot-Pinout
abgeglichen. Die rechte Leiste beginnt auf Höhe von L5.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/02_hardwareaufbau/firebeetle_pinplan_nummeriert.png
   :alt: Nummerierter FireBeetle-Pinplan mit R2, R3 und L16
   :width: 90%
   :align: center

   Eigene schematische Darstellung nach dem offiziellen DFRobot-Pinout.

.. list-table:: Vorgesehene Anschlüsse für den ersten Fensterkontakt
   :header-rows: 1
   :widths: 20 20 25 35

   * - Farbe
     - Steckplatz
     - Platinenanschluss
     - Ziel
   * - Rot
     - R2
     - 3V3
     - Linke Plus-Schiene des Breadboards
   * - Schwarz
     - R3
     - GND
     - Linke Minus-Schiene des Breadboards
   * - Gelb
     - L16
     - GPIO25 / D2
     - Signalknoten a10 des ersten Fensterkontakts

Der 10-kOhm-Pull-up-Widerstand verbindet 3V3 mit dem Signalknoten;
der Fensterkontakt verbindet den Signalknoten bei geschlossenem Kontakt
mit GND. Die Kontaktfunktion wird im nachfolgenden AP04 praktisch geprüft.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/02_hardwareaufbau/hw07_10k_pullup_identifikation.png
   :alt: Widerstandsbündel mit der Beschriftung 10K
   :width: 320px
   :align: center

   Identifikation anhand der Bündelbeschriftung 10K und eigener Farbcodekontrolle.

Der Widerstandswert ist anhand der Beschriftung und der eigenen
Farbcodekontrolle identifiziert; eine unabhängige Messung fehlt.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/02_hardwareaufbau/firebeetle_jumper_vorbereitung.png
   :alt: FireBeetle mit drei eingesteckten Jumperkabeln ohne USB-Kabel
   :width: 320px
   :align: center

   Vorbereitende Verdrahtung mit drei Jumperkabeln; die Steckpositionen
   sind durch die Perspektive und die Stecker nicht abschliessend überprüfbar.

Der Fotobeleg zeigt den vorbereitenden Aufbau. Die Buchsen am FireBeetle
sind teilweise verdeckt. Die folgenden Fotos dokumentieren die
Breadboard-Seite; eine unabhängige elektrische Messung liegt nicht vor.

Lötfreier Aufbau des ersten Fensterkontakts
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Die Stromschienen meines MB-102 sind von links nach rechts mit Minus
und Plus beschriftet. Ich verwende die linke Schienengruppe. Die fünf
Kontakte a10 bis e10 bilden den gemeinsamen Signalknoten. Der Aufbau
wurde ohne Stromversorgung durchgeführt. Ich setzte den 10-kOhm-Widerstand
mit vorsichtig gebogenen, ungekürzten Anschlussdrähten ein und verband
beide bereits abisolierten Reedkontaktleitungen direkt mit dem Breadboard.
Für diesen Tischaufbau waren weder Löten noch WAGO-Klemmen erforderlich.

.. list-table:: Steckplan des ersten Fensterkontakts (Soll-Belegung)
   :header-rows: 1
   :widths: 36 32 32

   * - Verbindung
     - Ausgangspunkt
     - Ziel
   * - Rot (M–M)
     - 3V3 / R2
     - Linke Plus-Schiene
   * - Schwarz (M–M)
     - GND / R3
     - Linke Minus-Schiene
   * - Gelb (M–M)
     - GPIO25 / D2 / L16
     - a10
   * - Pull-up, 10 kΩ
     - Linke Plus-Schiene
     - b10
   * - Reedkontakt, kürzere Leitung
     - c10
     - Reedkontakt
   * - Reedkontakt, längere Leitung
     - Reedkontakt
     - Linke Minus-Schiene

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/02_hardwareaufbau/breadboard_window_contact_1.png
   :alt: Breadboard mit Widerstand und angeschlossenem Reedkontakt
   :width: 85%
   :align: center

   Erster vollständiger Sensoraufbau auf dem Breadboard.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/02_hardwareaufbau/window_contact_1_schaltplan.png
   :alt: Schaltplan mit 3.3 V, 10 kOhm Pull-up, GPIO25 und Reedkontakt nach GND
   :width: 85%
   :align: center

   Elektrischer Soll-Schaltplan, eigene Darstellung.

Bei entferntem Magneten zieht der Widerstand den Eingang auf HIGH.
Bei geschlossenem Reedkontakt wird der Eingang auf GND gezogen (LOW).
Die Zuordnung entspricht dem geplanten Fensterzustand offen bzw.
geschlossen. Die Spannungswerte sind Sollwerte, keine Messwerte.

AP04 – Erster Fensterkontakt: Firmware und Funktionstest
--------------------------------------------------------

ESPHome-Konfiguration und Validierung
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Am 13.12.2026 erweiterte ich die bestehende YAML-Konfiguration um den
GPIO-Binärsensor. Der externe Pull-up erlaubt den Eingangsmodus ohne
internen Pull-up. Eine Entprellung von 50 ms filtert kurze Kontaktwechsel.
Die API- und OTA-Verschlüsselung sowie die WLAN-Secrets bleiben unverändert.

.. code-block:: yaml
   :caption: Ergänzung in esphome/smart-window.yaml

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

.. code-block:: powershell

   Copy-Item esphome/smart-window.yaml data/esphome/smart-window.yaml -Force
   docker compose exec esphome esphome config /config/smart-window.yaml
   docker compose exec esphome esphome compile /config/smart-window.yaml

Die Validierung meldete ``INFO Configuration is valid!``. GPIO25 wurde
als Eingang ohne internen Pull-up und ohne Signalumkehr aufgelöst.
Die Kompilierung endete mit ``INFO Successfully compiled program.``.

.. list-table:: Speicherbedarf im Vergleich zur Grundfirmware
   :header-rows: 1
   :widths: 34 24 24 18

   * - Ressource
     - Grundfirmware
     - Fensterkontakt 1
     - Differenz
   * - RAM (Bytes)
     - 43'916 (24.3 %)
     - 44'020 (24.4 %)
     - +104
   * - Flash App-Partition (Bytes)
     - 731'783 (39.9 %)
     - 744'311 (40.6 %)
     - +12'528

Die Kapazitäten betragen laut Build 180'736 Bytes RAM und 1'835'008 Bytes
App-Partition. Die Angaben beziehen sich auf den Build, nicht auf den
dynamischen Speicherverbrauch. Der Build-Zeitstempel lautet
13.12.2026, 14:40:29 +0100 (Konfigurationshash 0x763ddc32).

Verschlüsseltes OTA-Update
~~~~~~~~~~~~~~~~~~~~~~~~~~

Nach der Sichtkontrolle und Wiederinbetriebnahme übertrug ich die neue
Firmware drahtlos. Der Upload erreichte 100 % und bestätigte den
verschlüsselten Verbindungsaufbau sowie die erfolgreiche Installation.
Die Firmware umfasste 744'432 Bytes, komprimiert 518'783 Bytes; die
Übertragung dauerte 4.27 s, das gesamte Update 4.74 s.

.. code-block:: powershell

   docker compose exec esphome esphome upload /config/smart-window.yaml --device <ESP32-IP>

Praktischer Magnettest (13.12.2026)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Ich betätigte den Fensterkontakt mit dem zugehörigen Magneten wiederholt
und beobachtete die drahtlosen ESPHome-Laufzeitprotokolle. Die erwarteten
Zustandswechsel wurden erkannt. Im eigenen 14 Sekunden langen Video sind
mehrere aufeinanderfolgende OFF- und ON-Meldungen des Sensors sichtbar.
Der Funktionstest des ersten Kontakts in ESPHome war erfolgreich.

.. code-block:: powershell

   docker compose exec esphome esphome logs /config/smart-window.yaml --device <ESP32-IP>

.. code-block:: text
   :caption: Sichtbare Zustandsfolge im Videonachweis (ohne Log-Präfixe)

   'Window Contact 1': >> OFF
   'Window Contact 1': >> ON
   'Window Contact 1': >> OFF
   'Window Contact 1': >> ON
   'Window Contact 1': >> OFF
   'Window Contact 1': >> ON


Home-Assistant-Funktionstest (13.12.2026)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Nach dem erfolgreichen Magnettest öffnete ich in Home Assistant unter
Settings, Devices & services, ESPHome die Geräteseite Smart Window.
Die neue Sensorentität Window Contact 1 wurde automatisch angezeigt.
Das Gerät ist weiterhin der Area Kitchen zugeordnet. Die angezeigte
Firmware 2026.11.3 mit Build-Zeitstempel 13.12.2026, 14:40:29 +0100
entspricht der zuvor kompilierten und per OTA installierten Sensorfirmware.

Ich betätigte den Fensterkontakt erneut mit dem Magneten. Home Assistant
zeigte die Zustände Closed (Magnet am Kontakt) und Open (Magnet entfernt)
wie erwartet an. Das Aktivitätsprotokoll dokumentiert sechs aufeinanderfolgende
Zustandsmeldungen. Zum Zeitpunkt des Screenshots lautet der Sensorzustand Open.

.. list-table:: Beobachtete Zustandsmeldungen in Home Assistant
   :header-rows: 1
   :widths: 40 30 30

   * - Uhrzeit (lokal)
     - Anzeige
     - Bedeutung
   * - 14:57:26
     - Closed
     - Geschlossen
   * - 14:57:28
     - Open
     - Offen
   * - 14:57:33
     - Closed
     - Geschlossen
   * - 14:57:35
     - Open
     - Offen
   * - 14:57:37
     - Closed
     - Geschlossen
   * - 14:57:38
     - Open
     - Offen

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/04_esphome/homeassistant_window_contact_1_test.png
   :alt: Smart Window in Kitchen mit Sensor Window Contact 1 und wiederholten Open- und Closed-Einträgen
   :width: 95%
   :align: center

   Erfolgreicher Home-Assistant-Funktionstest des ersten Fensterkontakts
   mit Aktivitätsprotokoll (MAC-Adresse und lokaler Benutzername anonymisiert).

Damit ist die durchgängige Funktion vom Reedkontakt über GPIO25, ESPHome
und die Native API bis zur Zustandsanzeige in Home Assistant bestätigt.
Auch die Erreichbarkeit nach dem dritten OTA-Update ist nachgewiesen.
Die Zeitstempel dienen als Nachweis der Zustandsfolge, nicht als Messung
der Übertragungslatenz. Der Test erfolgte am Tischaufbau und ersetzt
weder den Langzeittest noch die Abnahmetests am endgültigen Montageort.
AP04 ist funktional abgeschlossen.

.. list-table:: Teilprüfungen des ersten Fensterkontakts
   :header-rows: 1
   :widths: 37 43 20

   * - Prüfung
     - Ist-Ergebnis
     - Status
   * - YAML und Build
     - Validierung und Kompilierung erfolgreich
     - Bestanden
   * - Verschlüsseltes OTA
     - 100 %, OTA successful
     - Bestanden
   * - Wiederholter Magnettest in ESPHome
     - Wechsel OFF / ON in Videonachweis, eigene Erfolgsbestätigung
     - Bestanden
   * - Home-Assistant-Entität und Zustandsanzeige
     - Sensor sichtbar; sechs wechselnde Closed- und Open-Meldungen im Aktivitätsprotokoll
     - Bestanden
   * - T01 / T02 gemäss Konzept
     - Erster Kontakt am Tisch als Teilnachweis; zweiter Kontakt, endgültige Kabellänge und Stabilität fehlen
     - Teilnachweis

Die Zustandsanzeige in Home Assistant ist nachgewiesen. Die tatsächliche
Latenz, elektrische Pegel und Dauerstabilität wurden noch nicht separat
gemessen. Der erste Kontakt ist für die weiteren Tests bereit;
die vollständigen Abnahmetests T01 und T02 bleiben offen.

AP05 – Zweiter Fensterkontakt: Aufbau und Funktionstest
-------------------------------------------------------

Erweiterung des lötfreien Aufbaus (13.12.2026)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Ich ergänzte den bereits funktionierenden ersten Fensterkontakt um einen
zweiten Reedkontakt, einen weiteren 10-kOhm-Widerstand aus demselben
Bündel und ein oranges Male-to-Male-Jumperkabel. Die vorhandene
Verdrahtung blieb unverändert. Für den Umbau ist die USB-Versorgung
zu trennen; vor dem Einschalten ist eine Sichtkontrolle erforderlich.
Die Kontakte teilen sich 3V3 und GND, besitzen jedoch jeweils einen
separaten Signalknoten und einen eigenen externen Pull-up. Die
Versorgungslöcher der neuen Komponenten müssen mit den bereits
versorgten Schienen elektrisch verbunden sein. Die exakten freien
Versorgungslöcher sind in den Fotos nicht zweifelsfrei erkennbar.

.. list-table:: Erweiterter Steckplan (Soll-Belegung)
   :header-rows: 1
   :widths: 34 33 33

   * - Verbindung
     - Kontakt 1 (bestehend)
     - Kontakt 2 (neu)
   * - Signal-Jumper
     - Gelb: L16 / GPIO25 / D2 → a10
     - Orange: L15 / GPIO26 / D3 → a20
   * - Pull-up (je 10 kΩ)
     - Plus-Schiene → b10
     - Plus-Schiene → b20
   * - Kürzere Reedkontaktleitung
     - c10
     - c20
   * - Längere Reedkontaktleitung
     - Minus-Schiene
     - Minus-Schiene

Die beiden Reedkontaktleitungen sind nicht polarisiert. Die Zuordnung
nach Länge dient nur der Übersicht. Rot (R2 / 3V3) und Schwarz (R3 / GND)
bleiben auf der linken Plus- bzw. Minus-Schiene. Die Reihen 10 und 20
bleiben voneinander getrennt. Ein früherer Entwurf mit Pull-down und
vertauschter Schienenanordnung wurde verworfen; massgeblich ist der
folgende Pull-up-Sollplan mit Reedkontakt nach GND.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/02_hardwareaufbau/two_window_contacts_schaltplan.png
   :alt: Zwei unabhängige GPIO-Eingänge mit je 10 kOhm nach 3V3 und Reedkontakt nach GND
   :width: 95%
   :align: center

   Elektrischer Soll-Schaltplan beider Fensterkontakte, eigene Darstellung.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/02_hardwareaufbau/two_window_contacts_steckplan.png
   :alt: Steckplan mit Signalknoten a10 bis c10 und a20 bis c20 sowie gemeinsamer Versorgung
   :width: 95%
   :align: center

   Korrigierter schematischer Steckplan. Positionen der Versorgungslöcher
   sind beispielhaft; der erste Kontakt bleibt unverändert.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/02_hardwareaufbau/breadboard_two_window_contacts.png
   :alt: Tatsächlicher FireBeetle-Aufbau mit gelbem und orangem Jumper, zwei Widerständen und Reedkontakten
   :width: 420px
   :align: center

   Eigene Aufnahme des erweiterten Tischaufbaus. Das USB-Kabel ist
   auf dieser Aufnahme bereits angeschlossen. Einzelne Stecklöcher
   sind teilweise verdeckt; eine elektrische Messung wurde nicht durchgeführt.

Firmware, Validierung und Kompilierung
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Ich ergänzte den zweiten Sensor innerhalb des bestehenden Abschnitts
``binary_sensor`` in ``esphome/smart-window.yaml``. Der erste Sensor
und die verschlüsselte API-/OTA-Konfiguration blieben unverändert.

.. code-block:: yaml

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

     - platform: gpio
       name: "Window Contact 2"
       id: window_contact_2
       device_class: window
       pin:
         number: GPIO26
         mode: INPUT
         inverted: false
       filters:
         - delayed_on_off: 50ms

.. code-block:: powershell

   Copy-Item esphome/smart-window.yaml data/esphome/smart-window.yaml -Force
   docker compose exec esphome esphome config /config/smart-window.yaml
   docker compose exec esphome esphome compile /config/smart-window.yaml

Die Validierung bestätigte GPIO25 und GPIO26 als Eingänge ohne interne
Pull-ups und ohne Invertierung, jeweils mit 50 ms Entprellung.
Die Ausgaben ``INFO Configuration is valid!`` und
``INFO Successfully compiled program.`` belegen den erfolgreichen Build.

.. list-table:: Speichervergleich der drei Firmwarestände
   :header-rows: 1
   :widths: 34 33 33

   * - Firmwarestand
     - RAM (180'736 Bytes)
     - Flash-App-Partition (1'835'008 Bytes)
   * - Grundfirmware
     - 43'916 (24.3 %)
     - 731'783 (39.9 %)
   * - Ein Fensterkontakt
     - 44'020 (24.4 %)
     - 744'311 (40.6 %)
   * - Zwei Fensterkontakte
     - 44'124 (24.4 %)
     - 744'519 (40.6 %)
   * - Zunahme gegenüber einem Kontakt
     - 104 Bytes
     - 208 Bytes

Build-Zeitstempel: 13.12.2026, 15:54:58 +0100; Konfigurationshash
``0x8b32e76f``. Die Werte sind Build-Statistiken, keine Laufzeitmessungen.

Viertes verschlüsseltes OTA-Update
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Nach erneuter Stromversorgung übertrug ich die Firmware über WLAN.
Der Upload meldete eine verschlüsselte Verbindung, 100 % Fortschritt
und die erfolgreiche Installation. Die IP-Adresse wird nicht publiziert.

.. code-block:: powershell

   docker compose exec esphome esphome upload /config/smart-window.yaml --device <ESP32-IP>

.. list-table:: OTA-Testergebnis (13.12.2026)
   :header-rows: 1
   :widths: 55 45

   * - Merkmal
     - Ist-Ergebnis
   * - Firmwaredatei
     - 744'640 Bytes
   * - Komprimierte Übertragung (Deflate)
     - 518'861 Bytes
   * - Übertragungsdauer
     - 4.41 s
   * - Gesamtdauer (Tool-Ausgabe)
     - 4.87 s
   * - Verschlüsselung / Protokoll
     - Verschlüsselt / OTA 2
   * - Ergebnis
     - 100 %, OTA successful

Praktischer Magnettest und Home Assistant
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Ich öffnete die drahtlosen ESPHome-Protokolle und betätigte beide
Magnete. Die Meldungen belegen wiederholte Zustandswechsel beider
Sensoren. In der gezeigten Sequenz meldete Kontakt 1 vier Wechsel,
Kontakt 2 fünf Wechsel und anschliessend Kontakt 1 weitere vier
Wechsel. Während der jeweiligen Betätigung wird kein Wechsel des
anderen Sensors protokolliert. Die API meldet Noise-Verschlüsselung
und die erfolgreiche Verbindung von Home Assistant 2026.12.2.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/04_esphome/esphome_two_window_contacts_test.png
   :alt: Wiederholte ON- und OFF-Meldungen beider Fensterkontakte und Home-Assistant-Verbindung
   :width: 95%
   :align: center

   Drahtloser Funktionstest beider Reedkontakte (lokale IP-Adressen anonymisiert).

Anschliessend kontrollierte ich die Geräteseite Smart Window in Home
Assistant. Beide Sensorentitäten sind vorhanden; die Area Kitchen und
der Firmware-Build-Zeitstempel stimmen mit der bisherigen Einrichtung
überein. Zum Zeitpunkt des Screenshots ist Kontakt 1 Closed und Kontakt
2 Open. Im Aktivitätsprotokoll sind um 16:03:03 beide Kontakte mit Open
verzeichnet; um 16:03:42 ist Kontakt 1 Closed. Die frühere Unavailable-
Meldung von Kontakt 1 um 15:35:22 dokumentiert eine Unterbrechung;
ihre genaue Ursache ist anhand des Screenshots allein nicht nachweisbar.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/04_esphome/homeassistant_two_window_contacts_test.png
   :alt: Smart Window mit zwei separaten Sensoren, Kontakt 1 Closed und Kontakt 2 Open
   :width: 95%
   :align: center

   Home-Assistant-Funktionstest, Ausschnitt der Geräteseite;
   MAC-Adresse anonymisiert, Benutzername nicht im Ausschnitt enthalten.

.. list-table:: Teilprüfungen AP05
   :header-rows: 1
   :widths: 36 44 20

   * - Prüfung
     - Ist-Ergebnis
     - Status
   * - Validierung und Build
     - Beide GPIO-Eingänge konfiguriert, Build erfolgreich
     - Bestanden
   * - Verschlüsseltes OTA
     - Upload erfolgreich, beide Sensoren nach Neustart erreichbar
     - Bestanden
   * - Magnettest in ESPHome
     - Wiederholte separate ON-/OFF-Meldungen beider Kontakte
     - Bestanden
   * - Home-Assistant-Funktionstest
     - Beide Sensoren sichtbar, unterschiedliche Zustände und Aktivität nachgewiesen
     - Bestanden
   * - T01 / T02 (Konzept)
     - Tischaufbau beider Kontakte nachgewiesen; alle vier Kombinationen in Home Assistant, Reaktionszeit, Kippstellung, endgültige Kabellänge und Dauerstabilität noch nicht vollständig belegt
     - Teilnachweis
   * - T11 (Konzept)
     - Unterbrechung und erneute Erreichbarkeit sichtbar; Störungsmeldung und gezielter Abnahmetest fehlen
     - Teilnachweis

AP05 ist funktional abgeschlossen. Die formellen Abnahmetests bleiben
bis zur vollständigen Durchführung offen.

AP05.1 – Architekturwechsel zu zwei Sensorknoten (15.12.2026)
------------------------------------------------------------

Die beiden Kontakte funktionierten im bisherigen Tischaufbau an einem
ESP32. Aufgrund der getrennten Fensterpositionen und der kurzen Leitungen
wechsle ich nun auf die im Konzept vorgesehene Variante B. Jeder FireBeetle
erhält einen eigenen Reedkontakt und später einen eigenen SHT31. Die
bisherigen Tests bleiben als historische Entwicklungsnachweise erhalten.
Die zwei Netzteile und zwei ESP32 sind vorhanden; ein zweites Breadboard
oder eine gleichwertige lötfreie Anschlusslösung sowie ein zweites
geeignetes USB-Kabel sind für den getrennten Dauerbetrieb zu prüfen.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/04_esphome/ap05_1_architektur_gpio25.png
   :alt: Zwei unabhängige ESP32 mit je einem Fensterkontakt und geplantem SHT31
   :width: 95%
   :align: center

   Aktualisierte Zielarchitektur nach der Fehlerbehebung; beide SHT31 noch geplant.

Umstellung von Smart Window 01
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Ich startete die bestehende Docker-Umgebung mit unveränderten Image-Tags
und bestätigte einen sauberen Git-Arbeitsbaum. Der Commit und Push von
v0.7 wurden am 13.12.2026 bestätigt. Den zweiten Kontakt entfernte ich
vom ersten Board; der erste Kontakt mit externem 10-kOhm-Pull-up an GPIO25
bleibt erhalten. Die YAML-Datei und der Hostname wurden auf
``smart-window-01`` umbenannt, der Anzeigename auf Smart Window 01.
Der bisherige Schlüsselwert bleibt erhalten; nur sein Secret-Name
lautet jetzt ``api_encryption_key_01``. Die Validierung war erfolgreich.

.. code-block:: powershell

   git mv esphome/smart-window.yaml esphome/smart-window-01.yaml
   Copy-Item esphome/smart-window-01.yaml data/esphome/smart-window-01.yaml -Force
   Copy-Item esphome/secrets.yaml data/esphome/secrets.yaml -Force
   docker compose exec esphome esphome config /config/smart-window-01.yaml
   docker compose exec esphome esphome compile /config/smart-window-01.yaml
   docker compose exec esphome esphome upload /config/smart-window-01.yaml --device <bisherige-IP>

Die bisherige Laufzeit-YAML wurde für die neue Konfiguration umbenannt;
Validierung und Build liefen unter dem neuen Pfad. Der Build vom
15.12.2026, 19:58:49 +0100 meldete 44'020 von 180'736 Bytes RAM (24.4 %)
und 744'327 von 1'835'008 Bytes Flash (40.6 %). Der fünfte verschlüsselte
OTA-Upload war erfolgreich: 744'448 Bytes Firmware, 518'780 Bytes
komprimiert, 4.29 s Übertragung und 4.76 s Gesamtdauer, 100 %, OTA 2.
In Home Assistant ist Smart Window 01 in Kitchen mit genau einem Sensor
sichtbar. Das Aktivitätsprotokoll zeigt wiederholte Open-/Closed-Wechsel
am 15.12.2026 um 20:14:14–20:14:16. Der alte zweite Sensor ist in der
Geräteansicht nicht mehr vorhanden; die Integration trägt noch den alten
Titel Smart Window. Ein direkter mDNS-Laufzeitnachweis steht aus.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/04_esphome/homeassistant_smart_window_01_test.png
   :alt: Smart Window 01 mit einem Fensterkontakt und wiederholten Zustandswechseln
   :width: 95%
   :align: center

   Home-Assistant-Test nach der Umstellung; MAC-Adresse anonymisiert, Benutzername ausgeschnitten.

Smart Window 02 – Schlüsselgenerierung vorbereiten
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Für ``smart-window-02.yaml`` sind der Hostname ``smart-window-02``,
der Anzeigename Smart Window 02, zunächst GPIO26 (Window Contact 2) und ein
individueller API-/OTA-Schlüssel vorgesehen. Der erste Versuch, den
Schlüssel zu erzeugen, scheiterte: Die Befehle wurden in umgekehrter
Reihenfolge ausgeführt und PowerShell befand sich im Benutzerverzeichnis
statt im Repository. Es wurde laut Fehlerausgabe kein neuer Schlüssel
in die Datei geschrieben. Zur Korrektur wechsle ich zunächst in das
Projektverzeichnis und prüfe die Existenz der privaten Secrets-Datei.

.. code-block:: powershell

   Set-Location "$HOME\Desktop\smart-window"
   Test-Path esphome/secrets.yaml

Bei ``True`` führe ich folgenden Block vollständig in der angegebenen
Reihenfolge aus. Er erzeugt 32 kryptografisch zufällige Bytes und kodiert
sie als Base64. Ein vorhandener Eintrag wird nicht überschrieben oder
verdoppelt; ein vorhandener Wert muss gegebenenfalls separat geprüft werden.
Der tatsächliche Schlüssel wird weder ausgegeben noch dokumentiert.

.. code-block:: powershell

   & {
       $path = "esphome/secrets.yaml"

       if (-not (Test-Path -LiteralPath $path -PathType Leaf)) {
           throw "Secrets file not found."
       }

       if (Select-String -LiteralPath $path -Pattern '^\s*api_encryption_key_02\s*:' -Quiet) {
           Write-Host "Key 02 already exists. No changes made."
           return
       }

       $rng = [System.Security.Cryptography.RandomNumberGenerator]::Create()

       try {
           $bytes = New-Object byte[] 32
           $rng.GetBytes($bytes)
           $key = [Convert]::ToBase64String($bytes)

           Add-Content -LiteralPath $path -Value "`napi_encryption_key_02: `"$key`"" -ErrorAction Stop

           Write-Host "API encryption key 02 successfully created." -ForegroundColor Green
       }
       finally {
           $rng.Dispose()
       }
   }

Die erwartete Erfolgsmeldung lautet ``API encryption key 02 successfully created.``
Eine separate Ausgabe des Generators liegt nicht vor. Die anschliessende
Validierung der Konfiguration mit der neuen Secret-Referenz war erfolgreich.
Damit ist die Auflösung der Referenz belegt, nicht die unabhängige
Überprüfung des Schlüsselwerts. Die privaten Secrets bleiben ausgeschlossen;
der Platzhalter in ``secrets.example.yaml`` ist vor dem Commit zu kontrollieren.

Smart Window 02 – Erstinstallation und Integration
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Nach der Synchronisierung wurde die zweite Konfiguration validiert und
kompiliert. Der Build vom 15.12.2026, 20:30:48 +0100 meldete 44'020 Bytes
RAM (24.4 %) und 744'327 Bytes Flash (40.6 %). Die Factory-Datei wurde
über ESPHome Web per USB installiert; die erfolgreiche Installation
wurde bestätigt. Beide Boards waren danach gleichzeitig online. Smart
Window 02 wurde als separates Gerät mit einer Entität in Home Assistant
integriert (Living Room; Smart Window 01: Kitchen).

.. code-block:: powershell

   Copy-Item esphome/smart-window-02.yaml data/esphome/smart-window-02.yaml -Force
   Copy-Item esphome/secrets.yaml data/esphome/secrets.yaml -Force
   docker compose exec esphome esphome config /config/smart-window-02.yaml
   docker compose exec esphome esphome compile /config/smart-window-02.yaml
   docker compose exec esphome esphome logs /config/smart-window-02.yaml --device smart-window-02.local

Die Factory-Datei befand sich unter
``data/esphome/.esphome/build/smart-window-02/build/firmware.factory.bin``.
Die drahtlose Laufzeitprüfung bestätigte den Hostnamen, die mDNS-Auflösung,
den API-Handshake, Noise-Verschlüsselung und OTA 2 mit erforderlicher
Verschlüsselung. Das Board war im WLAN auf Kanal 11 verbunden.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/04_esphome/ap05_1_both_nodes_online.png
   :alt: Zwei Online-Geräte in ESPHome
   :width: 95%
   :align: center

   Beide eigenständigen ESPHome-Geräte gleichzeitig online.

Fehlerdiagnose ERR-02 – Fensterkontakt 2 ohne Zustandswechsel
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Der Fensterkontakt zeigte trotz erfolgreicher Kommunikation dauerhaft
Closed, auch zeitweise ohne angeschlossenen Sensor. Der erste Verdacht
betraf die Verdrahtung. Da nur ein MB-102 vorhanden war, verwendete ich
es nacheinander an beiden Boards. Ich prüfte die Steckpositionen, baute
versuchsweise ohne Versorgungsschienen auf und korrigierte die Lage des
10-kOhm-Widerstands. Die bekannte funktionierende Breadboard-Schaltung
und die Jumperkabel des ersten Boards wurden danach am zweiten Board
getestet. Der Fehler blieb bestehen.

Die beiden Quell-YAML-Dateien und die bereitgestellte Laufzeitdatei für
Knoten 02 wurden verglichen. Die sechs erwarteten Unterschiede betrafen
Gerätenamen, Schlüsselreferenz, Sensorname, Sensor-ID und GPIO. Die
Laufzeitlogs bestätigten GPIO26, Interrupt-Modus ANY_EDGE und die richtige
Firmware. Beide Sensoren verwendeten INPUT, inverted: false und eine
Entprellung von 50 ms. Ohne externen Pull-up ist der Eingang in diesem
Modus undefiniert. Der Zustand ohne Sensor allein war daher kein
Defektnachweis. Interner Pull-up und Polling wurden als Diagnoseoptionen
vorgeschlagen, jedoch nicht als ausgeführte Tests bestätigt.

Lösung und Architekturentscheid: identische GPIO-Belegung
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Da die beiden Knoten nicht mehr denselben ESP32 nutzen, entfällt die
Notwendigkeit verschiedener Eingänge. Ich änderte bei Smart Window 02
GPIO26 auf GPIO25/D2 und verwendete die gleiche Pinbelegung wie bei
Smart Window 01. Die restliche Sensorkonfiguration blieb unverändert.
Der externe 10-kOhm-Pull-up verbindet das Signal mit 3V3; der Reedkontakt
schaltet das Signal nach GND. Für beide Knoten gilt damit:

.. code-block:: yaml

   pin:
     number: GPIO25
     mode: INPUT
     inverted: false
   filters:
     - delayed_on_off: 50ms

Die Änderung wurde im Quellverzeichnis vorgenommen. Die vorgesehenen
Befehle zur Bereitstellung und kombinierten Aktualisierung lauten:

.. code-block:: powershell

   Copy-Item esphome/smart-window-02.yaml data/esphome/smart-window-02.yaml -Force
   docker compose exec esphome esphome run /config/smart-window-02.yaml --device smart-window-02.local

Der neue Firmware-Build ist durch die Geräteansicht nachgewiesen
(21:38:24 +0100). Das vollständige Übertragungsprotokoll des Updates
liegt nicht vor; Upload-Dauer und Übertragungsdetails werden nicht
als Messwerte übernommen. Die Live-Konsole vom 15.12.2026 zeigt sieben
abwechselnde ON-/OFF-Meldungen zwischen 21:40:26.415 und 21:40:28.316.
Home Assistant zeigt die passenden Open-/Closed-Wechsel und zuletzt Open.
Der Einzeltest ist bestanden. Die Änderung löste das beobachtete Problem;
ob GPIO26 selbst defekt war oder ein Anschluss-/Kontaktproblem bestand,
wurde nicht separat elektrisch nachgewiesen.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/04_esphome/ap05_1_gpio25_ha.png
   :alt: Smart Window 02 mit Open-Closed-Aktivität
   :width: 95%
   :align: center

   Home Assistant: neuer Firmware-Build und erfolgreiche Zustandswechsel; MAC-Adresse abgedeckt.

Fotografischer Nachweis beider FireBeetle
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Am 15.12.2026 dokumentierte ich beide vorhandenen FireBeetle ESP32-E
zusammen mit dem MB-102-Breadboard. Die Aufnahme entstand nach dem
bestätigten Funktionstest von Smart Window 02 mit GPIO25/D2. Sie zeigt
beide Boards, ein Breadboard, die Steckleitungen und einen USB-Anschluss.
Für die Einzeltests wurde der funktionierende Schaltkreis jeweils nur an
einem Board verwendet. Die Aufnahme belegt den vorhandenen Hardwarebestand,
nicht den gleichzeitigen Sensorbetrieb oder eine endgültige Montage.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/02_hardwareaufbau/ap05_1_beide_firebeetle_20261215.jpg
   :alt: Zwei FireBeetle ESP32-E neben einem MB-102-Breadboard
   :width: 95%
   :align: center

   Beide FireBeetle im provisorischen Tischaufbau am 15.12.2026, ca. 21:44 Uhr.
   Für den getrennten Dauerbetrieb fehlt noch ein zweiter Anschlussaufbau.

Der Wechsel auf ein symmetrisches Design reduziert die Anzahl unterschiedlicher
Verdrahtungen und erleichtert den Aufbau eines weiteren Knotens. GPIO21
und GPIO22 bleiben auf beiden Boards für die geplante SHT31-Anbindung
reserviert. Eine separate Stromversorgung von Knoten 02, der gleichzeitige
Funktionstest beider vollständigen Sensorknoten und die elektrische
Detailprüfung bleiben offen. Ein zweites Breadboard oder eine geeignete
lötfreie Alternative ist noch erforderlich. Die beiden Einzeltests
ersetzen die gemeinsame Abnahme nicht.

AP05.1: Beide Einzeltests bestanden. Der gemeinsame Sensorbetrieb,
die separate Stromversorgung von Knoten 02 und der zweite Anschlussaufbau
bleiben offen.

AP06 – Integration der beiden SHT31
------------------------------------

Am 15.12.2026 habe ich die Sensoranschlüsse fotografiert. Die vier
Aderendhülsen des SHT31 passen nicht ohne Kraft in das vorhandene MB-102.
Die WAGO 221-412 ist mit den kurzen vorhandenen Dupont-Stiften nicht als
zuverlässiger Adapter vorgesehen. Deshalb ist die Vorbereitung der Firmware
von der mechanischen Montage getrennt. Für den 16.12.2026 plane ich
geeignete gelötete Adapterleitungen mit einzeln isolierten Verbindungen,
Zugentlastung und passenden Steckenden. Die Lötarbeiten erfolgen bei
vollständig getrennter Stromversorgung, nicht am unter Spannung stehenden
Board; vor dem Einschalten werden Kurzschlüsse und Polarität kontrolliert.
Ein zweiter Anschlussaufbau bleibt für den Parallelbetrieb erforderlich.
Zu diesem Zeitpunkt waren die Lötverbindungen und Messungen noch nicht ausgeführt. Die endgültige Anschlusslösung wurde am 16.12.2026 geändert (AP06.1).

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/04_esphome/ap06_sht31_aderendhuelsen.jpg
   :alt: Originalaufnahme der vier Sensoradern mit Aderendhülsen
   :width: 55%
   :align: center

   SHT31-Kabel mit roten, schwarzen, grünen und gelben Adern;
   die roten Hülsen kennzeichnen nicht die elektrische Funktion.

.. list-table:: SHT31-Anschluss für beide Sensorknoten
   :header-rows: 1
   :widths: 25 25 25 25

   * - Sensorader
     - Adapterleitung
     - Signal
     - FireBeetle
   * - Rot
     - Violett
     - 3,3 V
     - R2 / 3V3
   * - Schwarz
     - Grau
     - GND
     - R3 / GND
   * - Grün
     - Grün
     - SDA
     - L10 / GPIO21
   * - Gelb
     - Blau
     - SCL
     - L9 / GPIO22

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/04_esphome/ap06_schaltplan.svg
   :alt: Elektrischer Schaltplan mit GPIO25, GPIO21, GPIO22, 3V3 und GND
   :width: 100%
   :align: center

   Einheitlicher elektrischer Schaltplan je Sensorknoten (Planung).

Historischer Breadboard-Anschlussplan je Sensorknoten
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Für beide FireBeetle verwende ich dieselbe Verdrahtung. Die bisherige
Reedkontakt-Schaltung bleibt unverändert. Die vier Adapterleitungen pro
SHT31 werden auf die vorhandenen Sensoradern gelötet und einzeln isoliert.
Die freien Male-Steckenden dienen als Anschluss am Board bzw. Breadboard.
Die Datenleitungen gehen direkt zum FireBeetle; dadurch sind keine weiteren
Jumper oder Signalreihen notwendig. Dies ersetzt den früheren Entwurf mit
zusätzlichen Steckreihen a20/b20 und a25/b25. Weiss bleibt als Reserve.

.. list-table:: Steckplätze und Leitungen – identisch für 01 und 02
   :header-rows: 1
   :widths: 30 34 36

   * - Leitung / Bauteil
     - FireBeetle bzw. Ausgangspunkt
     - Ziel
   * - Rot (Jumper)
     - R2 / 3V3
     - Linke Plus-Schiene
   * - Schwarz (Jumper)
     - R3 / GND
     - Linke Minus-Schiene
   * - Gelb (Jumper Fensterkontakt)
     - L16 / GPIO25 / D2
     - a10
   * - 10-kOhm-Widerstand
     - Linke Plus-Schiene
     - b10
   * - Reedkontakt, kurze graue Ader
     - Reedkontakt
     - c10
   * - Reedkontakt, lange graue Ader
     - Reedkontakt
     - Linke Minus-Schiene
   * - SHT31 Rot → Violett
     - SHT31 VCC
     - Freies Loch der versorgten linken Plus-Schiene
   * - SHT31 Schwarz → Grau
     - SHT31 GND
     - Freies Loch der versorgten linken Minus-Schiene
   * - SHT31 Grün → Grün
     - SHT31 SDA
     - L10 / GPIO21 / SDA (direkt)
   * - SHT31 Gelb → Blau
     - SHT31 SCL
     - L9 / GPIO22 / SCL (direkt)

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/04_esphome/ap06_steckplan.svg
   :alt: Nummerierte FireBeetle-Buchsen und MB-102-Steckplätze für SHT31 und Reedkontakt
   :width: 100%
   :align: center

   Steckplatzplan je Sensorknoten; farbige Punkte markieren die Anschlüsse.
   Die Tabelle legt die Verbindungen fest. Die äusseren Schienen
   sind in der Orientierung des bisherigen Breadboard-Plans dargestellt.

Die Steckplatznummern L/R gelten in Draufsicht mit USB-C oben und Antenne
unten. Die Platinenbeschriftung ist massgebend. Die Versorgungsschienen
müssen jeweils denselben elektrisch zusammenhängenden Abschnitt nutzen;
freie Löcher für Violett und Grau sind entsprechend zu wählen. Die beiden
Boards dürfen nicht über Versorgungsschienen verbunden werden. Falls ein
zweites Breadboard noch fehlt, erfolgen die Tests nacheinander. Für die
endgültige Installation ist ein eigener Anschlussaufbau je Knoten nötig.

Firmware und bereitgestellte Sensorentitäten
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

In beiden Quelldateien ``esphome/smart-window-01.yaml`` und
``esphome/smart-window-02.yaml`` wurde derselbe I2C- und SHT31-Abschnitt
ergänzt. Die Geräteidentitäten, separaten API-Schlüsselreferenzen,
OTA-Einstellungen und GPIO25-Fensterkontakte bleiben erhalten. Die
Adresse 0x44 ist bis zum echten Startscan ein Sollwert.

.. code-block:: yaml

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
       update_interval: 30s

Am 15.12.2026 wurde die erweiterte Firmware auf beiden Geräten
installiert. Die Bereitstellung der erweiterten Firmware ist durch den gemeldeten
Update-Stand und die neuen Entitäten in Home Assistant funktional
nachgewiesen. Die vollständigen Build- und OTA-Übertragungsprotokolle
(RAM, Flash, Dauer) liegen für diese beiden Builds nicht vor. Der
wiederkehrende Ablauf ist in :doc:`Entwickler_Workflows` dokumentiert.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/04_esphome/ap06_ha_sechs_entitaeten.png
   :alt: ESPHome-Integration mit zwei Geräten und je drei Entitäten
   :width: 95%
   :align: center

   Home Assistant am 15.12.2026: zwei Geräte, sechs Entitäten.
   Ausschnitt der Gesamtübersicht ohne Benutzerleiste.

.. list-table:: Nachgewiesener Firmware- und Integrationsstand
   :header-rows: 1
   :widths: 38 31 31

   * - Merkmal
     - Smart Window 01
     - Smart Window 02
   * - Bereich
     - Kitchen
     - Living Room
   * - Entitäten laut Übersicht
     - 3
     - 3
   * - Fensterkontakt
     - Window Contact 1
     - Window Contact 2
   * - Neue Sensoren (Firmware)
     - Temperature / Humidity
     - Temperature / Humidity
   * - SHT31-Messwertprüfung
     - Unknown im Geräte-Screenshot
     - Noch nicht geprüft

Die Gerätedetailansicht von Knoten 01 zeigt ESPHome 2026.11.3,
Firmware-Build vom 15.12.2026 um 22:19:40 Uhr (+0100), und beide neuen
Messgrössen als Unknown. Der SHT31 ist noch nicht angeschlossen; das
ist daher ein erwarteter Zwischenstand und kein gültiger Messwert.
Die Detailansicht wird nicht zusätzlich eingebunden, da die
Gesamtübersicht den Entitätenstand bereits belegt. Für den Abschluss
ist ein gemeinsamer Dashboard-Nachweis mit echten Messwerten vorgesehen.

Ursprünglicher Inbetriebnahmeplan für den 16.12.2026
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Der folgende Plan dokumentiert den Stand vor dem Werkstatttermin. Die tatsächliche Umsetzung folgt in AP06.1.

#. USB und gegebenenfalls Batterie vollständig trennen; die Sensoradern
   beider Exemplare mit der dokumentierten Belegung vergleichen.
#. Die Adapterleitungen spannungslos herstellen, jede Lötstelle einzeln
   mit Schrumpfschlauch isolieren und Zugentlastung vorsehen. Keine
   Lötarbeiten an den eingesteckten Boards durchführen.
#. Den Reedkontakt unverändert lassen und den SHT31 gemäss Steckplan
   anschliessen. 3V3/GND, getrennte SDA/SCL-Leitungen und Kurzschlussfreiheit
   kontrollieren; wenn möglich mit Multimeter prüfen.
#. Das jeweilige Board erst danach mit USB versorgen bzw. neu starten.
   Ein erneuter Build oder OTA-Upload ist bei unveränderter Konfiguration
   nicht erforderlich, da die Firmware bereits installiert ist.
#. In der Laufzeitkonsole den I2C-Startscan kontrollieren. Erwartet wird
   0x44. Bei fehlender Erkennung zuerst Versorgung, SDA/SCL und geeignete
   I2C-Pull-ups nach 3V3 prüfen; nicht blind andere Pins ausprobieren.
#. In Home Assistant plausible Temperatur- und Feuchtigkeitswerte sowie
   wiederholte Aktualisierungen (30 s) beobachten. Den Magnettest mit
   laufender SHT31-Messung wiederholen. Erst dann den Hardware-Einzeltest
   als bestanden markieren und den zweiten Knoten gleich aufbauen.

.. code-block:: powershell

   docker compose exec esphome esphome logs /config/smart-window-01.yaml --device smart-window-01.local

.. code-block:: powershell

   docker compose exec esphome esphome logs /config/smart-window-02.yaml --device smart-window-02.local

Die Konsolen werden getrennt geöffnet oder jeweils mit Ctrl+C beendet.
Der gemeinsame Betrieb wurde am 16.12.2026 erreicht (AP06.1). Unabhängige Stromversorgung, Dauerbetrieb und endgültige Montage sind separat nachzuweisen.

AP06.1 – Hardware-Realisierung auf Streifenrasterplatinen (16.12.2026)
---------------------------------------------------------------------

Ausgangslage und Ziel
~~~~~~~~~~~~~~~~~~~~

Am 16.12.2026 arbeitete ich gemeinsam mit Michel Hodel in seiner Werkstatt.
Er zeigte mir die handwerklichen Schritte vom Planen und Bearbeiten einer
Platine bis zum Löten, Prüfen und Reinigen. Ich konnte die bisher auf dem
Breadboard erprobte Fensterkontakt-Schaltung in zwei gleichartige,
mechanisch stabilere Baugruppen überführen. Den SHT31 konnte ich zuvor
wegen der Aderendhülsen nicht zuverlässig am Breadboard anschliessen.
Sein erster vollständiger Funktionstest erfolgte deshalb erst an der
neuen Hardware. Ziel war eine wartbare Lösung mit austauschbaren Sensoren,
nicht ein direkt am Fenster fertig montiertes Gerät.

Mechanische Planung und Vorbereitung
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Vor dem Löten legten wir die Position des FireBeetle ESP32-E, der
achtpoligen steckbaren Schraubklemme und der Befestigungsbohrungen fest.
Wir massen die Streifenrasterplatine aus, schnitten sie auf die benötigte
Grösse zu und schliffen die Schnittkanten. Vier Montagebohrungen pro
Platine wurden vorbereitet. Die Bohrungsränder wurden entgratet, damit
keine Grate die spätere Befestigung behindern. Auch die Klemmen wurden
mechanisch an den vorgesehenen Aufbau angepasst. Exakte Abmessungen,
Bohrerdurchmesser und die genaue Art der Klemmenbearbeitung wurden nicht
protokolliert und sind vor der Gehäusekonstruktion nachzumessen.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/06_hardware_realisierung/ap06_1_klemme_montage.jpg
   :alt: Streifenrasterplatine mit achtpoliger Klemme und vier Montagebohrungen
   :width: 75%
   :align: center

   Mechanisch vorbereitete Platine mit steckbarer Schraubklemme; die Befestigungsbohrungen sind sichtbar.

Elektrische Planung und endgültige Klemmenbelegung
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Die Platine besitzt ein Raster von 2,54 mm und durchgehende Kupferstreifen
auf der Lötseite. Anders als beim Breadboard müssen die Verbindungen
bewusst durch Leiterbahnunterbrechungen, Lötstellen und Drahtbrücken
hergestellt werden. Die Nummerierung der Klemme verhindert Verwechslungen
bei der Montage und beim späteren Austausch der Sensoren. K1 liegt auf
der Seite der roten SHT31-Ader; K8 am gegenüberliegenden Ende. Diese
Orientierung ist vor einem Austausch anhand der tatsächlichen Verdrahtung
zu prüfen. Beide Knoten verwenden denselben logischen Anschlussplan.

.. list-table:: Klemmenbelegung je Sensorknoten (Planabgleich)
   :header-rows: 1
   :widths: 12 22 25 41

   * - Klemme
     - Signal
     - Sensorader
     - Verbindung am FireBeetle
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
     - GPIO25 / D2; Pull-up nach 3V3
   * - K6
     - GND
     - Weiss / Grau (Reedkontakt)
     - GND
   * - K7
     - Reserve
     - Keine
     - Nicht belegt laut Plan
   * - K8
     - Reserve
     - Keine
     - Nicht belegt laut Plan

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/06_hardware_realisierung/ap06_1_klemmenplan.svg
   :alt: Klemmenplan K1 bis K8 mit SHT31 und Reedkontakt
   :width: 85%
   :align: center

   Übergebener elektrischer Plan: Versorgung, I2C, Reedkontakt und 10-kOhm-Pull-up.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/06_hardware_realisierung/ap06_1_firebeetle_pinplan.svg
   :alt: FireBeetle ESP32-E Rückseitenansicht mit beschrifteten GPIOs
   :width: 80%
   :align: center

   Übergebener Pinplan in Rückseitenansicht, USB-C oben. Die Beschriftung ist beim Übertragen auf die Lötseite massgebend.

Der Schaltplan definiert einen externen Pull-up von 10 kOhm zwischen
3V3 und GPIO25. Bei geschlossenem Reedkontakt wird GPIO25 gegen GND
gezogen; bei geöffnetem Kontakt liegt der Eingang über den Pull-up auf
High. Die ESPHome-Konfiguration verwendet ``inverted: false`` und einen
Entprellfilter von 50 ms. Die beiden I2C-Leitungen sind davon unabhängig.
Die tatsächlichen Widerstandswerte und die genaue Position aller
Leiterbahntrennungen sind anhand der Fotos allein nicht verifizierbar.
Der Plan beschreibt daher die bestätigte logische Funktion, nicht einen
vollständig vermessenen Fertigungsplan auf Rasterkoordinaten.

Die steckbare Klemme ermöglicht es, einen beschädigten Sensor zu ersetzen,
ohne die gesamte Platine erneut löten zu müssen. Dazu wird die Versorgung
getrennt, die Klemme abgezogen bzw. die betroffene Schraubverbindung gelöst
und der Ersatzsensor gemäss Belegung angeschlossen. Für das spätere Gehäuse
sind Klemmenzugang und Zugentlastung vorzusehen.

Leiterbahnunterbrechungen, Drahtbrücken und Lötarbeiten
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Ein wichtiger Lernschritt war das gezielte Trennen der Kupferstreifen.
Dazu bearbeiteten wir die vorgesehenen Stellen mit einem Bohrer, sodass
die Kupferschicht unterbrochen wurde, ohne die Trägerplatine vollständig
zu durchbohren. Michel zeigte mir die kontrollierte Tiefenbegrenzung des
Werkzeugs. Ob dafür ein mechanischer Tiefenanschlag oder eine andere
Einstellung verwendet wurde, ist nicht dokumentiert. Die Trennstellen
wurden anschliessend mit einer Kamera vergrössert kontrolliert. Eine
optische Kontrolle hilft, verbleibende Kupferreste zu erkennen; sie
ersetzt keine elektrische Durchgangsprüfung.

Drahtbrücken verbinden gezielt die benötigten Leiterbahnabschnitte.
Anschliessend wurden Klemmen, Anschlussstifte und passive Bauteile
verlötet. Dabei lernte ich, wie wichtig saubere Lötstellen, die richtige
Position der Bauteile und die Vermeidung unbeabsichtigter Lötbrücken sind.
Die weissen axialen Bauteile, die ich in der Werkstatt als Widerstände
kennenlernte, sind auf den Fotos sichtbar. Bauart, Material und Nennwert
lassen sich ohne Aufdruck oder Messung nicht sicher bestimmen; der
10-kOhm-Wert ist der Sollwert des Pull-ups aus dem Schaltplan.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/06_hardware_realisierung/ap06_1_loetseite.jpg
   :alt: Lötseite mit Kupferstreifen, Lötstellen und bearbeiteten Bereichen
   :width: 75%
   :align: center

   Lötseite einer Baugruppe. Die Aufnahme dokumentiert die Fertigung, erlaubt jedoch keine lückenlose Rekonstruktion aller elektrischen Netze.

Nach dem Löten wurden die Platinen gereinigt und Bearbeitungsreste bzw.
Grate entfernt. Michel verwendete dabei eine Reinigungsflüssigkeit.
Das genaue Produkt ist nicht bekannt; ein Flussmittelreiniger oder
Isopropanol wäre beispielsweise üblich, wird hier aber nicht als tatsächlich
verwendetes Mittel behauptet. Die beiden Baugruppen wurden nach demselben
Arbeitsprinzip hergestellt und als WIN1 und WIN2 gekennzeichnet.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/06_hardware_realisierung/ap06_1_detail_win2.jpg
   :alt: Detailaufnahme WIN2 mit FireBeetle, Klemme und Jumperleitungen
   :width: 75%
   :align: center

   Bestückte Baugruppe WIN2 mit zugänglicher Schraubklemme und Verbindungsleitungen.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/06_hardware_realisierung/ap06_1_beide_knoten.jpg
   :alt: Zwei bestückte Streifenrasterplatinen mit Sensorleitungen
   :width: 75%
   :align: center

   Beide fertig aufgebauten Sensorknoten auf dem Arbeitstisch; die Endmontage im Gehäuse steht noch aus.

Elektrische Prüfung und erste Inbetriebnahme
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Gemeinsam prüften wir die vorgesehenen Ein- und Ausgänge bzw.
Anschlüsse beider Baugruppen. Vor einer Inbetriebnahme sind insbesondere
Versorgungspolarität, Durchgang der vorgesehenen Netze, Isolation der
getrennten Kupferstreifen und Kurzschlussfreiheit zwischen 3V3 und GND
zu kontrollieren. Die Funktionsprüfungen wurden von mir bestätigt;
Messgeräte, Einzelmesswerte und ein vollständiges Durchgangsprotokoll
liegen nicht vor. Daher wird keine quantitative elektrische Abnahme
behauptet.

Beim ersten Test wurde der Fensterkontakt korrekt angezeigt, während
Temperatur und Luftfeuchtigkeit fehlten. Wir ersetzten den eingesetzten
FireBeetle versuchsweise durch den zweiten FireBeetle mit funktional
gleicher Firmwarekonfiguration. Daraufhin wurden alle Sensoren erkannt.
Der Austausch grenzte die Störung auf den ursprünglichen Controller
bzw. dessen Firmware- oder Laufzeitzustand ein. Nach erneuter Installation
der Firmware funktionierte auch dieser Controller. Ein dauerhafter
Hardwaredefekt ist damit nicht nachgewiesen; die genaue Ursache bleibt
ungeklärt. Die wichtigste Erkenntnis war, durch kontrollierten
Komponententausch Hardware und Software systematisch einzugrenzen.

Netzwerkwechsel in der Werkstatt
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Für die temporäre Inbetriebnahme versuchte ich zunächst das Gast-WLAN
zu verwenden. Die Geräte konnten dort nicht miteinander kommunizieren.
Das beobachtete Verhalten passt zu einer Client-Isolation; die konkrete
Access-Point-Konfiguration wurde nicht überprüft. Anschliessend nutzten
wir einen mobilen Hotspot und konnten die Sensorknoten wieder anbinden.

Beim Wechsel fiel mir auf, dass Änderungen der Netzwerkparameter nicht
immer direkt im laufenden ESPHome-Container übernommen wurden. Im
technischen Repository bindet Docker Compose ``./data/esphome`` nach
``/config`` und ``./data/homeassistant`` ebenfalls nach ``/config`` im
jeweiligen Container ein. Es handelt sich um Bind-Mounts; ein Neustart
des Containers ersetzt diese Dateien nicht. Die aktuellen YAML-Dateien
enthalten zudem feste ``use_address``-Einträge für beide Knoten. Diese
steuern die Zieladresse für ESPHome-Verbindungen, nicht die DHCP-Zuweisung.
Die WLAN-Zugangsdaten werden über ``!secret`` referenziert.

Ich musste beim Netzwerkwechsel den gespeicherten Konfigurations- bzw.
Cachezustand berücksichtigen. Welche Dateien konkret bereinigt wurden,
ist nicht protokolliert. Eine pauschale Löschung der persistenten Daten
wäre riskant, insbesondere für Home Assistant. Für die nächste technische
Iteration plane ich deshalb eine nachvollziehbare Synchronisation der
Quell- und Laufzeitkonfiguration, eine zentrale Netzwerkparametrisierung,
einen dokumentierten Build-/Flash-Ablauf sowie Tests bei DHCP-Wechseln.

Firmware-Abgleich mit dem aktuellen Repository
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Die beiden ESPHome-YAML-Dateien im bereitgestellten Repository bestätigen
GPIO25, GPIO21 und GPIO22, I2C mit 50 kHz, die SHT31-Solladresse 0x44 und
das Messintervall von 5 Sekunden. Der ältere AP06-Auszug mit 30 Sekunden
bleibt als historischer Stand erhalten. Ein Startscan-Protokoll oder
Build-Log vom Werkstatttermin wurde nicht übergeben. Die beiden Geräte
behalten getrennte Identitäten und API-Schlüsselreferenzen.

Übergang zur eigenen Software (AP07/AP08)
----------------------------------------

Die Datenbasis für die Software ist bereitgestellt. Die Entwicklung
kann auf den inzwischen funktionierenden Sensorknoten aufbauen. ESPHome übernimmt
Datenerfassung und die verschlüsselte Übertragung; die Anwendungslogik
wird nicht in die Mikrocontroller-Firmware eingebaut.

Als Nächstes entwickle ich die eigene Python-Komponente im technischen
Repository unter ``services/`` mit getrennten Modulen für HA-API,
Regellogik und Meldungszustellung. Ein eigener Docker-Dienst ist geplant.
Über Home Assistant werden die tatsächlichen Entity-IDs ermittelt und
Zustandsänderungen gelesen; REST/WebSocket sind die vorgesehenen
Schnittstellen. Zugangstoken bleiben ausserhalb von Git. Das bestehende
Konzept der zentral verwalteten Grenzwerte und Warnbedingungen bleibt
massgebend; die genaue Aufgabenteilung und der Benachrichtigungskanal
werden beim Schnittstellenprototyp entschieden.

Die nächsten Ergebnisse sind eine testbare Regel- und Ereignisverarbeitung
und Benachrichtigungen mit Schutz gegen Wiederholungen. Das gemeinsame
Home-Assistant-Dashboard für Kitchen und Living Room ist inzwischen
als v0.4 eingerichtet (siehe unten). Unknown und
Unavailable dürfen nicht als echte Messwerte gewertet werden. Für reproduzierbare Softwaretests können weiterhin klar gekennzeichnete Testdaten verwendet werden. Die endgültige Integration am Montageort,
Monitoring, Wiederanbindung und Gesamttests folgen in AP09. Die funktionsfähigen Baugruppen sind noch nicht mechanisch fertig installiert.

AP07.1 – Digital Twin: Wohnungsmodell und Sensorzuordnung
---------------------------------------------------------

Am Abend des 15.12.2026 und in der Nacht zum 16.12.2026 habe ich
zusätzlich die Machbarkeit einer räumlichen Visualisierung untersucht.
Kitchen und Living Room bilden einen zusammenhängenden Wohnbereich,
werden aber durch zwei unabhängige Sensorknoten überwacht. Die
3D-Visualisierung ist eine Ergänzung zum Smart-Window-Dashboard und
ersetzt weder die eigene Warnlogik noch die eigentliche Sensorprüfung.

Kartenexport und Modellierung
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Als geometrische Grundlage verwende ich die LiDAR-Karte meines Dreame
L40 Ultra CE. Mit dem Open-Source-Projekt Dreame Map Exporter habe ich
in einer separaten Docker-Umgebung die Kartendaten exportiert. Die
Ausgabe enthielt unter anderem die bereinigte PNG-Karte, eine JSON-
Zusammenfassung und einen DXF-Grundriss in Millimetern. Die zunächst
fehlende Python-Abhängigkeit ``mini-racer`` wurde im Exportcontainer
installiert; die Cloud-Regionsangabe ``eu`` ermöglichte die Anmeldung.
Der Export war anschliessend erfolgreich. Die private Karte, die
Cloud-Rohdaten und Zugangsdaten gehören nicht ins Schulrepository.

Die Kartengeometrie wurde in das JSON-Format von Floorplan 3D überführt.
Die erste Version enthielt unregelmässige LiDAR-Konturen. In den folgenden
Versionen wurden die Wände begradigt, Räume benannt, der Balkon vom
Wohnzimmer getrennt und Türen, Durchgänge, Fenster sowie ein kleiner
Abstellraum ergänzt. Das Modell v0.5 mit acht Bereichen wurde von mir
visuell bestätigt. Die Abmessungen sind Näherungswerte aus dem Export
und der manuellen Korrektur, keine bautechnische Vermessung.

Getrennte Testumgebung und Übernahme
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Floorplan 3D v0.13.0 wurde zunächst im separaten Home Assistant
(TestHome, Port 8097) installiert. Das Originalrepository blieb getrennt.
Nach erfolgreichem Import der bearbeitbaren JSON-Version v0.5 wurde
nur die Integration in die Smart-Window-Instanz auf Port 8123 kopiert.
Der Dreame-Exporter und seine Zugangsdaten werden zur Laufzeit von
Smart Window nicht benötigt.

.. code-block:: powershell

   Set-Location "$HOME\Desktop\smart-window"
   New-Item -ItemType Directory -Path "data/homeassistant/custom_components" -Force
   Copy-Item -Path "$HOME\Desktop\ha-floorplan-3d\custom_components\floorplan_3d" -Destination "data/homeassistant/custom_components/" -Recurse -Force
   docker compose restart homeassistant

In Home Assistant wurde die Integration über Settings, Devices &
services und Add integration hinzugefügt. Im Planner wurde über
Draw by hand und Import die JSON-Datei v0.5 geladen und gespeichert.
Der erfolgreiche Import ist nachgewiesen. Für die spätere Verwendung
ist das Modell lokal zu sichern; die Integration speichert den Plan
in ihrem Home-Assistant-Konfigurationsverzeichnis.

Verknüpfung mit den realen Sensorknoten
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Im Planungseditor werden die Temperatur- und Feuchtigkeitsentitäten
am Raum ausgewählt. Der Fensterkontakt wird dagegen direkt am
Fensterobjekt über Contact sensor zugeordnet. Die Option Exterior
(open = warning) ist bei beiden Fenstern aktiv. Sie dient der
Visualisierung, nicht der zeitgesteuerten Meldungslogik.

.. list-table:: Zuordnung im digitalen Wohnungsmodell
   :header-rows: 1
   :widths: 25 35 40

   * - Messzone
     - Modellobjekt
     - Home-Assistant-Entität (Anzeigename)
   * - Kitchen
     - Raumtemperatur
     - Smart Window 01 Temperature
   * - Kitchen
     - Raumfeuchtigkeit
     - Smart Window 01 Humidity
   * - Kitchen
     - Aussenfenster
     - Smart Window 01 Window Contact 1
   * - Living Room
     - Raumtemperatur
     - Smart Window 02 Temperature
   * - Living Room
     - Raumfeuchtigkeit
     - Smart Window 02 Humidity
   * - Living Room
     - Fenster zum Balkon
     - Smart Window 02 Window Contact 2

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/05_digital_twin/ap07_1_kitchen_sensorzuordnung.png
   :alt: Kitchen mit zugeordneten Temperatur-, Feuchtigkeits- und Fensterkontaktentitäten
   :width: 60%
   :align: center

   Kitchen: Raumzuordnung und Fensterkontakt 1 (on / open).
   Zwei Ausschnitte der eigenen Screenshots vom 16.12.2026.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/05_digital_twin/ap07_1_living_room_sensorzuordnung.png
   :alt: Living Room mit zugeordneten Temperatur-, Feuchtigkeits- und Fensterkontaktentitäten
   :width: 60%
   :align: center

   Living Room: Raumzuordnung und Fensterkontakt 2 (off / closed).
   Zwei Ausschnitte der eigenen Screenshots vom 16.12.2026.

Die vier Screenshots wurden zu zwei Nachweisen zusammengefasst und
auf die Einstellungsfelder begrenzt. Die editierbaren privaten
Grundrissdaten werden nicht in Git veröffentlicht; der spätere
Dashboard-Gesamtnachweis ist vor einer Veröffentlichung zu prüfen. Beide Fensterzustände werden bereits in
den Einstellungen angezeigt. Bei allen vier Klimaentitäten steht
noch not available, da die SHT31 nicht angeschlossen sind. Die
Area-Zuordnung für Kitchen ist gesetzt; bei Living Room steht noch
No area. Die Screenshots zeigen ausserdem Not saved. Das Speichern
aller Zuordnungen ist durch diese Screenshots allein noch nicht belegt.
Der nachfolgende Funktionstest bestätigt die wirksame Zuordnung des
Fensterkontakts 2; die Area-Zuordnung und ein erneuter Export des
gespeicherten Plans sind separat zu überprüfen.

Digital-Twin-Funktionstest (16.12.2026)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Nach der Zuordnung des Fensterkontakts 2 habe ich die 3D-Ansicht in
Floorplan 3D geöffnet und den realen Reedkontakt von Smart Window 02
(Living Room) getestet. Gemäss meiner Rückmeldung wurde das Schliessen
im 3D-Modell sichtbar dargestellt. Den Ablauf habe ich in einem eigenen
YouTube-Video aufgezeichnet.

Der Test belegt gemäss Eigenbestätigung die durchgängige Funktionskette
vom Reedkontakt über GPIO25 und ESPHome zur verschlüsselten Native API,
Home Assistant und zum verknüpften Fensterobjekt in Floorplan 3D.
Es handelt sich um eine Visualisierung des Sensorzustands, nicht um
eine motorische Fenstersteuerung. Der Videonachweis wird nach Ergänzung
der Video-ID eingebunden; er wurde für diesen Zwischenstand noch nicht
unabhängig ausgewertet.

.. list-table:: Teiltest AP07.1 – Live-Fensterdarstellung
   :header-rows: 1
   :widths: 35 40 25

   * - Testgegenstand
     - Erwartung / Beobachtung
     - Ergebnis
   * - Smart Window 02, Living Room
     - Realen Kontakt betätigen; digitales Fenster schliesst sichtbar.
     - Bestanden (Eigenbestätigung)
   * - Smart Window 01, Kitchen
     - Entsprechende 3D-Zustandsänderung prüfen.
     - Noch offen
   * - Temperatur und Luftfeuchtigkeit
     - Gültige Messwerte beider SHT31 im Modell darstellen.
     - Noch offen

**Videonachweis:** Eigene Demonstration des Living-Room-Fensterkontakts und der 3D-Reaktion. Die Video-ID wurde am 17.12.2026 ergänzt; eine unabhängige Sichtung ist nicht erfolgt.

.. youtube:: z-IsiVhNZ0Q

Offene Abnahme und nächste Schritte
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* Die Sicherung des Plans in ``data/`` wurde von mir bestätigt.
  Die Area-Zuordnung für Living Room und die Vollständigkeit der
  gespeicherten Entitätszuordnungen bleiben separat zu kontrollieren.
* Den 3D-Livetest für Kitchen separat durchführen.
* Reale Messwerte beider Räume sind inzwischen sichtbar; Referenzmessung, zeitlicher Verlauf und Gesamttest bleiben offen.
* Die 3D-Karte ist inzwischen im Smart-Window-Dashboard eingebunden
  (siehe AP07 unten). Ein Dashboard-Nachweis mit echten Klimamesswerten ist in AP07.2 ergänzt.
* Eigene Python-Software, zeitgesteuerte Warnungen und interaktive
  Benachrichtigungen in AP08 weiterentwickeln.

AP07 – Smart-Window-Dashboard (16.12.2026)
------------------------------------------

Ziel und Aufbau
~~~~~~~~~~~~~~~

Nach der Integration des digitalen Wohnungsmodells habe ich in der
Home-Assistant-Hauptumgebung ein eigenes Dashboard mit dem Namen
Smart Window angelegt. Es ist über die Seitenleiste und lokal unter
``http://localhost:8123/smart-window/home`` erreichbar. Das bestehende
Overview-Dashboard bleibt davon getrennt.

Ich habe das Layout in mehreren Schritten optimiert: Die erste Version
zeigte eine Überlappung der Sensorkarten mit dem 3D-Modell. Danach habe
ich die Ansicht auf drei Spalten erweitert und die Kartenhöhe automatisch
berechnen lassen. Der Projektkopf zeigt mein Logo links und den Titel
mit Beschreibung rechts daneben. Die drei unteren Karten wurden für eine
platzsparende Darstellung komprimiert. Der folgende Stand v0.4 ist durch
meinen Screenshot vom 16.12.2026 bestätigt.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/05_digital_twin/ap07_smart_window_dashboard_v0_4.png
   :alt: Smart-Window-Dashboard mit Projektlogo, interaktivem 3D-Modell und drei kompakten Statuskarten
   :width: 100%
   :align: center

   Dashboard v0.4: Kitchen meldet Open, Living Room Closed. Die
   Klimamesswerte fehlen noch; die Nachtüberwachung ist als Planung
   gekennzeichnet. Eigener Screenshot vom 16.12.2026, ca. 01:23 Uhr MEZ.

.. note::

   Der Gesamtscreenshot enthält den privaten Wohnungsgrundriss. Vor einer
   öffentlichen Veröffentlichung ist die Freigabe zu prüfen oder die
   3D-Ansicht zu anonymisieren. Das bearbeitbare Wohnungsmodell, Rohdaten
   des Kartenexports und Zugangsdaten bleiben ausserhalb des Repositories.

Konfiguration und Wiederherstellung
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Die vollständige, im Screenshot gezeigte Dashboard-Konfiguration ist
als :download:`smart-window-dashboard-v0.4.yaml <../../_static/code/EigenesProjekt_smartwindow_dashboard/smart-window-dashboard-v0.4.yaml>`
beigefügt. Sie kann in Home Assistant im Bearbeitungsmodus über das
Drei-Punkte-Menü und den Raw configuration editor eingefügt werden.
Die Floorplan-3D-Integration v0.13.0 sowie das lokale Modell und die
zugeordneten ESPHome-Entitäten werden vorausgesetzt.

Für das Logo verwende ich im technischen Repository das bereits
vorhandene Laufzeitverzeichnis. Der Ordner kann bei Bedarf mit folgendem
Befehl in PowerShell erstellt werden:

.. code-block:: powershell

   New-Item -ItemType Directory -Path "data/homeassistant/www/smart-window" -Force

Die Originaldatei ``tofu_smart_window_logo.jpg`` wird dort abgelegt.
Die Markdown-Karte lädt sie über
``/local/smart-window/tofu_smart_window_logo.jpg``. Es ist keine separate
JavaScript-Ressource nötig. Das Projektlogo der Schuldokumentation
wird separat unter ``_static/img/sem4/iot/Smart_Window/tofu_smart_window_logo.jpg``
abgelegt; die Datei wird von mir ergänzt.

.. code-block:: yaml

   - type: custom:floorplan-3d-card
     height: 480
     view: auto
     controls: true
     grid_options:
       columns: full
       rows: auto

Die 3D-Karte verwendet das in Home Assistant gespeicherte Modell.
Die beiden Markdown-Sensorkarten ermitteln die Entitäten dynamisch
über ``device_id()``, ``device_entities()`` und ihre Geräteklassen.
Damit müssen die konkreten Entity-IDs in dieser Version nicht fest
kodiert werden. Fehlende Klima-Messwerte erscheinen als Gedankenstrich
anstelle einer erfundenen Temperatur oder Feuchtigkeit.

Funktionsstand und nächste Schritte
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. list-table:: Dashboard v0.4 – Nachweis und Abgrenzung
   :header-rows: 1
   :widths: 35 65

   * - Funktion
     - Status
   * - Logo, Header und 3D-Karte
     - Im Dashboard sichtbar; Layout ohne bisherige Überlappung
   * - Kitchen / Living Room
     - Unterschiedliche Fensterzustände (Open / Closed) sichtbar
   * - Temperatur und Luftfeuchtigkeit
     - Entitäten vorhanden, noch keine gültigen Messwerte
   * - Nachtüberwachung
     - Geplante Werte werden angezeigt: 21:00 Uhr Temperaturprüfung,
       23:00 Uhr Fenstererinnerung, 22 °C Mindesttemperatur,
       19 °C kritische Temperatur, Geräteausfall nach mehr als 10 Minuten
   * - Python-Service und Benachrichtigungen
     - Noch nicht implementiert; die Anzeige ist keine aktive Warnlogik

Der nächste Softwarearbeitsschritt ist AP08: Regeln und Zustellkanal
festlegen, individuelle Nachtausnahmen und Fehlerbehandlung entwickeln,
anschliessend die Bedienung und Warnanzeigen in das Dashboard integrieren.
Die SHT31-Inbetriebnahme ist in AP06.1 und der gemeinsame Dashboard-Nachweis in AP07.2 dokumentiert.

AP07.2 – Gemeinsamer Dashboard-Funktionstest (16.12.2026)
--------------------------------------------------------

Nach der Hardware-Inbetriebnahme zeigten beide Sensorknoten gleichzeitig
Fensterzustand, Temperatur und relative Luftfeuchtigkeit im Home-Assistant-
Dashboard. Damit liegt erstmals ein gemeinsamer Funktionsnachweis aller
sechs Sensorentitäten mit angeschlossenen SHT31 vor.

.. figure:: ../../../_static/img/sem4/iot/Smart_Window/06_hardware_realisierung/ap06_1_dashboard_live.png
   :alt: Home Assistant mit Digital Twin und sechs aktuellen Sensorwerten
   :width: 100%
   :align: center

   Gemeinsamer Dashboard-Nachweis nach der Werkstattarbeit; Kitchen geschlossen, Living Room geöffnet.

.. list-table:: Momentaufnahme der beiden Sensorknoten
   :header-rows: 1
   :widths: 35 32 33

   * - Messgrösse
     - Kitchen / WIN1
     - Living Room / WIN2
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

Die Werte wurden aus dem Screenshot auf zwei Nachkommastellen gerundet.
Die Momentaufnahme belegt die Übertragung und Darstellung, nicht die
Messgenauigkeit oder die Dauerstabilität. Die Nachtüberwachung zeigt
weiterhin lediglich die vorgesehenen Einstellungen; der Python-Service
ist laut Dashboard noch ausstehend. Die dynamische 3D-Fensterreaktion
für Living Room ist separat mit dem eingebundenen Video dokumentiert.

Offene Arbeiten nach dem Werkstatttermin
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* AP08: Python-Service, Warnregeln, Benachrichtigungen und Fehlerbehandlung.
* Netzwerkwechsel vereinfachen, Laufzeitkonfiguration und Wiederanbindung testen.
* AP09: Gehäuse planen, Befestigungsabstände messen, Kabelzugentlastung und
  endgültige Montage umsetzen; Dauerbetrieb und Konzept-Testfälle prüfen.
* Ubuntu-Server-Integration als nächster technischer Schritt bzw. Folgearbeit
  evaluieren; die bisherige Abgrenzung des Abgabeumfangs bleibt bestehen.
* Eaton 3S Mini UPS (36 W) als mögliche Versorgungslösung untersuchen.
  Ausgangsspannung, Leistungsbedarf, Anschlusskompatibilität und ein
  verfügbares Signal für einen kontrollierten Shutdown müssen vor einer
  Integration geprüft werden. Ein automatisches Herunterfahren ist nicht
  nachgewiesen und noch nicht implementiert.

Weitere Realisierung und Testnachweise
--------------------------------------

Der Schaltplan und die Funktion beider Kontakte in ESPHome und
Home Assistant sind dokumentiert.
Die Sensorintegration ist funktional umgesetzt. Automationen, eigene Softwareintegration und Endmontage folgen in den nächsten Zwischenständen.
Vor der Verdrahtung prüfe ich die Board-Version, die Anschlussbelegung
des SHT31 und die Kontaktfunktion. Ich verdrahte im spannungslosen
Zustand und schütze die Elektronik vor elektrostatischer Entladung.

Die Testfälle T01–T18 gemäss Konzeptbericht sind noch nicht vollständig
durchgeführt; die Inbetriebnahmeprüfungen liefern einen Teilnachweis
für die Kommunikationsgrundlage von T11 sowie beide Kontakte als
Teilnachweis zu T01 und T02. Elektrische Messprotokolle, Referenzmessungen und Automationsnachweise stehen weiterhin aus. Die fotografische
Materialkontrolle und die Firmwaretests ersetzen keine Gesamtabnahme.

Vorläufige Einführungsrisiken
-----------------------------

.. list-table:: Offene Punkte während des Hardwareaufbaus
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
     - Board-Pinplan abgeglichen; beide Kontakte funktionieren. SHT31-Aderbelegung für das fotografierte Exemplar abgeglichen; zweites Exemplar und elektrische Messung offen.
     - Teilweise offen
   * - Unbekannte elektrische Funktion
     - Beide Reedkontakte und SHT31 funktional bestätigt; Dauerstabilität und Referenzmessung prüfen.
     - Teilweise reduziert
   * - WLAN-Kommunikation und Geräteerkennung unter Docker Desktop
     - WLAN, API, manuelle IP-Integration, verschlüsseltes OTA und Sensoranzeige nach dem vierten Update nachgewiesen; DHCP-Adresswechsel, gezielter Wiederanbindungstest, Montageort und Smartphone-Zugriff separat prüfen.
     - Teilweise reduziert
   * - Unterschiedliche Quell- und Laufzeitkonfigurationen
     - Änderungen in Git pflegen, vor jedem Build bereitstellen und validieren.
     - Offen
   * - Nur ein Breadboard / paralleler Sensorbetrieb
     - Zwei separate Streifenrasterplatinen realisiert; getrennte Versorgung und Dauerbetrieb noch prüfen.
     - Aufbau gelöst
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
AP03 ist für den ersten Schaltkreis umgesetzt. AP04 belegt die erfolgreiche
Firmware-Erweiterung, den verschlüsselten Upload und den wiederholten
Magnettest in ESPHome sowie den erfolgreichen Funktionstest in Home
Assistant. AP04 und AP05 sind funktional abgeschlossen. Fünf verschlüsselte OTA-Uploads sind mit vollständigen Übertragungsnachweisen dokumentiert; der neue Firmware-Build von Knoten 02 ist zusätzlich durch Home Assistant nachgewiesen. Der Git-Zwischenstand v0.7 wurde bestätigt. AP05.1: Beide Sensorknoten sind separat funktional getestet und gleichzeitig in Home Assistant integriert. Die GPIO25-Standardisierung hat den Fehler ERR-02 behoben. Der gemeinsame Sensorbetrieb mit zwei Anschlussaufbauten wurde am 16.12.2026 bestätigt. AP06: Die erweiterte Firmware ist auf beiden Knoten installiert; Home Assistant zeigt sechs Entitäten. Beide SHT31 wurden über steckbare Schraubklemmen angeschlossen und liefern Messwerte. AP07: Das eigene Dashboard v0.4 ist eingerichtet; AP08 folgt mit eigener Software und Benachrichtigungen; AP09 umfasst die endgültige Montage, Monitoring und Gesamttests.
AP07.1: Das Wohnungsmodell v0.5 wurde in die Hauptumgebung importiert.
Sechs Sensorzuordnungen und die beiden angezeigten Fensterzustände sind
nachgewiesen. Der Living-Room-Fensterkontakt steuert gemäss meiner
Rückmeldung die 3D-Fensterdarstellung erfolgreich. Der YouTube-Nachweis
ist eingebunden; Kitchen-Livetest und Kontrolle der gespeicherten Zuordnungen bleiben offen. Das private Planbackup
in data/ wurde von mir bestätigt. Der Dashboard-Gesamtnachweis und
die wiederverwendbare YAML-Konfiguration v0.4 sind ergänzt.
Die elektrischen Detailprüfungen, Referenzmessungen, Automationen,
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

* Eigene Fotos des 10-kOhm-Widerstandsbündels und der Jumpervorbereitung vom 13.12.2026.
* `DFRobot – offizielles Pinout DFR0654-F <https://dfimg.dfrobot.com/62b2fb5caa613609f271523c/wiki/e25b0ab211e60424824371baad2c0c81_0x0.png.webp>`_ (abgerufen am 13.12.2026); eigene nummerierte Darstellung auf dieser Grundlage.

* Eigene Fotos des Breadboard-Aufbaus, des Pull-up-Widerstands und des ersten Reedkontakts vom 13.12.2026; eigene PowerShell-Ausgaben zur Validierung, Kompilierung und zum dritten OTA-Upload.
* Eigenes Testvideo (14 Sekunden, 13.12.2026) mit ESPHome-Zustandswechseln.
* Eigener Screenshot der Home-Assistant-Geräteseite mit Sensorzustand und Aktivitätsprotokoll vom 13.12.2026; MAC-Adresse und Benutzername anonymisiert.

* Eigene Hardwareaufnahme, PowerShell-Ausgaben zur Validierung, Kompilierung und zum vierten OTA-Upload sowie Screenshots der ESPHome-Laufzeitprotokolle und der Home-Assistant-Geräteseite vom 13.12.2026 (Netzwerkdaten anonymisiert).

* Eigene PowerShell-Ausgaben und Home-Assistant-Screenshots vom 15.12.2026; Architekturentscheidung, bestätigter Hardwareumbau und fehlgeschlagener erster Schlüsselgenerierungsversuch.

* Eigene YAML-Dateien, PowerShell-Laufzeitprotokolle und Screenshots der beiden Online-Geräte sowie der erfolgreichen GPIO25-Zustandswechsel vom 15.12.2026; eigene Rückmeldungen zu den wiederholten Stecktests.

* Eigene Hardwareaufnahme beider FireBeetle ESP32-E mit gemeinsam genutztem MB-102-Breadboard vom 15.12.2026, ca. 21:44 Uhr (Hardwarebestand, kein paralleler Funktionstest).

* Eigene Aufnahme der SHT31-Aderendhülsen vom 15.12.2026.
* `Bastelgarage – SHT31 (421574) <https://www.bastelgarage.ch/temperatur/sht31-wetterfester-temperatur-und-feuchtesensor>`_ – Aderbelegung und Betriebsspannung.
* `ESPHome – SHT3X-D <https://esphome.io/components/sensor/sht3xd/>`_ und `I2C-Bus <https://esphome.io/components/i2c/>`_ – Firmwareparameter.

* Eigene Home-Assistant-Gesamtübersicht und Gerätedetailansicht vom 15.12.2026, ca. 22:38 Uhr: sechs Entitäten; Temperatur und Luftfeuchtigkeit von Knoten 01 noch Unknown. Nur die Gesamtübersicht ist abgebildet.

* `Dreame Map Exporter <https://github.com/herculesggimenes/dreame-map-exporter>`_ – verwendetes Exportwerkzeug.
* `Floorplan 3D <https://github.com/Rafail-Mathiou/ha-floorplan-3d>`_ – verwendete Integration v0.13.0 und JSON-Import.
* Eigene Konsolenausgaben zum Kartenexport, bestätigtes Modell v0.5 und vier eigene Screenshots der Sensorzuordnung vom 16.12.2026, ca. 00:29–00:30 Uhr (MEZ); nur zugeschnittene Einstellungsfelder veröffentlicht.
* Eigene Rückmeldung zum erfolgreichen 3D-Fensterschliesstest von Smart Window 02 vom 16.12.2026; eigenes YouTube-Video gemeldet, Video-ID z-IsiVhNZ0Q ergänzt; unabhängige Sichtung ausstehend.

* Eigener Gesamtscreenshot des Smart-Window-Dashboards v0.4 vom 16.12.2026, ca. 01:23 Uhr MEZ, und verwendete YAML-Konfiguration; Veröffentlichung des privaten Grundrisses vorab prüfen.

* Eigene Werkstattnotizen vom 16.12.2026, Zusammenarbeit mit Michel Hodel; fünf unterschiedliche neue Fotos/Screenshots und zwei übergebene SVG-Pläne.
* Technisches Repository smart-window-main, bereitgestellter Stand 17.12.2026: compose.yaml und beide ESPHome-YAML-Dateien.
