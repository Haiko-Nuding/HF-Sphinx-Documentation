Konzeptbericht – Smart Window
=============================

:Autor: Haiko Nuding
:Modul: IoT – Semester 04
:Datum: 04.12.2026
:Status: Konzept zur Freigabe

Ausgangslage
------------

Im Initialisierungsbericht habe ich beschrieben, dass ich die beiden
Fenster in meinem Zimmer überwachen und bei zu tiefer Raumtemperatur
oder am Abend an offene Fenster erinnert werden möchte.

In der Konzeptphase konkretisiere ich nun den technischen Aufbau,
die Auswahl der Hardware und die Logik in Home Assistant. Die
zusätzliche Hardware habe ich am 04.12.2026 bestellt. Bei der
Bestellung habe ich bewusst Ersatzkomponenten eingeplant, damit ich
bei einem Defekt oder bei Problemen mit der Verkabelung nicht das
gesamte Projekt unterbrechen muss.

Die bestehende Home-Assistant-Installation und meine bisherigen
Arbeiten mit ESPHome bilden die Grundlage für die Realisierung.

Änderung des Projektumfangs gegenüber der Initialisierung
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Im Initialisierungsbericht habe ich eine eigene Smartphone-App
noch ausgeschlossen. Mit dem vorliegenden Konzept möchte ich die
Projektkomplexität gezielt durch eine eigene Softwareentwicklung
und die Anbindung einer weiteren Anwendung über eine API erhöhen.
Ich passe diese Abgrenzung mit der Konzeptfreigabe an. Verbindlich
geplant ist die Realisierung mindestens einer selbst entwickelten
Benachrichtigungsintegration. Ob ich dafür eine Mobile App, eine
Web-App oder einen Chatbot verwende, entscheide ich anhand eines
kurzen Schnittstellenprototyps zu Beginn der Realisierung.
Home Assistant bleibt die zentrale IoT-Plattform und die Companion
App dient als Rückfalllösung. Mehrere eigene Kanäle gleichzeitig
zu realisieren ist nicht Voraussetzung für die Abnahme.

Konkretisierte Anforderungen
----------------------------

Die Ziele aus der Initialisierung werden durch folgende überprüfbare
Anforderungen konkretisiert. Die Zahlenwerte sind Startwerte, welche
ich bei der Realisierung überprüfen und bei Bedarf anpassen werde.

.. list-table:: Funktionale Anforderungen
   :header-rows: 1
   :widths: 12 24 64

   * - ID
     - Funktion
     - Anforderung
   * - A01
     - Fensterzustände
     - Beide Fenster werden unabhängig als offen oder geschlossen
       angezeigt. Eine Zustandsänderung soll bei funktionierender
       Verbindung innerhalb von 5 Sekunden sichtbar sein.
   * - A02
     - Raumklima
     - Der SHT31 misst Temperatur und relative Luftfeuchtigkeit.
       Die Messwerte werden alle 30 Sekunden aktualisiert.
   * - A03
     - Abendliche Erinnerung
     - Zur einstellbaren Uhrzeit (Standard 21:00 Uhr) erfolgt bei
       offenem Fenster eine Meldung mit dessen Bezeichnung.
   * - A04
     - Temperaturwarnung
     - Ist mindestens ein Fenster offen und liegt die Temperatur
       während 5 Minuten unter dem einstellbaren Mindestwert
       (Standard 22 °C), wird eine Warnung gesendet.
   * - A05
     - Kritische Warnung
     - Bei offenem Fenster und einer Temperatur unter dem zweiten
       Grenzwert (Standard 19 °C) erfolgt nach 1 Minute eine
       dringlichere Meldung.
   * - A06
     - Meldungsbegrenzung
     - Jede Temperaturwarnstufe wird pro Warnereignis nur einmal
       gesendet. Eine Eskalation zur kritischen Stufe bleibt möglich.
   * - A07
     - Dashboard
     - Beide Fenster, Temperatur, Luftfeuchtigkeit, Verbindungsstatus,
       Grenzwerte, Verzögerungen und Erinnerungszeit sind sichtbar;
       die Einstellungen können ohne neues Flashen geändert werden.
   * - A08
     - Fehlerbehandlung
     - Fehlende oder ungültige Messwerte werden als nicht verfügbar
       behandelt und nicht als gültige Zustände interpretiert.
       Ein anhaltender Ausfall wird nach Möglichkeit gemeldet.
   * - A09
     - Eigene Softwareintegration
     - Eine selbst programmierte Komponente übernimmt Warnereignisse
       über eine definierte Schnittstelle und übermittelt mindestens
       eine Abendmeldung sowie normale und kritische Temperaturwarnungen
       über einen gewählten Kanal an mein Smartphone.
   * - A10
     - Schnittstelle und Fehlerbehandlung
     - Die eigene Komponente verarbeitet strukturierte Ereignisse,
       unterscheidet die Warnstufen, behandelt Übertragungsfehler
       und vermeidet doppelte Meldungen derselben Ereignis-ID.
       Der gewählte Kanal ist dokumentiert und austauschbar.

Nichtfunktionale Anforderungen
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* Die Montage soll ohne Bohren oder dauerhafte Beschädigung der
  Fenster möglich sein.
* Die Versorgung des ESP32 erfolgt über USB. Ein Batteriebetrieb
  ist für den Grundumfang nicht vorgesehen.
* Die Kommunikation zwischen ESP32 und Home Assistant erfolgt
  im vorhandenen 2.4-GHz-WLAN über die native ESPHome-API.
* Zugangsdaten und API-Schlüssel werden nicht im öffentlichen
  Sphinx-Portfolio oder im Git-Repository abgelegt.
* Die eigene Software soll die Schnittstellenlogik von der
  kanalspezifischen Zustellung trennen. Zugangsdaten werden nur
  in der dafür vorgesehenen geschützten Laufzeitumgebung gespeichert.
  An externe Dienste werden nur die für die Meldung benötigten Daten
  übertragen. Home Assistant wird nicht unnötig öffentlich freigegeben.
* Der Aufbau soll nachvollziehbar dokumentiert und mit den
  bestellten Ersatzteilen reparierbar sein.
* Die Temperatur- und Fensterüberwachung hat Vorrang vor
  zusätzlichen Auswertungen der Luftfeuchtigkeit.

Die Fenster werden weiterhin von mir selbst geöffnet und geschlossen.
Eine automatische Steuerung der Fenster oder der Heizung gehört
nicht zum Projekt. Das System ist keine zertifizierte Alarmanlage.

Evaluation der Konzeptvarianten
-------------------------------

Für die Umsetzung habe ich drei Varianten betrachtet. Die Bewertung
ist qualitativ und bezieht sich auf mein Zimmer mit zwei Fenstern
und die vorhandene Home-Assistant-Installation.

