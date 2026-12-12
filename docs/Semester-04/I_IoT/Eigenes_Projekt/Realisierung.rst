Realisierungsbericht – Smart Window
===================================

:Autor: Haiko Nuding
:Modul: IoT – Semester 04
:Datum: 12.12.2026
:Version: 0.2
:Status: Fotografische Materialkontrolle und ergänzende Beschaffung dokumentiert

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

In diesem Zwischenstand dokumentiere ich ausschliesslich den
Wareneingang, die ergänzende Materialbeschaffung und die Vorbereitung der weiteren Realisierung. Es wurden
noch keine Schaltungen aufgebaut oder elektrische Funktionstests
nachgewiesen. Weiterführende Homelab-Integrationen sind nicht Teil
dieser Realisierungsabgabe.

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
     - AP02.1: Zubehör erfasst; AP02.2–AP04 geplant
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
     - Modell und Artikelnummer auf beiden Verpackungen lesbar. Separate Anschlussleisten vorhanden. Bestückung, Pinbelegung und USB-Funktion noch prüfen.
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
     - Steckertypen und Länge erkennbar. Datenübertragung noch durch USB-Erkennung am PC bestätigen.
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
FireBeetle. Ob das Kabel Daten überträgt, prüfe ich anhand der
USB-/seriellen Geräteerkennung. Ein separates Netzteil ist hierfür
nicht nötig. Für den späteren Dauerbetrieb bevorzuge ich das vorhandene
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

Weitere Realisierung und Testnachweise
--------------------------------------

Die technische Arbeitsumgebung, der Schaltplan, die tatsächliche
Pinbelegung, die ESPHome-Konfiguration, Home Assistant, die eigene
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
     - Zubehör erfasst; Abisolierwerkzeug organisieren, Typenschilder und USB-Datenfunktion prüfen.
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
Als nächstes bereite ich die Arbeitsumgebung vor, kontrolliere die
benötigten Komponenten im Detail und erstelle den konkreten Schaltplan.

Quellen und Nachweise
---------------------

* Initialisierungsbericht und Konzeptbericht meines Smart-Window-Projekts.
* Lieferschein der Hardwarebestellung von Bastelgarage (siehe oben).
* Elf eigene Aufnahmen der gelieferten Hardware vom 12.12.2026.
* Fünf eigene Aufnahmen der ergänzenden Hilfsmittel vom 12.12.2026.
* `DFRobot – FireBeetle ESP32-E DFR0654-F <https://wiki.dfrobot.com/dfr0654-f>`_ (abgerufen am 12.12.2026).
* `DFRobot – Schaltplan DFR0654 V1.0 <https://dfimg.dfrobot.com/nobody/wiki/fd28d987619c16281bdc4f40990e5a1c.PDF>`_ (abgerufen am 12.12.2026).
* `WAGO – Verbindungsklemme 221-412 <https://www.wago.com/global/installation-terminal-blocks-and-connectors/splicing-connector-with-levers/p/221-412>`_ (abgerufen am 12.12.2026).
* `Apple – Wichtige Sicherheitsinformationen, Netzteilspezifikationen <https://support.apple.com/guide/iphone/important-safety-information-iph301fc905/ios>`_ (abgerufen am 12.12.2026).
