# HomeDash · E-Ink für Home Assistant

```text
         ╭────────────────────────────────╮
         │ ╭────────────────────────────╮ │
         │ │          HOMEDASH          │ │
         │ │          13.12.2026        │ │
         │ │                            │ │
         │ │     \ | /                  │ │
         │ │   ── (●) ──     6 °C       │ │
         │ │     / | \    Heute 8 / 2   │ │
         │ │                            │ │
         │ │   Mo     Di     Mi    Do   │ │
         │ │   7°     5°     6°    8°   │ │
         │ │                            │ │
         │ │     Sonne  08:04 / 16:25   │ │
         │ │  ────────────────────────  │ │
         │ │          KALENDER          │ │
         │ │  14.12. - Pflanzen gießen  │ │
         │ │                            │ │
         │ │  WLAN       Stand 09:30    │ │
         │ ╰────────────────────────────╯ │
         ╰────────────────────────────────╯
```

Wetter, Vier-Tage-Vorschau, Sonnenzeiten und bis zu drei Termine auf einem 7,5-Zoll-E-Paper im Hochformat. Home Assistant liefert die Daten, ein ESP32 zeichnet die Anzeige.

[Hardware](#1-hardware-anschließen) · [Home Assistant](#2-home-assistant-vorbereiten) · [ESPHome](#3-esphome-einrichten) · [Flashen](#4-flashen-und-verbinden) · [Akkubetrieb](#optionaler-akkubetrieb) · [Fehlersuche](#fehlersuche)

## 1. Hardware anschließen

Die Vorlage verwendet ein klassisches ESP32-Board (`esp32dev`) und ein Waveshare 7.5″ E-Paper **(B) V3** mit 800 × 480 Pixeln und passender SPI-Treiberplatine. Der ausgewählte ESPHome-Treiber rendert in Schwarzweiß. Prüfe den Versionsaufkleber am Panel und die Pinbeschriftung deiner Treiberplatine vor dem Anschließen. [ESPHome-Dokumentation zum Waveshare-Treiber](https://esphome.io/components/display/waveshare_epaper/)

| Display-Treiber | ESP32 |
| --- | --- |
| GND | GND |
| VCC | Versorgung nach Datenblatt der Treiberplatine |
| CLK / SCK | GPIO13 |
| DIN / MOSI | GPIO14 |
| CS | GPIO15 |
| DC | GPIO27 |
| BUSY | GPIO25 |
| RST | GPIO26 |

Trenne beim Verdrahten die Stromversorgung. Das Panel wird über seine Treiberplatine angeschlossen. Verwende 3,3-V-kompatible Signale am ESP32. Bei einem Waveshare-ESP32-Treiberboard können die Pins bereits intern verbunden sein. Gleiche die Tabelle mit dessen Pinout ab. Für die Erstinstallation brauchst du ein USB-Datenkabel.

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
3. Lege im selben Ordner `secrets.yaml` anhand von [`secrets.example.yaml`](esphome/secrets.example.yaml) an. Falls die Datei schon vorhanden ist, ergänze die fehlenden Einträge. Verwende deine WLAN-Daten, einen Base64-kodierten API-Schlüssel aus 32 zufälligen Bytes und ein eigenes OTA-Passwort. [ESPHome Native API](https://esphome.io/components/api/) · [ESPHome Secrets](https://esphome.io/guides/yaml/#secrets-and-the-secrets-yaml-file)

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

- **Akkuanzeige** – Kopiere [`battery-max17043.yaml`](esphome/battery-max17043.yaml) neben die Geräte-YAML und aktiviere unter `packages` die Zeile `battery`. Das Paket setzt einen MAX17043 am I²C-Bus voraus. Prüfe SDA und SCL für dein Board. [ESPHome MAX17043](https://esphome.io/components/sensor/max17043/)
- **Deep Sleep** – Lege in Home Assistant den Schalter-Helfer `input_boolean.homedash_keep_awake` an und schalte ihn für die Einrichtung ein. Kopiere [`deep-sleep.yaml`](esphome/deep-sleep.yaml) neben die Geräte-YAML und aktiviere unter `packages` die Zeile `sleep`. Bei ausgeschaltetem Helfer bleibt der ESP ab Start zwei Minuten wach und schläft danach 60 Minuten. Schalte den Helfer vor einem OTA-Update ein. Ein schlafender ESP empfängt die Änderung beim nächsten Aufwachen. [ESPHome Deep Sleep](https://esphome.io/components/deep_sleep/)

## Fehlersuche

| Symptom | Was prüfen? |
| --- | --- |
| Display bleibt leer | Prüfe VCC, GND, den Sitz des Flachbandkabels, Panelrevision und die GPIOs. Bei BUSY- oder Reset-Fehlern folge der Treiberdoku für genau dein Modell. |
| „Warte auf Home Assistant“ | Prüfe WLAN, ESPHome-Integration und API-Schlüssel. Drücke nach der Kopplung **Display aktualisieren**. |
| Wetter oder Tageswerte zeigen Striche | Prüfe die Attribute in `sensor.homedash_weather`. Manche Anbieter liefern weniger als vier Folgetage oder kein Tagesminimum. |
| „Keine Termine“ | Prüfe die Kalenderliste und rufe `calendar.get_events` unter **Entwicklerwerkzeuge → Aktionen** für eine der Entitäten auf. |
| USB-Port fehlt | Prüfe das Datenkabel und teste einen anderen USB-Port. Manche Boards brauchen beim Verbindungsaufbau die BOOT-Taste. |