.. list-table:: Variantenvergleich
   :header-rows: 1
   :widths: 24 26 25 25

   * - Kriterium
     - A: Zentraler ESP32
     - B: Zwei ESP32
     - C: Funk-Fertiglösung (z. B. Zigbee)
   * - Technischer Aufbau
     - Zwei Kontakte und ein SHT31 an einem Board
     - Je ein Board pro Fenster; ein gemeinsamer Temperaturmesswert
     - Fertige Funkkontakte und Raumklimasensor
   * - Verkabelung
     - Längere Leitungen zu den Fenstern möglich
     - Kürzere Leitungen, aber zwei USB-Versorgungen
     - Wenig Verkabelung, dafür Batterien
   * - Integration
     - Ein ESPHome-Gerät in Home Assistant
     - Zwei ESPHome-Geräte in Home Assistant
     - Kompatibler Funkkoordinator und Integration nötig
   * - Ausfallverhalten
     - Ausfall des Boards betrifft alle Sensoren
     - Ein Board-Ausfall betrifft nur dessen Sensoren
     - Einzelne Sensoren oder Funkkoordinator können ausfallen
   * - Organisation
     - Einfache Konfiguration und Wartung
     - Zusätzlicher Konfigurations- und Montageaufwand
     - Weniger eigener Hardwareaufbau, zusätzliche Gerätewahl
   * - Wirtschaftlichkeit
     - Nutzt die Bestellung; Ersatzboard bleibt verfügbar
     - Nutzt die Bestellung, bindet aber das Ersatzboard
     - Zusätzlicher Einkauf; Kosten nicht erhoben
   * - Lernziel
     - Eigene Verdrahtung, ESPHome und Automationen
     - Wie A, zusätzlich mehrere vernetzte Geräte
     - Schwerpunkt auf Integration fertiger Geräte

Entscheidung für das Gesamtkonzept
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Ich entscheide mich für **Variante A mit einem zentralen ESP32**.
Technisch genügt ein Board für die zwei digitalen Fensterkontakte
und den gemeinsamen I2C-Temperatur- und Feuchtesensor.
Organisatorisch muss ich nur ein ESPHome-Gerät konfigurieren und
warten. Wirtschaftlich nutze ich die bereits bestellten Bauteile
und behalte ein vollständiges Set der wichtigsten Elektronik als
Reserve.

Sollte sich bei der Montage zeigen, dass die Kabelführung nicht
praktikabel ist oder die langen Kontaktleitungen unzuverlässig
sind, kann ich auf Variante B wechseln. Dafür ist der zweite
ESP32 bereits mitbestellt. Ein zweiter SHT31 wäre auch dann nicht
zwingend erforderlich, da beide Fenster im selben Zimmer liegen.
Die Funk-Fertiglösung verfolge ich nicht weiter, weil ich die
Sensoren im Rahmen des IoT-Moduls selbst integrieren möchte.

Hardwareauswahl und Beschaffung
-------------------------------

Die folgenden Komponenten stammen aus meiner Bestellung Nr. 196350
vom 04.12.2026. Die Spalten für Einsatz und Reserve beziehen sich
auf die gewählte zentrale Variante.

.. list-table:: Bestellte Hardware
   :header-rows: 1
   :widths: 36 13 12 10 10 19

   * - Komponente
     - Artnr.
     - Bestellt
     - Einsatz
     - Reserve
     - Betrag
   * - Breadboard Fullsize
     - 420016
     - 1
     - 1
     - 0
     - CHF 7.90
   * - Dupont-Jumperkabel, 10 cm, 60 Stück
     - 420027
     - 1 Set
     - nach Bedarf
     - Rest
     - CHF 5.90
   * - Magnetischer Tür-/Fensterkontakt
     - 420310
     - 3
     - 2
     - 1
     - CHF 14.70
   * - LIYY-Kabel 2 x 0.25 mm²
     - 420538
     - 10 m
     - nach Mass
     - Rest
     - CHF 9.50
   * - SHT31, wetterfester Temperatur- und Feuchtesensor
     - 421574
     - 2
     - 1
     - 1
     - CHF 55.80
   * - FireBeetle Board ESP32-E mit Buchsenleisten
     - 421926
     - 2
     - 1
     - 1
     - CHF 27.80
   * - Widerstandsset, 600 Stück, 1/4 W, 1 %
     - 425430
     - 1 Set
     - nach Bedarf
     - Rest
     - CHF 12.90
   * - **Summe der Einzelpositionen**
     -
     -
     -
     -
     - **CHF 134.50**

Evaluation der Fertigprodukte
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**FireBeetle ESP32-E:** Das Board von DFRobot bietet WLAN und die
für den Aufbau benötigten digitalen Eingänge sowie I2C. Die bereits
angelöteten Buchsenleisten erleichtern den Anschluss mit Jumperkabeln.
Ich kann ESPHome verwenden und benötige keine eigene Firmware in C++.
Die Pinbelegung ist anhand der Herstellerdokumentation geprüft;
die tatsächlich gelieferte Board-Version wird vor dem Anschluss
nochmals kontrolliert.

**Magnetische Fensterkontakte:** Der bestellte Kontakt ist ein
passiver Schliesser (NO). Laut Produktbeschreibung schliesst er,
wenn sich der Magnet in seiner Nähe befindet. Der Kontakt benötigt
keine eigene Stromversorgung. Mit dem Magneten am Fensterflügel
und dem Kontakt am festen Rahmen kann ich den Fensterzustand über
einen digitalen Eingang erfassen.

**SHT31:** Der ausgewählte Sensor von DFRobot misst Temperatur und
relative Luftfeuchtigkeit. Er unterstützt I2C und kann mit 3.3 V
betrieben werden. Die Händlerangabe zur typischen Temperaturgenauigkeit
beträgt +/- 0.2 °C im Bereich von 0 bis 90 °C. Das wetterfeste Gehäuse
schützt den Sensor, ist für mein Zimmer aber keine zwingende
Anforderung. Die Feuchtigkeitsmessung ist ein zusätzlicher Nutzen.
Der Sensor besitzt bereits eine ungefähr 1 m lange Anschlussleitung.

**Breadboard, Kabel und Widerstände:** Das Breadboard dient dem
Prototypenaufbau. Die kurzen Dupont-Kabel verbinden das Board mit
dem Steckbrett. Das zweiadrige LIYY-Kabel ist für die Verlängerung
der Fensterkontakte vorgesehen, nicht für den vieradrigen I2C-Sensor.
Aus dem Widerstandsset können passende Pull-up-Widerstände für die
Fenstereingänge verwendet werden.

Kosten und Ersatzteilstrategie
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. list-table:: Kosten gemäss Auftragsverlauf
   :header-rows: 1
   :widths: 70 30

   * - Position
     - Betrag
   * - Zwischensumme gemäss Bestellung (netto)
     - CHF 124.42
   * - PostPac Priority
     - CHF 8.23
   * - Mehrwertsteuer (8.1 %)
     - CHF 10.74
   * - **Gesamtsumme gemäss Bestellung**
     - **CHF 143.40**
   * - Ursprüngliche Kostenschätzung
     - CHF 55.00
   * - **Abweichung zur Initialisierung**
     - **CHF 88.40**

.. note::
   Die angezeigten Einzelpositionen ergeben CHF 134.50. Die
   Bestellung weist die Zwischensumme ohne Mehrwertsteuer aus.
   Aus den angezeigten Netto-, Versand- und Steuerbeträgen ergibt
   sich rechnerisch CHF 143.39. Ich übernehme den ausgewiesenen
   Gesamtbetrag von CHF 143.40; die Differenz beträgt einen Rappen.

Die zusätzlichen Kosten entstehen unter anderem durch den
wetterfesten Sensor, das Material für die Verkabelung und die
bewusst eingeplanten Ersatzteile. Ein ESP32, ein SHT31 und ein
Fensterkontakt bleiben bei Variante A als Ersatz zurück. Diese
Ersatzteile entsprechen zusammen CHF 46.70 der angezeigten
Artikelpreise und sind bereits im Gesamtbetrag enthalten.

