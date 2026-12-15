.. _smart-window-dev-workflows:

Entwickler-Workflows – Smart Window
===================================

Firmware nach einer YAML-Änderung aktualisieren
-----------------------------------------------

Alle Befehle werden in PowerShell im technischen Repository
``smart-window`` ausgeführt. Der ESPHome-Container muss laufen.

1. YAML anpassen und speichern
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Die gewünschte Quelldatei unter ``esphome/`` im Editor bearbeiten:
``smart-window-01.yaml`` oder ``smart-window-02.yaml``.

2. YAML in das Laufzeitverzeichnis kopieren
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Nach jeder Änderung muss die betroffene YAML-Datei nach
``data/esphome/`` kopiert werden, da Docker dieses Verzeichnis als
``/config`` verwendet.

**Smart Window 01**

.. code-block:: powershell

   Copy-Item esphome/smart-window-01.yaml data/esphome/smart-window-01.yaml -Force -ErrorAction Stop

**Smart Window 02**

.. code-block:: powershell

   Copy-Item esphome/smart-window-02.yaml data/esphome/smart-window-02.yaml -Force -ErrorAction Stop

3. Firmware kompilieren
~~~~~~~~~~~~~~~~~~~~~~~

**Smart Window 01**

.. code-block:: powershell

   docker compose exec esphome esphome compile /config/smart-window-01.yaml

**Smart Window 02**

.. code-block:: powershell

   docker compose exec esphome esphome compile /config/smart-window-02.yaml

Die Kompilierung prüft die Konfiguration und erstellt die Firmware.
Nur nach erfolgreicher Kompilierung mit dem Upload fortfahren.

4. Firmware per OTA installieren
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Der entsprechende FireBeetle muss eingeschaltet und über WLAN erreichbar sein.

**Smart Window 01**

.. code-block:: powershell

   docker compose exec esphome esphome upload /config/smart-window-01.yaml --device smart-window-01.local

**Smart Window 02**

.. code-block:: powershell

   docker compose exec esphome esphome upload /config/smart-window-02.yaml --device smart-window-02.local

Falls der Hostname nicht aufgelöst wird, kann stattdessen die aktuelle
IP-Adresse des jeweiligen Geräts verwendet werden.

.. note::

   Erst der OTA-Upload installiert die neue Firmware auf dem FireBeetle.
   Die Kompilierung allein ändert die laufende Firmware nicht.
