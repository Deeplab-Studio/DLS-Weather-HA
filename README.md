# 🌦️ DLS Weather — Home Assistant Integration

[![Sponsor](https://img.shields.io/badge/Sponsor-Deeplab--Studio-ea4aaa?style=for-the-badge&logo=github-sponsors)](https://github.com/sponsors/Deeplab-Studio)
![HACS Custom](https://img.shields.io/badge/HACS-Custom-orange.svg)
![Version](https://img.shields.io/badge/dynamic/json?url=https://raw.githubusercontent.com/Deeplab-Studio/DLS-Weather-HA/main/custom_components/dls_weather/manifest.json&query=%24.version&label=version&color=blue)
![IoT Class](https://img.shields.io/badge/IoT%20class-local__polling-green)

Türkçe doküman: **[TR-README.md](TR-README.md)**

Bring your **DLS Weather Node** sensors into Home Assistant. This custom integration reads the
local JSON API of a DLS Weather Node on your network and publishes every measurement as a
Home Assistant sensor — no cloud account, no internet dependency, no API key.

---

## ✨ Features

- **Local only** — talks directly to the device's `/api/weather` endpoint (`local_polling`)
- **Auto-discovered sensors** — only the values the node actually reports are populated;
  missing hardware (e.g. no rain gauge) yields `unknown`, not fake zeros
- **Native Home Assistant sensor metadata** — device classes, units, state classes and icons,
  so values work with statistics, history graphs, automations and dashboards out of the box
- **Simple one-step setup** — just enter the node's IP address
- **Polling every 10 seconds** — fresh data with minimal traffic

---

## 📋 Requirements

| Requirement | Details |
| :--- | :--- |
| Home Assistant | 2023.6 or newer (uses `async_forward_entry_setups`) |
| DLS Weather Node | Firmware exposing `GET http://<node-ip>/api/weather` (see [DLS-Weather-Node](https://github.com/Deeplab-Studio/DLS-Weather-Node)) |
| Network | Home Assistant and the node must be able to reach each other on the same LAN/VLAN |
| Platform | Any Home Assistant installation (OS, Container, Supervised, Core) |

> The integration has no Python package requirements — it uses `aiohttp`, which ships with
> Home Assistant.

---

## 🚀 Installation

### Option A — HACS (recommended)

This integration is **not** in the default HACS catalogue, so add it as a custom repository once.

1. Open **HACS** in Home Assistant.
2. Click the **⋮** (three dots) menu in the top-right corner → **Custom repositories**.
3. Enter the repository URL and choose the category:
   - **Repository:** `https://github.com/Deeplab-Studio/DLS-Weather-HA`
   - **Type:** `Integration`
4. Click **Add**, then close the dialog.
5. Search HACS for **DLS Weather** and open it.
6. Click **Download** and confirm the version.
7. **Restart Home Assistant** (Settings → System → Restart).

### Option B — Manual installation

1. Download or clone this repository:
   ```bash
   git clone https://github.com/Deeplab-Studio/DLS-Weather-HA.git
   ```
2. Copy the `custom_components/dls_weather` folder into your Home Assistant configuration
   directory:
   ```bash
   cp -r DLS-Weather-HA/custom_components/dls_weather <config>/custom_components/
   ```
   The result must look like this:
   ```
   <config>/custom_components/dls_weather/
   ├── __init__.py
   ├── config_flow.py
   ├── const.py
   ├── coordinator.py
   ├── manifest.json
   ├── sensor.py
   ├── strings.json
   ├── icon.svg
   └── translations/
       └── en.json
   ```
3. **Restart Home Assistant**.
4. Hard-refresh your browser (Ctrl/Cmd + Shift + R) so the new integration appears in the UI.

---

## ⚙️ Configuration

1. Go to **Settings → Devices & Services**.
2. Click **+ Add Integration** and search for **DLS Weather**.
3. Enter the **IP address** of your DLS Weather Node, for example `192.168.1.42`.
   - Use the LAN IP of the node (not a public address).
   - Do not include `http://` or a trailing path; the integration builds
     `http://<ip>/api/weather` itself.
4. Click **Submit**. The integration is created immediately and sensors appear within
   a few seconds.

### Quick check before adding

Verify the node answers from a machine on the same network:

```bash
curl http://192.168.1.42/api/weather
```

A healthy node returns JSON similar to:

```json
{
  "status": true,
  "temperature": 21.4,
  "humidity": 54.2,
  "pressure": 1012.8,
  "air_quality": 48213,
  "uv_index": 2.1,
  "wind_speed": 3.4,
  "wind_dir": 212,
  "rain_rate": 0.0,
  "rain_daily": 1.2,
  "voltage": 4.02,
  "battery": 96,
  "last_send": 1734350400
}
```

If that fails, fix the network/device first — the integration will show the same problem.

---

## 📊 Entities

Each configured node creates the following sensors (names are prefixed with `DLS`):

| Entity | Key in JSON | Unit | Device class | Icon |
| :--- | :--- | :--- | :--- | :--- |
| DLS Temperature | `temperature` | °C | `temperature` | `mdi:thermometer` |
| DLS Humidity | `humidity` | % | `humidity` | `mdi:water-percent` |
| DLS Pressure | `pressure` | hPa | `pressure` | `mdi:gauge` |
| DLS Air Quality | `air_quality` | — | — | `mdi:blur` |
| DLS UV Index | `uv_index` | — | `uv_index` | `mdi:weather-sunny` |
| DLS Wind Speed | `wind_speed` | m/s | `wind_speed` | `mdi:weather-windy` |
| DLS Wind Direction | `wind_dir` | ° | — | `mdi:compass` |
| DLS Rain Rate | `rain_rate` | mm/h | `precipitation_intensity` | `mdi:weather-rainy` |
| DLS Daily Rain | `rain_daily` | mm | `precipitation` | `mdi:cup-water` |

Notes:

- `air_quality` is the raw gas resistance reported by the node's BME680 sensor (higher is
  cleaner air); it is a relative indicator, not an AQI score.
- If a sensor is not fitted on the node, its JSON key is absent and the corresponding
  entity simply shows `unknown`.
- Sensors update every 10 seconds and are recorded in the recorder/statistics as normal
  `measurement` sensors.

---

## 🩺 Troubleshooting

| Symptom | Likely cause / fix |
| :--- | :--- |
| Integration does not appear in **Add Integration** | `custom_components/dls_weather` is not directly under the config directory, or Home Assistant was not restarted. Check logs for `dls_weather`. |
| Entities stay **unknown** | Home Assistant cannot reach the node, or the node has no measurements yet. Test with `curl http://<ip>/api/weather`. |
| Some sensors are **unknown** | Normal if the node has no such sensor (e.g. no rain gauge, no UV sensor). |
| IP address changed (DHCP) | Remove the integration and add it again with the new IP, or assign a static lease/DHCP reservation on your router. |
| `DLS fetch failed` in logs | Timeout (5 s) or connection refused. Check Wi-Fi, VLAN isolation and that the node's web server is running. |
| Node returns `{"status": false}` | The firmware is up but has no valid sensor data yet; wait for the next measurement cycle. |
| I need to inspect the raw JSON | Open `http://<ip>/api/weather` in a browser, or use Developer Tools → States in Home Assistant to check entity attributes. |

Logs: **Settings → System → Logs**, filter by `dls_weather`.

---

## 🔗 Related projects

| Project | Description |
| :--- | :--- |
| [DLS-Weather-Node](https://github.com/Deeplab-Studio/DLS-Weather-Node) | ESP32 firmware for community weather stations (the device this integration talks to) |
| [DLS-Weather-Service](https://github.com/Deeplab-Studio/DLS-Weather-Service) | Cloud ingest/API service that collects data from the nodes |
| [DLS Weather](https://wx.dlab.tr) | Public weather map and station history |

---

## 📄 License

This project is published by [Deeplab Studio](https://deeplabstudio.com). No license file is
currently included in the repository; contact Deeplab Studio before redistributing.

---

Made with ☕ by [Deeplab Studio](https://deeplabstudio.com) — if this integration is useful
to you, consider [sponsoring](https://github.com/sponsors/Deeplab-Studio).