Ein USB-Netzteil, ein geeignetes USB-Datenkabel, Befestigungsmaterial
und gegebenenfalls Verbindungsklemmen sind nicht auf dieser Bestellung
aufgeführt. Ihre Verfügbarkeit muss vor dem Aufbau geprüft werden.
Allfällige weitere Ausgaben sind in CHF 143.40 nicht enthalten.
Home Assistant, Computer und Smartphone sind bereits vorhanden.

Technisches Gesamtkonzept
-------------------------

Die Sensoren liefern die Informationen aus der realen Welt. Der
ESP32 übernimmt die Erfassung, während Home Assistant für die
Auswertung und das Dashboard zuständig ist. Home Assistant erzeugt
Warnereignisse, welche eine eigene Softwarekomponente über eine
Schnittstelle verarbeitet und über den gewählten Kanal zustellt.
Die Grenzwerte können dadurch geändert werden, ohne die Firmware
auf dem ESP32 neu zu übertragen.

Systemübersicht
~~~~~~~~~~~~~~~

.. plantuml::

   @startuml
   skinparam componentStyle rectangle

   package "Hardware" {
       component "Fensterkontakt 1" as F1
       component "Fensterkontakt 2" as F2
       component "SHT31" as S
       component "ESP32 / ESPHome" as ESP

       F1 --> ESP : GPIO25
       F2 --> ESP : GPIO26
       S --> ESP : I2C
   }

   package "Backend" {
       component "Home Assistant" as HA
       component "Automationslogik" as AUTO
       component "Eigene Software" as API

       HA --> AUTO
       AUTO --> API : Warnereignis / API
   }

   package "Kommunikationsvarianten" {
       component "Mobile App" as APP
       component "Web-App" as WEB
       component "Chatbot" as BOT
   }

   ESP --> HA : WLAN / Native API

   API ..> APP
   API ..> WEB
   API ..> BOT

   note bottom of API
       Mindestens eine Variante
       wird in der Realisierung
       umgesetzt.
   end note

   @enduml

Der ESP32 benötigt für die Erfassung keine Internetverbindung.
Für Home Assistant ist eine funktionierende lokale Netzwerkverbindung
notwendig. Die Zustellung von Push-Benachrichtigungen kann zusätzlich
von der Internetverbindung und den Push-Diensten des Smartphones
abhängen. MQTT und Node-RED sind für die Grundarchitektur nicht
zwingend notwendig; die Schnittstellentechnologie wird anhand des
Softwareprototyps festgelegt.

Verdrahtung und Pinbelegung
~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. list-table:: Geplante Anschlüsse am FireBeetle ESP32-E
   :header-rows: 1
   :widths: 30 30 40

   * - Bauteil / Signal
     - Anschluss am ESP32
     - Funktion
   * - Fensterkontakt 1
     - GPIO25 (D2), GND
     - Digitaler Eingang
   * - Fensterkontakt 2
     - GPIO26 (D3), GND
     - Digitaler Eingang
   * - SHT31 VCC
     - 3V3
     - Versorgung des Sensors
   * - SHT31 GND
     - GND
     - Gemeinsame Masse
   * - SHT31 SDA
     - GPIO21 (SDA)
     - I2C-Datenleitung
   * - SHT31 SCL
     - GPIO22 (SCL)
     - I2C-Taktleitung

.. code-block:: text

   3V3 ----[10 kOhm]----+---- GPIO25
                        |
                  [Kontakt F1]
                        |
                       GND

   3V3 ----[10 kOhm]----+---- GPIO26
                        |
                  [Kontakt F2]
                        |
                       GND

   ESP32                     SHT31
   3V3 ---------------------- VCC
   GND ---------------------- GND
   GPIO21 ------------------- SDA
   GPIO22 ------------------- SCL

Die beiden 10-kOhm-Widerstände sind als externe Pull-ups vorgesehen.
Beim geschlossenen Fenster liegt der Magnet in der Nähe des Kontakts.
Der geschlossene Kontakt zieht den Eingang auf LOW (0). Wird das
Fenster geöffnet, unterbricht der Kontakt die Verbindung zu GND und
der Pull-up zieht den Eingang auf HIGH (1).

.. list-table:: Zustandszuordnung der Fensterkontakte
   :header-rows: 1
   :widths: 25 25 25 25

   * - Fenster
     - Kontakt
     - GPIO
     - Home Assistant
   * - Geschlossen
     - Leitend
     - LOW
     - off / geschlossen
   * - Offen
     - Unterbrochen
     - HIGH
     - on / offen

.. important::
   Die GPIO-Eingänge des ESP32 dürfen nicht mit 5 V beschaltet
   werden. Vor dem Verdrahten wird die USB-Versorgung getrennt.
   Die Aderfarben des SHT31 können je nach Ausführung abweichen.
   Ich kontrolliere daher die Belegung des gelieferten Sensors.
   I2C benötigt Pull-ups an SDA und SCL; vor zusätzlichen Widerständen
   prüfe ich, ob diese im Sensormodul bereits vorhanden sind.

Positionierung und Verkabelung
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Der zentrale ESP32 wird an einem trockenen und gut zugänglichen
Ort zwischen beziehungsweise in der Nähe der beiden Fenster
platziert. Von dort führe ich je eine zweiadrige Leitung zu den
Fensterkontakten. Vor dem Zuschneiden messe ich beide Kabelwege
inklusive Reserve für die Anschlüsse aus. Die Summe soll innerhalb
der bestellten 10 m liegen.

Der SHT31 wird möglichst frei im Raum und nicht unmittelbar neben
Heizung, Fensteröffnung, direktem Sonnenlicht oder dem ESP32 montiert.
Seine vorhandene Anschlussleitung möchte ich nicht unnötig verlängern.

Die Magnetkontakte werden mit lösbarem Befestigungsmaterial montiert.
Dabei muss auch bei gekipptem Fenster der gewünschte offene Zustand
zuverlässig erkannt werden. Das Breadboard bleibt während der
Realisierung ein Prototyp; für einen dauerhaften Betrieb müssen
Verbindungen, Gehäuse und Zugentlastung überprüft werden.

ESPHome-Konzept
---------------

Die ESPHome-Firmware stellt die beiden Fensterzustände und die
Raumklimawerte als Entitäten für Home Assistant bereit. Als
Gerätenamen ist ``smart-window`` vorgesehen.

Der folgende YAML-Ausschnitt beschreibt die geplante Sensoranbindung.
Es handelt sich um einen Entwurf für die Realisierung und noch nicht
um eine auf der bestellten Hardware getestete Konfiguration.

.. code-block:: yaml

   i2c:
     sda: GPIO21
     scl: GPIO22
     scan: true
     frequency: 50kHz

   binary_sensor:
     - platform: gpio
       name: "Fenster 1"
       device_class: window
       pin:
         number: GPIO25
         mode: INPUT
         inverted: false
       filters:
         - delayed_on: 100ms
         - delayed_off: 100ms

     - platform: gpio
       name: "Fenster 2"
       device_class: window
       pin:
         number: GPIO26
         mode: INPUT
         inverted: false
       filters:
         - delayed_on: 100ms
         - delayed_off: 100ms

     - platform: status
       name: "Verbindungsstatus"

   sensor:
     - platform: sht3xd
       address: 0x44
       temperature:
         name: "Raumtemperatur"
       humidity:
         name: "Luftfeuchtigkeit"
       update_interval: 30s

