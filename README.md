# HomeDash · E-Ink für Home Assistant

<p align="center">
  <img src="docs/homedash-ascii.svg" width="344" alt="HomeDash E-Ink mit Wetter und Kalender als ASCII-Vorschau">
</p>

Wetter, Vier-Tage-Vorschau, Sonnenzeiten und bis zu drei Termine auf einem 7,5-Zoll-E-Paper im Hochformat. Home Assistant liefert die Daten, ein ESP32 zeichnet die Anzeige. Der gezeigte Aufbau steckt mit 3D-gedrucktem Displayhalter, Standfuß und Akkuhalter in einem IKEA RÖDALM-Rahmen. Die STL-/STEP-Dateien und die Aufbauunterlagen gehören zum Printables-Modell.

[Hardware](#1-hardware-anschließen) · [Home Assistant](#2-home-assistant-vorbereiten) · [ESPHome](#3-esphome-einrichten) · [Flashen](#4-flashen-und-verbinden) · [Akkubetrieb](#optionaler-akkubetrieb) · [Fehlersuche](#fehlersuche)

## 1. Hardware anschließen

Der RÖDALM-Aufbau verwendet ein **Waveshare e-Paper ESP32 Driver Board Rev 3** mit ESP32-WROOM-32E und ein Waveshare **7,5″ (B) V3**-Panel mit 800 × 480 Pixeln. Das Panel kann Rot, Schwarz und Weiß darstellen. Die Firmware nutzt den Schwarzweiß-Treiber `7.50in-bV3`. Prüfe vorab die Modellrevision des Panels. [ESPHome-Treiberdokumentation](https://esphome.io/components/display/waveshare_epaper/)

1. Trenne USB und Akku. Verbinde das Panel über das Flachbandkabel und die passende Adapterplatine mit dem FPC-Anschluss des Waveshare-Boards. Beachte die Ausrichtung der Kontakte und verriegele die Steckverbinder. [Waveshare-Board-Dokumentation](https://www.waveshare.com/wiki/E-Paper_ESP32_Driver_Board)
2. Für die Erstinstallation genügt ein USB-Datenkabel am Waveshare-Board. Die SPI-Signale sind auf diesem Board intern verdrahtet. Die Tabelle zeigt die Zuordnung in der Firmware.

| Display-Signal | Interner ESP32-GPIO |
| --- | --- |
| CLK / SCK | GPIO13 |
| DIN / MOSI | GPIO14 |
| CS | GPIO15 |
| DC | GPIO27 |
| BUSY | GPIO25 |
| RST | GPIO26 |

Der Akkuaufbau verwendet zusätzlich ein **Adafruit BQ25185**-Ladeboard mit 3,3-V-Regler und einen **Adafruit MAX17048**-Akkumonitor. Dessen I²C-Signale liegen auf SDA = GPIO21 und SCL = GPIO22. Für die Stromversorgung und den LiPo-Anschluss gelten die Anschlussbezeichnungen der tatsächlichen Platinen. [Adafruit BQ25185 Pinout](https://learn.adafruit.com/adafruit-bq25185-usb-dc-solar-charger-with-3-3v-buck-board/pinouts) · [Adafruit MAX17048 Pinout](https://learn.adafruit.com/adafruit-max17048-lipoly-liion-fuel-gauge-and-battery-monitor/pinouts)

## 2. Home Assistant vorbereiten

1. Suche unter **Entwicklerwerkzeuge → Zustände** deine `weather.*`-Entität. Der Anbieter muss Tagesprognosen unterstützen. Prüfe bei Bedarf unter **Entwicklerwerkzeuge → Aktionen** die Aktion `weather.get_forecasts` mit `type: daily`. [Wetter-Integration](https://www.home-assistant.io/integrations/weather/)
2. Kopiere [das Home-Assistant-Template](home-assistant/homedash.yaml) nach `/config/templates/homedash.yaml`. Ändere dort `weather_entity: weather.forecast_home` auf deine Entität.
3. Wenn du Termine möchtest, ersetze `calendar_entities: []` durch eine YAML-Liste mit deinen `calendar.*`-Entitäten. Das Template sortiert die Termine für die kommenden sieben Kalendertage und zeigt bis zu drei davon an. [Kalender-Integration](https://www.home-assistant.io/integrations/calendar/)
4. Binde den Ordner in deiner `/config/configuration.yaml` ein.

   ```yaml
   template: !include_dir_merge_list templates/
   ```

   Wenn du dieses Include bereits nutzt, reicht das Kopieren der Datei. Wenn du schon eine `template:`-Liste direkt in der `configuration.yaml` hast, ergänze dort die zwei Listeneinträge aus der Datei. Bei einem bestehenden `!include` füge sie in die eingebundene Liste ein. [Home-Assistant-Dokumentation zu Templates](https://www.home-assistant.io/integrations/template/)
5. Prüfe die Konfiguration, starte Home Assistant neu und suche in **Entwicklerwerkzeuge → Zustände** nach `sensor.homedash_weather` und `sensor.homedash_calendar`. Dort siehst du die Attribute für das Display. Prüfe bei fehlenden Sonnenzeiten die Standort- und Zeitzoneneinstellungen von Home Assistant und ob `sun.sun` vorhanden ist.

## 3. ESPHome einrichten

1. Installiere **ESPHome Device Builder** aus dem App-Store von Home Assistant und starte die App. Für Home Assistant Container kannst du ESPHome separat betreiben. [ESPHome-Installation](https://esphome.io/install/) · [Erste Schritte](https://esphome.io/install/getting-started/)
2. Lege [`esphome/homedash.yaml`](esphome/homedash.yaml) im Konfigurationsordner von ESPHome ab. Bei der Home-Assistant-App ist das üblicherweise `/config/esphome/`. In einer separaten ESPHome-Installation ist es der Ordner, aus dem ESPHome deine Geräte-YAML liest.
3. Lege im selben Ordner `secrets.yaml` an oder ergänze eine vorhandene Datei. Das ist neben `homedash.yaml` die einzige Datei für ESPHome. Die zweite `homedash.yaml` im Repository ist das Home-Assistant-Template aus Schritt 2.

   ```yaml
   wifi_ssid: "DEIN_WLAN"
   wifi_password: "DEIN_WLAN_PASSWORT"
   homedash_api_key: "DEIN_BASE64_API_SCHLUESSEL"
   homedash_ota_password: "DEIN_OTA_PASSWORT"
   ```

   Mit Python kannst du die beiden Geräte-Zugangsdaten lokal erzeugen.

   ```sh
   python -c "import secrets,base64; print(base64.b64encode(secrets.token_bytes(32)).decode()); print(secrets.token_hex(24))"
   ```

   Die erste Zeile gehört zu `homedash_api_key`, die zweite zu `homedash_ota_password`. Die echte `secrets.yaml` bleibt lokal.

| Einstellung | Wo? | Wann ändern? |
| --- | --- | --- |
| Wetter- und Kalenderquellen | Home-Assistant-Template | Wetter-Entität eintragen, Kalender nach Bedarf |
| `device_name`, `friendly_name` | ESPHome → `substitutions` | Bei einem weiteren Rahmen oder für einen eigenen Gerätenamen |
| `weather_data_entity`, `calendar_data_entity` | ESPHome → `substitutions` | Wenn Home Assistant andere IDs für die beiden Template-Sensoren vergeben hat |
| `display_model`, GPIOs, `esp32.board` | ESPHome-YAML | Wenn deine Hardware abweicht. Bei anderer Auflösung braucht auch das Layout Anpassungen |
| `temperature_unit` | ESPHome → `substitutions` | Muss zur Einheit der Wetter-Entität passen. Die Einstellung ändert das Symbol |
| `refresh_interval` | ESPHome → `substitutions` | Standardmäßig wird alle 30 Minuten neu gezeichnet |

Beim ersten Build lädt ESPHome Nunito und Material Design Icons herunter. Der Build-Rechner braucht dafür Internetzugriff.

## 4. Flashen und verbinden

1. Wähle im ESPHome Device Builder beim Gerät **Validate**, dann **Install**. Verbinde den ESP32 über USB mit dem Rechner, an dem du flashst. Wenn der Browser die serielle Verbindung unterstützt, kannst du direkt darüber installieren. Alternativ lade die Firmware über **Manual download** herunter und flashe sie per [ESPHome Web](https://web.esphome.io/). [ESPHome-Erstinstallation](https://esphome.io/install/getting-started/)
2. Sobald sich der ESP32 mit dem WLAN verbunden hat, füge ihn in Home Assistant unter **Einstellungen → Geräte & Dienste** über die **ESPHome**-Integration hinzu. Falls er nicht automatisch erscheint, verwende seine IP-Adresse und den API-Schlüssel aus `secrets.yaml`. [Home-Assistant-Integration für ESPHome](https://www.home-assistant.io/integrations/esphome/)
3. Drücke auf der Geräteseite **Display aktualisieren**. Spätere Änderungen kannst du vom Device Builder aus drahtlos einspielen, solange der ESP erreichbar ist.

## Optionaler Akkubetrieb

Alle Optionen stehen direkt in [`esphome/homedash.yaml`](esphome/homedash.yaml).

- **Akkuanzeige** – Entferne die Kommentarzeichen im markierten `i2c:`-Block und beim `max17048`-Eintrag unter `sensor:`. Lass die Einrückung erhalten. Dafür brauchst du ESPHome ab 2026.11. [ESPHome MAX17048](https://esphome.io/components/sensor/max17048/)
- **Deep Sleep** – Lege in Home Assistant den Schalter-Helfer `input_boolean.homedash_keep_awake` an. Aktiviere in der Geräte-YAML die markierten Blöcke `deep_sleep:`, `binary_sensor:` und den `sleep_when_ready`-Ablauf unter `script:` und seinen Aufruf unter `on_boot`. Bei ausgeschaltetem Helfer bleibt der ESP ab Start mindestens zwei Minuten wach und schläft danach 60 Minuten. Schalte den Helfer vor einem OTA-Update ein. Ein schlafender ESP empfängt die Änderung beim nächsten Aufwachen. [ESPHome Deep Sleep](https://esphome.io/components/deep_sleep/)

## Fehlersuche

| Symptom | Was prüfen? |
| --- | --- |
| Display bleibt leer | Prüfe VCC, GND, den Sitz des Flachbandkabels, Panelrevision und die GPIOs. Bei BUSY- oder Reset-Fehlern folge der Treiberdoku für genau dein Modell. |
| „Warte auf Home Assistant“ | Prüfe WLAN, ESPHome-Integration und API-Schlüssel. Drücke nach der Kopplung **Display aktualisieren**. |
| Wetter oder Tageswerte zeigen Striche | Prüfe die Attribute in `sensor.homedash_weather`. Manche Anbieter liefern weniger als vier Folgetage oder kein Tagesminimum. |
| „Keine Termine“ | Prüfe die Kalenderliste und rufe `calendar.get_events` unter **Entwicklerwerkzeuge → Aktionen** für eine der Entitäten auf. |
| USB-Port fehlt | Prüfe das Datenkabel und teste einen anderen USB-Port. Manche Boards brauchen beim Verbindungsaufbau die BOOT-Taste. |

## Lizenz

Die Software und Dokumentation in diesem Repository stehen unter der [MIT-Lizenz](LICENSE). Für die 3D-Druckdateien gilt die Lizenz am Printables-Modell.
