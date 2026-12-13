# HomeDash · E-Ink for Home Assistant

<p align="center">
  <img src="docs/homedash-preview.svg" width="288" height="480" alt="Portrait ASCII preview of HomeDash with a simulated E-Ink refresh">
</p>

HomeDash shows weather, a four-day forecast, sunrise and sunset times, and up to three calendar events. It uses a Waveshare 7.5-inch (B) V3 e-paper panel in an IKEA RÖDALM frame, driven in black and white by a Waveshare e-Paper ESP32 Driver Board Rev 3.

[3D print files](#3d-print-files) · [Hardware](#hardware) · [Setup](#setup) · [Dashboard controls](#dashboard-controls) · [Battery options](#battery-options)

## 3D print files

The display holder, stand, and battery holder are available as STL and STEP files.

**Printables model** · Link to be added.
<!-- Replace the line above with [HomeDash on Printables]([https://www.printables.com/model/YOUR_MODEL_ID](https://www.printables.com/model/1834242-ikea-rodalm-eink-frame)). -->

## Hardware

With USB and battery disconnected, connect the panel to the Waveshare board using the ribbon cable and matching adapter. The board already wires CLK, DIN, CS, DC, BUSY, and RST internally to GPIO13, GPIO14, GPIO15, GPIO27, GPIO25, and GPIO26. Use a USB data cable for the first flash. [Waveshare board guide](https://www.waveshare.com/wiki/E-Paper_ESP32_Driver_Board) · [ESPHome display models](https://esphome.io/components/display/waveshare_epaper/)

## Setup

1. **Home Assistant** — Copy [`home-assistant/homedash.yaml`](home-assistant/homedash.yaml) to `/config/templates/homedash.yaml`. Set `weather_entity` to an entity with daily forecasts and optionally add your `calendar.*` IDs to `calendar_entities`. In `configuration.yaml`, use the include below or append the file’s entries to your existing `template:` list. Check the configuration and restart Home Assistant. Look for `sensor.homedash_weather` and `sensor.homedash_calendar` under **Developer Tools → States**. [Template integration](https://www.home-assistant.io/integrations/template/)

   ```yaml
   template: !include_dir_merge_list templates/
   ```

2. **ESPHome** — Install ESPHome Device Builder. Copy [`esphome/homedash.yaml`](esphome/homedash.yaml) into its configuration folder, usually `/config/esphome/`. Add the entries below to `secrets.yaml` in the same folder. Use a Base64-encoded key generated from 32 random bytes and a separate OTA password. Keep this file local. [ESPHome installation](https://esphome.io/install/) · [API encryption](https://esphome.io/components/api/)

   ```yaml
   wifi_ssid: "YOUR_WIFI_SSID"
   wifi_password: "YOUR_WIFI_PASSWORD"
   homedash_api_key: "YOUR_BASE64_API_KEY"
   homedash_ota_password: "YOUR_OTA_PASSWORD"
   ```

   Generate the API key and OTA password locally with Python.

   ```sh
   python -c "import base64,secrets; print(base64.b64encode(secrets.token_bytes(32)).decode()); print(secrets.token_hex(24))"
   ```

3. **Flash and connect** — In Device Builder, choose **Validate**, then **Install** and flash over USB. Use **Manual download** and [ESPHome Web](https://web.esphome.io/) if needed. The first build downloads fonts. Add the device under **Settings → Devices & services → ESPHome** with its IP address and API key, then press **Refresh Display**. Later updates can use OTA while the device is awake. [ESPHome setup guide](https://esphome.io/install/getting-started/) · [Home Assistant ESPHome integration](https://www.home-assistant.io/integrations/esphome/)

If Home Assistant assigned different IDs to the two template sensors, update `weather_data_entity` and `calendar_data_entity` in the ESPHome substitutions. Set `temperature_unit` to match your weather entity and adjust `refresh_interval` if needed.

## Dashboard controls

Both examples show Wi-Fi signal, the last display update, and the refresh count since boot. They also provide refresh, restart, shutdown, and an optional Keep Awake toggle.

- [Native dashboard card](home-assistant/dashboard-native.yaml) uses built-in Home Assistant cards.
- [Bubble Card dashboard](home-assistant/dashboard-bubble-card.yaml) requires Bubble Card. Install it through **HACS → Frontend** or follow its manual installation guide. [Bubble Card installation](https://github.com/Clooos/Bubble-Card#installation)

Open your dashboard, select **Edit dashboard → Add card → Manual**, paste one example, and save. Use your actual ESPHome entity IDs from **Settings → Devices & services → ESPHome → HomeDash**. Where an ID appears in both `entity` and `target.entity_id`, update both. Older installs may still have the original `weatherman` IDs. Remove the Keep Awake entry if you skipped the helper. Restart and shutdown ask for confirmation. After shutdown, use the device's physical reset or power switch. [Dashboard actions](https://www.home-assistant.io/dashboards/actions/)

## Battery options

- **Battery level** — With an Adafruit MAX17048 connected, uncomment the `i2c` and `max17048` blocks in the ESPHome YAML. SDA is GPIO21 and SCL is GPIO22. Requires ESPHome 2026.11 or later. [MAX17048 integration](https://esphome.io/components/sensor/max17048/)
- **Deep sleep** — Create the Home Assistant toggle helper `input_boolean.homedash_keep_awake`. Uncomment `deep_sleep`, `binary_sensor`, `sleep_when_ready`, and its `on_boot` call. With Keep Awake off, the ESP stays awake for at least two minutes after boot and then sleeps for 60 minutes. Turn Keep Awake on before updating. If the ESP is asleep, it sees the new state on its next wake. [ESPHome Deep Sleep](https://esphome.io/components/deep_sleep/)
- **Charging** — For a BQ25185 battery build, check the board markings and the manufacturer's pinout before connecting the battery. [Adafruit BQ25185 pinout](https://learn.adafruit.com/adafruit-bq25185-usb-dc-solar-charger-with-3-3v-buck-board/pinouts)

## License and credits

The repository is [MIT-licensed](LICENSE). The project author wrote the original HomeDash code. AI wrote this README and helped adapt the published configuration and dashboard examples.