Die Adresse ``0x44`` ist die erwartete Standardadresse des SHT31.
Beim ersten Start wird sie über den I2C-Scan kontrolliert.
Die externe Pull-up-Schaltung muss für diesen YAML-Entwurf vorhanden
sein. Die Filter verhindern kurze Zustandswechsel durch Kontaktprellen.
Die Grundkonfiguration für ESP32, WLAN, Logger, verschlüsselte API
und OTA-Updates wird bei der Realisierung ergänzt und validiert.

Home-Assistant-Konzept
----------------------

Dashboard und Entitäten
~~~~~~~~~~~~~~~~~~~~~~~

Das Dashboard soll auf einen Blick zeigen, ob beide Fenster
geschlossen sind und wie warm es im Zimmer ist. Die folgenden
Namen sind geplant. Die tatsächlichen Entity-IDs werden nach dem
Einbinden des ESPHome-Geräts überprüft.

.. list-table:: Geplante Entitäten und Helfer
   :header-rows: 1
   :widths: 55 45

   * - Entität / Helfer
     - Funktion / Startwert
   * - ``binary_sensor.smart_window_fenster_1``
     - Zustand Fenster 1
   * - ``binary_sensor.smart_window_fenster_2``
     - Zustand Fenster 2
   * - ``sensor.smart_window_raumtemperatur``
     - Temperatur in °C
   * - ``sensor.smart_window_luftfeuchtigkeit``
     - Relative Luftfeuchtigkeit in %
   * - ``binary_sensor.smart_window_verbindungsstatus``
     - Erreichbarkeit des ESPHome-Geräts
   * - ``input_number.smart_window_mindesttemperatur``
     - 22 °C
   * - ``input_number.smart_window_kritische_temperatur``
     - 19 °C
   * - ``input_number.smart_window_warnverzoegerung``
     - 5 Minuten
   * - ``input_number.smart_window_kritische_verzoegerung``
     - 1 Minute
   * - ``input_datetime.smart_window_erinnerungszeit``
     - 21:00 Uhr (nur Uhrzeit)
   * - Zwei Timer und zwei Meldungsmerker
     - Zeitüberwachung und Begrenzung der Warnmeldungen

Als Entwurf für das Dashboard stelle ich mir folgenden Aufbau vor:

.. code-block:: text

   +---------------------------------------------+
   | Smart Window                    Online      |
   +----------------------+----------------------+
   | Fenster 1: Offen     | Fenster 2: Zu        |
   +----------------------+----------------------+
   | Temperatur: 21.4 C   | Feuchtigkeit: 48 %   |
   +----------------------+----------------------+
   | Mindesttemperatur:       22 C               |
   | Kritische Temperatur:    19 C               |
   | Warnverzoegerung:         5 min             |
   | Kritische Verzoegerung:   1 min             |
   | Erinnerung:              21:00              |
   +---------------------------------------------+

Die angezeigten Messwerte sind Beispiele und keine tatsächlichen
Messungen. Optional möchte ich einen Temperaturverlauf ergänzen.

Eigene Softwareintegration und Schnittstellenkonzept
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Die Warnbedingungen und Grenzwerte werden zentral in Home Assistant
verwaltet. Ich möchte die Meldungszustellung nicht auf die Companion
App beschränken, sondern eine eigene Softwarekomponente entwickeln.
Diese soll ein Warnereignis unabhängig vom gewählten Kanal einheitlich
verarbeiten. Dadurch bleibt die Sensorik unverändert, wenn ich später
beispielsweise von einem Chatbot auf eine Web-App wechsle.

.. list-table:: Varianten der eigenen Softwareintegration
   :header-rows: 1
   :widths: 23 27 27 23

   * - Variante
     - Eigene Entwicklung
     - Technische Abhängigkeiten
     - Aufwand (qualitativ)
   * - Mobile App
     - App-Oberfläche, API-Anbindung und Push-Zustellung
     - App-Berechtigungen, Push-Dienst, Betriebssystem
     - Hoch
   * - Web-App / PWA
     - Web-Oberfläche, API-Anbindung und Web Push
     - HTTPS, Browserunterstützung und Berechtigungen
     - Mittel bis hoch
   * - Chatbot
     - Ereignisverarbeitung, Nachrichtenformatierung und Messenger-API;
       optional Statusabfrage über Befehle
     - Bot-Token, Internet und Plattformvorgaben
     - Mittel

Für den Chatbot kommen beispielsweise Telegram, Discord oder
WhatsApp infrage. Telegram und Discord bieten Bot-Schnittstellen;
bei WhatsApp sind die Voraussetzungen der offiziellen Business-API
und mögliche Gebühren vor der Auswahl zu prüfen. Eine reine
Konfiguration eines bestehenden Benachrichtigungsdienstes ohne
selbst programmierten Anteil genügt für A09 und A10 nicht.

Ich entscheide mich im Gesamtkonzept für eine kanalunabhängige
Softwareintegration. Zu Beginn der Realisierung wähle ich mindestens
einen Kanal anhand von API-Zugänglichkeit, Testzustellung,
Sicherheit, laufenden Kosten und verfügbarem Zeitbudget aus und
halte den Entscheid fest. Eine eigene grafische Oberfläche ist
nur bei Wahl einer App beziehungsweise Web-App erforderlich.
Die Companion App bleibt die Rückfalllösung für die Grundfunktionen;
sie ersetzt den Nachweis der eigenen Entwicklung nicht.

Schnittstellendefinition und Datenfluss
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Als Schnittstelle zwischen Home Assistant und meiner Software
kommen die REST-API, die WebSocket-API oder ein authentifizierter
HTTP-Aufruf aus einer Automation infrage. Für einen ersten Prototyp
ist ein Ereignis aus Home Assistant mit anschliessender Verarbeitung
in der eigenen Komponente vorgesehen. Die genaue technische
Anbindung wird nach dem Schnittstellentest festgelegt.

.. code-block:: json

   {
     "event_id": "smart-window-001",
     "type": "temperature_warning",
     "severity": "warning",
     "timestamp": "2026-12-04T21:00:00+01:00",
     "open_windows": ["Fenster 1"],
     "unknown_windows": [],
     "temperature_c": 21.4,
     "threshold_c": 22.0
   }

Dies ist ein Beispiel für das geplante interne Datenformat und
kein bereits empfangenes Ereignis. Die Ereignis-ID dient zur
Erkennung von Duplikaten. Bei fehlenden Messwerten werden diese
als unbekannt übergeben, nicht als Null Grad interpretiert.

Die eigene Software prüft die Daten, bildet daraus eine Meldung
und übergibt diese an den ausgewählten Zustelladapter. Erfolgreiche
API-Aufrufe und Fehler werden ohne Zugangsdaten protokolliert.
Bei vorübergehenden Fehlern sind begrenzte Wiederholungsversuche
vorgesehen.

Eine erfolgreiche API-Antwort bedeutet noch nicht,
dass die Meldung auf dem Smartphone tatsächlich angekommen ist.
Dies prüfe ich separat mit Testmeldungen.

Sequenzdiagramm der Benachrichtigung
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Das folgende Sequenzdiagramm zeigt den geplanten
Kommunikationsablauf von der Erfassung der Sensorwerte
bis zur Benachrichtigung auf meinem Smartphone.
Der konkrete Kommunikationskanal bleibt bewusst offen.

.. plantuml::

   @startuml
   actor Benutzer
   participant "ESP32 / ESPHome" as ESP
   participant "Home Assistant" as HA
   participant "Eigene Software" as SW
   participant "Zustelladapter" as ZA
   participant "Kommunikationskanal" as K

   ESP -> HA : Sensorwerte übertragen
   HA -> HA : Grenzwerte und Timer prüfen

   alt Warnbedingung erfüllt
       HA -> SW : Warnereignis (JSON)
       SW -> SW : Daten validieren
       SW -> SW : Ereignis-ID auf Duplikate prüfen

       alt Gültiges und neues Ereignis
           SW -> ZA : Meldung übergeben
           ZA -> K : Benachrichtigung senden

           alt API-Aufruf erfolgreich
               K --> ZA : Bestätigung
               ZA --> SW : Erfolg
               K ->> Benutzer : Asynchrone Warnmeldung
               SW -> SW : Ereignis protokollieren
           else API-Aufruf fehlgeschlagen
               K --> ZA : Fehlermeldung
               ZA --> SW : Fehlerstatus
               SW -> SW : Fehler protokollieren
               SW -> SW : Wiederholung prüfen
           end
       else Ungültiges oder doppeltes Ereignis
           SW -> SW : Ereignis verwerfen
       end
   end

   @enduml

Durch den Zustelladapter kann ich den Kommunikationskanal
austauschen, ohne die Sensorik oder die Automationslogik
in Home Assistant ändern zu müssen.

Geplanter Nachweis der Projektkomplexität
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Durch die Erweiterung besteht das Projekt nicht nur aus der
Konfiguration eines fertigen IoT-Systems. Ich verbinde eigene
Sensorverdrahtung und Firmware-Konfiguration mit der zentralen
Automationslogik sowie einer selbst programmierten Softwareintegration.
Dabei bearbeite ich Schnittstellen, Datenformate, Authentifizierung,
Fehlerbehandlung und die Zustellung an ein externes Endgerät.
Als Nachweise plane ich eigenen Quellcode, ein Schnittstellenschema,
Testprotokolle und die Demonstration einer durchgängigen Meldung
vom Fenster beziehungsweise Sensor bis zum Smartphone.
Die definitive Einstufung der Projektkomplexität richtet sich
nach den Vorgaben des Moduls und der tatsächlich realisierten Lösung.

Automations- und Benachrichtigungslogik
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Die fachlichen Warnregeln werden in Home Assistant umgesetzt.
Die Zustellung übernimmt die eigene Software über die Schnittstelle.
Die Warnregeln berücksichtigen Änderungen der Fensterzustände, der Temperatur,
der Grenzwerte und der Verzögerungen. Zusätzlich wird beim Start von
Home Assistant eine erneute Zustandsprüfung durchgeführt.

.. list-table:: Regeln für die Benachrichtigungen
   :header-rows: 1
   :widths: 40 60

   * - Bedingung
     - Reaktion
   * - Erinnerungszeit erreicht und mindestens ein Fenster offen
     - Einmalige Abendmeldung mit den offenen Fenstern
   * - Fenster offen und Temperatur unter 22 °C für 5 Minuten
     - Normale Temperaturwarnung
   * - Fenster offen und Temperatur unter 19 °C für 1 Minute
     - Dringlichere Temperaturwarnung; normale Warnung wird danach
       im selben Warnereignis nicht zusätzlich gesendet
   * - Beide Fenster geschlossen
     - Timer und Meldungsmerker zurücksetzen; keine Temperaturwarnung
   * - Temperatur steigt ausreichend an
     - Timer der nicht mehr erfüllten Bedingung abbrechen;
       neues Warnereignis erst nach Erholung zulassen
   * - Sensorwert fehlt oder Grenzwerte sind ungültig
     - Betroffene Temperaturwarnung aussetzen; Fehler anzeigen

Die Tabelle verwendet die Startwerte. Tatsächlich werden die
aktuellen Werte der Home-Assistant-Helfer verwendet. Der kritische
Grenzwert muss unter der Mindesttemperatur liegen. Ungültige
Einstellungen werden angezeigt und die Temperaturwarnung wird
bis zur Korrektur nicht ausgewertet.

Die Zustände der beiden Fenster werden getrennt ausgewertet. Eine
Temperaturwarnung ist auch möglich, wenn nur ein Fenster sicher
als offen erkannt wird und der andere Kontakt nicht verfügbar ist.
Fehlende Zustände werden in der Meldung als unbekannt gekennzeichnet.
Sind beide Zustände unbekannt oder ist keines sicher offen, erfolgt
keine fensterabhängige Warnung aufgrund einer blossen Vermutung.

.. code-block:: text

   Fenster / Temperatur / Einstellung geaendert
                      |
                      v
              Werte auswertbar?
                |            |
              Nein           Ja
                |            |
           Fehlerstatus      v
                     Mindestens ein Fenster offen?
                           |               |
                         Nein              Ja
                           |               |
                    Timer abbrechen        v
                    ggf. zuruecksetzen  Grenzwerte pruefen
                                       /        |        \
                                 kritisch    Warnung   normal
                                    |           |         |
                                 Timer       Timer     Timer der
                                 1 min       5 min     Stufe aus
                                    |           |
                                 Bedingungen beim Ablauf
                                     erneut pruefen
                                           |
                                 Noch nicht gemeldet?
                                           |
                                           v
                                     Warnereignis
                                           |
                                     Eigene Zustellung

Für beide Warnstufen wird bei erstmalig erfüllter Bedingung ein
separater Timer gestartet. Er läuft weiter, solange die Bedingung
ununterbrochen erfüllt bleibt, und wird nicht bei jeder Messung
neu gestartet. Änderungen der jeweiligen Grenzwerte oder
Verzögerungen starten die betroffene Zeitprüfung neu.

Eine bereits gesendete Warnung wird mit einem Merker gespeichert.
Bei einem Temperaturabfall von 22 °C auf unter 19 °C ist eine
Eskalation weiterhin möglich. Wenn die kritische Meldung zuerst
ausgelöst wurde, wird die normale Meldung für das laufende
Warnereignis unterdrückt. Als Rücksetzgrenze ist eine Hysterese von
0.5 °C über der Mindesttemperatur vorgesehen. Sobald beide Fenster
nachweislich geschlossen sind oder diese Erholungsgrenze erreicht
wird, beginnt bei erneutem Unterschreiten ein neues Warnereignis.

Nach einem Neustart von Home Assistant werden die Zeitbedingungen
neu geprüft. Die Meldungsmerker sollen wiederhergestellt werden,
damit ein Neustart nicht unnötig doppelte Meldungen auslöst.
Eine ununterbrochene Unterschreitung während eines Systemausfalls
kann nicht nachgewiesen werden; der Timer startet deshalb neu.

Beispiele für Meldungen
~~~~~~~~~~~~~~~~~~~~~~~

* **Abendliche Erinnerung:** Fenster 1 ist noch offen. Bitte
  überprüfe, ob du das Fenster schliessen möchtest.
* **Temperaturwarnung:** Die Raumtemperatur liegt bei 21.4 °C.
  Fenster 1 und Fenster 2 sind offen.
* **Kritische Temperaturwarnung:** Die Raumtemperatur ist auf
  18.7 °C gesunken. Fenster 2 ist offen. Bitte Fenster überprüfen.
* **Systemstatus:** Smart Window ist seit 2 Minuten nicht erreichbar.
  Die aktuellen Fensterzustände können nicht zuverlässig angezeigt
  werden.

Die kritische Warnung unterscheidet sich durch den Meldungstext.
Eine Umgehung des Lautlosmodus ist nicht Bestandteil des Konzepts.
Die tatsächliche Zustellung wird mit dem ausgewählten eigenen
Kanal auf meinem Smartphone getestet. Die Companion App wird
zusätzlich als Rückfalllösung geprüft.

Beurteilung kritischer Teilsysteme
----------------------------------

.. list-table:: Risiken und technische Massnahmen
   :header-rows: 1
   :widths: 25 35 40

   * - Teilsystem
     - Risiko / Auswirkung
     - Massnahme
   * - Magnetkontakte
     - Falscher Abstand, Kontaktprellen oder Leitungsschaden
     - Ausrichtung kontrollieren, Eingänge entprellen,
       Durchgang und alle Fensterstellungen testen
   * - Kabelwege
     - Lange Leitungen verursachen Störungen oder reichen nicht aus
     - Kabelwege messen, externe Pull-ups und Tests mit voller
       Kabellänge; bei Bedarf Variante B
   * - SHT31 / I2C
     - Falsche Adresse, Busfehler oder verfälschte Temperatur
     - I2C-Scan, kurze Busleitung, Vergleichsmessung im Raum
   * - ESP32 / Versorgung
     - Ausfall unterbricht bei Variante A alle Messwerte
     - Stabile USB-Versorgung, Statusanzeige und Ersatzboard
   * - WLAN / Home Assistant
     - Keine aktuellen Werte oder keine Warnentscheidung
     - Erreichbarkeit und Wiederverbindung testen; ungültige
       Zustände kennzeichnen; bestehende HA-Installation sichern
   * - Automationen
     - Doppelte Meldungen oder fehlerhafte Schwellenwerte
     - Timer, Merker, Hysterese und definierte Testfälle
   * - Smartphone
     - Meldungen werden nicht zugestellt
     - Anmeldung, Berechtigungen und Testmeldung am gewählten
       Kanal prüfen; Companion App als Rückfalllösung
   * - Eigene Software / externe API
     - Fehlerhafte Daten, ungültige Zugangsdaten, Ausfall oder Gebühren
     - Eingaben validieren, Zugangsdaten geschützt speichern,
       begrenzte Wiederholung, Fehlerprotokoll und Kanalauswahl
   * - Beschaffung
     - Lieferverzug oder defekte Hardware
     - Bestellte Ersatzteile nach Wareneingang prüfen und
       bisheriges Unterrichtsboard für Softwaretests nutzen

Ein Leitungsbruch am Fensterkontakt entspricht elektrisch einem
geöffneten Kontakt und lässt sich in diesem einfachen Aufbau nicht
von einem offenen Fenster unterscheiden. Ein Kurzschluss nach GND
kann umgekehrt ein geschlossenes Fenster vortäuschen. Diese Grenzen
sind für mein Projekt akzeptabel, da Smart Window eine persönliche
Erinnerungshilfe und keine Sicherheitsanlage ist.

Bei einem Ausfall des ESP32 können keine aktuellen Sensorwerte
übertragen werden. Home Assistant soll die betroffenen Entitäten
als nicht verfügbar darstellen und nach 2 Minuten eine einmalige
Störungsmeldung auslösen, sofern Home Assistant und der
Benachrichtigungsdienst selbst erreichbar sind. Ein vollständiger
Ausfall von Home Assistant kann durch dessen eigene Automation
nicht gemeldet werden. Auch die Ersatzhardware bietet keine
unterbrechungsfreie Umschaltung.

Machbarkeit und Prototyp
------------------------

Die grundlegende Machbarkeit der gewählten Architektur lässt sich
bereits anhand meiner bisherigen Portfolioarbeiten beurteilen.
Im Unterricht habe ich ESPHome installiert, einen ESP32 geflasht,
über WLAN erreicht und erfolgreich in Home Assistant eingebunden.
Eine Automation mit Temperaturwerten und mehreren Alarmstufen habe
ich ebenfalls erstellt und deren Ausführung im Trace dokumentiert.

.. list-table:: Stand des Machbarkeitsnachweises am 04.12.2026
   :header-rows: 1
   :widths: 38 29 33

   * - Teilfunktion
     - Stand
     - Nachweis
   * - Home Assistant verfügbar
     - Bereits nachgewiesen
     - :doc:`../Homeassistant/Portfolio_HA_installiert`
   * - ESP32 mit ESPHome und WLAN erreichbar
     - Bereits nachgewiesen am Unterrichtsboard
     - :doc:`../ESP_Home/Screenshot_ESP_Webserver`
   * - Sensorwerte über native API in Home Assistant
     - Bereits nachgewiesen am Unterrichtsboard
     - :doc:`../Homeassistant/Screenshot_ESP_HA_Connected`
   * - Serverseitige Temperatur-/Alarmstufenlogik
     - Ausführung nachgewiesen, nicht alle Kombinationen getestet
     - :doc:`../Homeassistant/Automatisation_erstellt`
   * - FireBeetle, SHT31 und zwei Fensterkontakte
     - Technisch anhand der Produktdaten beurteilt
     - Pinbelegung und Verdrahtungsentwurf
   * - Gesamtsystem mit bestellter Hardware
     - Praktischer Nachweis noch offen
     - Prototyp und Testfälle der Realisierung
   * - Meldungen am Smartphone
     - Noch zu prüfen
     - Testmeldung und Automationsnachweis
   * - Eigene API-basierte Softwareintegration
     - Praktischer Nachweis noch offen
     - Schnittstellenprototyp und Testzustellung am gewählten Kanal

.. important::
   Die bisherigen Arbeiten belegen wichtige Teilfunktionen der
   Architektur, aber noch keinen erfolgreichen Test des gesamten
   Smart-Window-Systems. Die Hardware ist am 04.12.2026 bestellt;
   ein Wareneingang und Funktionstest sind nicht dokumentiert.
   Der vollständige praktische Machbarkeitsnachweis muss deshalb
   noch mit dem konkreten Aufbau erbracht werden.

Für den ersten Prototyp baue ich die Schaltung auf dem Breadboard
auf. Ich prüfe die beiden Fensterkontakte zunächst mit kurzen
Leitungen, kontrolliere danach den I2C-Scan und die Messwerte und
integriere das Gerät in Home Assistant. Erst anschliessend teste
ich die vorgesehenen Kabellängen und die reale Fensterposition.
Die Ergebnisse dokumentiere ich mit Fotos, ESPHome-Logs,
Screenshots des Dashboards und Automations-Traces.

Unabhängig von der Hardwarelieferung kann ich ein simuliertes
Warnereignis in Home Assistant erzeugen und damit die eigene
Software testen. Vor dem endgültigen Entscheid überprüfe ich
API-Zugang, Verarbeitung eines Beispielereignisses und die
Zustellung an mein Smartphone. Dieser Prototyp ist noch nicht
als erfolgreich nachgewiesen.

Testkonzept
-----------

Die Tests dienen sowohl dem Machbarkeitsnachweis als auch der
Abnahme der Anforderungen. Die Tabelle enthält die geplanten
Soll-Ergebnisse. Die Ist-Ergebnisse werden in der Realisierung
mit Datum und dem jeweiligen Nachweis festgehalten.

.. list-table:: Geplante Funktionstests
   :header-rows: 1
   :widths: 10 34 44 12

   * - Test
     - Durchführung
     - Soll-Ergebnis
     - Status
   * - T01
     - Beide Fenster einzeln öffnen, kippen und schliessen;
       alle vier Kombinationen prüfen (A01)
     - Korrekte, unabhängige Zustände innerhalb von 5 Sekunden
     - Offen
   * - T02
     - Kontakte mit endgültiger Kabellänge wiederholt betätigen (A01)
     - Keine unbeabsichtigten Zustandswechsel bei ruhenden Fenstern
     - Offen
   * - T03
     - I2C-Scan und 10 Minuten Raumklimamessung;
       Vergleich mit vorhandenem Thermometer, falls verfügbar (A02)
     - Temperatur und Feuchtigkeit erscheinen alle ca. 30 Sekunden;
       Temperaturabweichung zum Vergleichswert höchstens 1 °C
       bei vergleichbarer Position und stabiler Umgebung
     - Offen
   * - T04
     - Abendzeit auf Testzeit setzen; alle Fensterkombinationen (A03)
     - Nur bei offenem Fenster eine Meldung mit richtiger Bezeichnung
     - Offen
   * - T05
     - Bei offenem Fenster Mindestwert über aktuelle Temperatur
       setzen; mindestens 5 Minuten warten (A04)
     - Eine normale Warnung, nicht vor Ablauf der Verzögerung
     - Offen
   * - T06
     - Warnbedingung vor Ablauf unterbrechen (A04)
     - Timer wird abgebrochen, keine Warnmeldung
     - Offen
   * - T07
     - Kritischen Grenzwert über aktuelle Temperatur setzen (A05)
     - Kritische Meldung nach 1 Minute; Eskalation funktioniert
     - Offen
   * - T08
     - Temperaturbedingung länger aufrechterhalten; Erholung und
       erneutes Auslösen prüfen (A06)
     - Keine Duplikate; neues Ereignis löst wieder eine Meldung aus
     - Offen
   * - T09
     - Beide Fenster bei zu tiefer Temperatur schliessen (A04–A06)
     - Keine weiteren fensterabhängigen Warnungen
     - Offen
   * - T10
     - Helfer im Dashboard ändern; kritischen Wert >= Mindestwert
       einstellen (A07, A08)
     - Gültige Werte wirken ohne Flashen; ungültige Konfiguration
       wird angezeigt und nicht für Temperaturwarnungen genutzt
     - Offen
   * - T11
     - ESP32 vom WLAN bzw. der Versorgung trennen und wieder verbinden (A08)
     - Nicht verfügbar statt falscher Zustände; Störungsmeldung nach
       2 Minuten; nach Wiederverbindung erneute Zustandsprüfung
     - Offen
   * - T12
     - SHT31 bei getrenntem Strom abstecken, neu starten (A08)
     - Keine Temperaturwarnung aufgrund fehlender Werte;
       Fensterzustände bleiben auswertbar
     - Offen
   * - T13
     - Home Assistant während eines Warnereignisses neu starten (A06, A08)
     - Zeitbedingungen werden neu bewertet; keine unnötigen Duplikate
     - Offen
   * - T14
     - Hauptboard durch vorbereitetes Ersatzboard ersetzen (A01–A08)
     - Firmware, Entitäten und Warnfunktion nach Wiederanbindung
       wiederherstellbar; keine parallelen Geräte mit gleichem Namen
     - Offen
   * - T15
     - Beispielereignis über die gewählte API verarbeiten (A09, A10)
     - Eigener Quellcode verarbeitet die Daten und erzeugt
       eine Meldung mit Fensterbezeichnung und Warnstufe
     - Offen
   * - T16
     - Abendmeldung, normale und kritische Warnung auslösen (A09)
     - Alle drei Meldungstypen treffen am gewählten Kanal auf
       dem Smartphone ein; Zustellung wird dokumentiert
     - Offen
   * - T17
     - Ungültige Daten, doppelte Ereignis-ID und API-Ausfall prüfen (A10)
     - Fehler werden protokolliert, Duplikate vermieden und
       Wiederholungen begrenzt; keine Zugangsdaten im Log
     - Offen
   * - T18
     - Eigenen Kanal deaktivieren und Rückfalllösung aktivieren (A09, A10)
     - Companion App erhält Testmeldung; Sensorik und Warnlogik
       bleiben unverändert
     - Offen

Für die Temperaturwarnungen verwende ich zunächst veränderte
Grenzwerte in Home Assistant, statt das Zimmer tatsächlich stark
abzukühlen. Dadurch kann ich die Bedingungen kontrolliert testen.
Nach Abschluss stelle ich die vorgesehenen Startwerte wieder her.
Die Temperatur-Vergleichsmessung ist eine Plausibilitätskontrolle
und keine Kalibrierung unter Laborbedingungen.

Die Abnahme ist vorgesehen, wenn die Anforderungen A01 bis
A10 erfüllt, die relevanten Tests dokumentiert und die
Benachrichtigungen über den gewählten eigenen Kanal auf dem
Smartphone nachgewiesen sind. Die Rückfalllösung ermöglicht den
Weiterbetrieb der Grundfunktionen, ersetzt jedoch nicht A09 und A10.
Offene oder fehlgeschlagene Tests werden mit Massnahme dokumentiert.

Einführungs- und Betriebskonzept
--------------------------------

Die Einführung erfolgt schrittweise in meinem Zimmer. Dadurch
kann ich Fehler zunächst auf dem Breadboard eingrenzen und muss
nicht gleichzeitig die Montage und die Software überprüfen.

#. Wareneingang kontrollieren und die bestellten Komponenten
   auf Vollständigkeit prüfen. Ersatzteile separat kennzeichnen.
#. Home-Assistant-Konfiguration sichern und benötigte Software
   sowie USB-Versorgung und Befestigungsmaterial prüfen.
#. ESPHome-Projekt erstellen, Firmware validieren und per USB
   auf den FireBeetle übertragen.
#. Fensterkontakte und SHT31 auf dem Breadboard anschliessen,
   Sensorwerte prüfen und ESPHome-Gerät in Home Assistant einbinden.
#. Dashboard, Helfer, Timer und Benachrichtigungen einrichten.
#. Schnittstellenprototyp testen, Kanal auswählen, eigene Software
   entwickeln und mit Home Assistant verbinden. Rückfalllösung prüfen.
#. Kabelwege ausmessen, Sensoren montieren und die Verbindung
   über die endgültigen Leitungen testen.
#. Alle relevanten Testfälle durchführen und dokumentieren.
   Anschliessend die Standardwerte wiederherstellen.
#. Das System im Alltag beobachten und Fehler beziehungsweise
   Verbesserungsmöglichkeiten festhalten.

Für den Betrieb bin ich selbst verantwortlich. Ich kontrolliere
bei Bedarf den Verbindungsstatus, halte die Firmware und die
Konfiguration gesichert und kann die Automationen jederzeit
in Home Assistant deaktivieren.

Migration und Wiederherstellung
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Da bisher kein Smart-Window-System existiert, ist keine Migration
von Altdaten erforderlich. Die bestehende Home-Assistant-Installation
bleibt erhalten und wird lediglich um neue Entitäten, Helfer,
Automationen, das Dashboard und die eigene Software erweitert.
Die Konfiguration und der Quellcode der eigenen Komponente werden
getrennt gesichert; Zugangsdaten werden bei einer Wiederherstellung
über die geschützte Konfiguration erneut bereitgestellt.

Falls der zentrale ESP32 ausfällt, trenne ich ihn von der Versorgung,
übertrage die gesicherte Konfiguration auf das Ersatzboard und
schliesse die Sensoren anhand der dokumentierten Pinbelegung an.
Anschliessend prüfe ich, ob Home Assistant das Ersatzgerät korrekt
zuordnet. Falls sich Entity-IDs ändern, müssen die Referenzen in
Dashboard und Automationen angepasst werden. Das alte Board darf
nicht gleichzeitig mit identischem Gerätenamen betrieben werden.

Beim Wechsel zu zwei ESP32 erhält jedes Board einen eindeutigen
Gerätenamen. Die logischen Fensterbezeichnungen bleiben bestehen;
Home Assistant wird auf die entsprechenden Entitäten umgestellt.
Die vorhandenen Regeln und Grenzwerte sollen unverändert bleiben.

Bei Problemen während der Einführung kann ich die neuen Automationen
deaktivieren und bei Bedarf die zuvor gesicherte Konfiguration
wiederherstellen. Die Fenster und die Heizung bleiben unabhängig
vom IoT-System manuell bedienbar.

Zeitplan und Personenaufwand
----------------------------

Die Abgabetermine übernehme ich aus meinem Initialisierungsbericht.
Die internen Arbeitspakete sind meine Planung für die verbleibende
Projektzeit. Die Lieferung ist eine Abhängigkeit und kein
bestätigter Termin.

.. list-table:: Geplante Arbeitspakete
   :header-rows: 1
   :widths: 23 48 13 16

   * - Zeitraum
     - Arbeitspaket / Ergebnis
     - Aufwand
     - Status
   * - Bis 13.11.2026
     - Initialisierungsbericht
     - 2 h
     - Dokumentiert
   * - Bis 04.12.2026
     - Hardwareauswahl, Bestellung und Konzept (09I)
     - 3 h
     - Konzept erstellt
   * - 05.–09.12.2026
     - Wareneingang nach Verfügbarkeit, Kabelwege und Prototyp
     - 3 h
     - Geplant
   * - 08.–11.12.2026
     - ESPHome-Firmware, Sensoranbindung und Verbindung
     - 3 h
     - Geplant
   * - 11.–14.12.2026
     - Dashboard, Helfer und Automationen
     - 4 h
     - Geplant
   * - 06.–10.12.2026
     - Schnittstellenprototyp und Entscheid über den Kanal
     - 2 h
     - Geplant
   * - 10.–16.12.2026
     - Eigene Softwareintegration und Zustelladapter
     - 6 h
     - Geplant
   * - 14.–17.12.2026
     - Montage, Funktionstests und Fehlerbehebung
     - 3 h
     - Geplant
   * - 17.–18.12.2026
     - Realisierungsbericht und Nachweise (09A)
     - 2 h
     - Geplant
   * - 19.12.2026–15.01.2027
     - Präsentation vorbereiten und abgeben (10B)
     - 1 h
     - Geplant
   * - Bis 22.01.2027
     - Komplexitätsnachweis (10B)
     - 1 h
     - Geplant
   * - **Gesamtaufwand**
     - Inklusive Initialisierung und Konzept
     - **30 h**
     - Geschätzt

Zusätzlich plane ich bei Bedarf 3 Stunden Reserve für Fehlerbehebung
ein. Damit ergibt sich ein Planungsrahmen von 33 Stunden. Der
ursprünglich geschätzte Aufwand betrug 21 Stunden. Die Zeitangaben
sind Planwerte und keine bereits geleisteten oder erfassten Stunden.

.. code-block:: text

   Arbeitspaket          04.12.  05-09  10-14  15-18  Jan.
   -------------------------------------------------------
   Konzept                 X
   Beschaffung/Prototyp            XXX
   ESPHome                         XX     XX
   Home Assistant                         XXX
   Schnittstellenprototyp          XX
   Eigene Software                        XXX    XX
   Montage und Tests                      XX     XX
   Realisierungsbericht                          XX
   Praesentation/Komplexitaet                         XXX

Bei einem Lieferverzug kann ich die Dashboard-Helfer und die
Automationslogik zunächst mit dem Unterrichtsboard oder simulierten
Entitäten vorbereiten. Die physischen Funktionstests bleiben in
jedem Fall Voraussetzung für die Abnahme des Gesamtsystems.

Fazit und Konzeptfreigabe
-------------------------

Mit der gewählten zentralen ESP32-Variante kann ich die beiden
Fenster und das Raumklima mit überschaubarem Aufwand überwachen.
Home Assistant übernimmt die eigentliche Entscheidungslogik und
ermöglicht mir, Grenzwerte später ohne Änderung der Firmware
anzupassen. Durch die zusätzlich bestellten Komponenten habe ich
für die wichtigsten Hardwareteile eine Reserve und bei Bedarf
auch die Möglichkeit, auf einen Aufbau mit zwei ESP32 zu wechseln.

Die eigene Softwareintegration erhöht den geplanten Eigenanteil.
Der konkrete Kanal bleibt bis zum Schnittstellenprototyp offen,
während die Schnittstellenanforderungen und der Zustellnachweis
verbindlich festgelegt sind. Der geschätzte Zusatzaufwand beträgt
8 Stunden; bei einer aufwendigeren App kann er höher ausfallen.
Mögliche Dienstgebühren sind noch nicht in den Hardwarekosten
enthalten und werden vor der Kanalauswahl geprüft.

Die bisherigen Unterrichtsarbeiten und die geprüften technischen
Eigenschaften der Bauteile sprechen für die Realisierbarkeit.
Der praktische Nachweis des vollständigen Systems ist noch offen
und wird mit dem geplanten Prototyp und den definierten Tests
in der Realisierung erbracht.

Das Konzept dient als Entscheidungsgrundlage für die Freigabe durch
Thomas Staub. Die Erweiterung des Projektumfangs um die eigene
Softwareintegration wird mit dieser Konzeptfreigabe beantragt;
der Initialisierungsbericht bleibt als ursprünglicher Stand erhalten.
Die Mehrkosten gegenüber der Initialisierung, die
noch zu prüfende Montage und der offene praktische
Machbarkeitsnachweis werden dabei transparent ausgewiesen.

**Freigabestatus:** Ausstehend

Quellen
-------

* :doc:`Initialisierung` – Projektziele, Rahmenbedingungen und Termine
* Eigener Auftragsverlauf Nr. 196350 vom 04.12.2026
* `DFRobot – FireBeetle ESP32-E mit Buchsenleisten <https://wiki.dfrobot.com/dfr0654-f/>`_
* `Bastelgarage – Magnetischer Tür-/Fensterkontakt (420310) <https://www.bastelgarage.ch/schalter-taster/magnetischer-tur-fenster-kontakt>`_
* `Bastelgarage – SHT31 (421574) <https://www.bastelgarage.ch/temperatur/sht31-wetterfester-temperatur-und-feuchtesensor>`_
* `ESPHome – GPIO Binary Sensor <https://esphome.io/components/binary_sensor/gpio/>`_
* `ESPHome – SHT3X-D Temperature and Humidity Sensor <https://esphome.io/components/sensor/sht3xd/>`_

* `Home Assistant – REST API <https://developers.home-assistant.io/docs/api/rest/>`_
* `Home Assistant – WebSocket API <https://developers.home-assistant.io/docs/api/websocket/>`_
* `Telegram – Bot API <https://core.telegram.org/bots/api>`_
* `Discord – Webhooks <https://support.discord.com/hc/de/articles/228383668-Einf%C3%BChrung-in-Webhooks>`_
* `WhatsApp – Business Platform <https://developers.facebook.com/documentation/business-messaging/whatsapp/overview/>`_
