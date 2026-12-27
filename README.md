# Simple E-ink Collection Cards

[![Home Assistant Marketplace](https://img.shields.io/badge/Home%20Assistant-Marketplace-41BDF5.svg)](https://github.com/hacs/default)
[![Release](https://img.shields.io/github/v/release/Lean724/simple-eink-collection-cards?color=green)](https://github.com/Lean724/simple-eink-collection-cards/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

A cohesive suite of **9 high-contrast, zero-noise, battery-friendly dashboard cards** crafted specifically for **E-ink (E-paper)** screens in Home Assistant.

Built from the ground up for **Kindle, Boox, reMarkable, Inkplate, TRMNL, and ESPHome e-paper displays**—eliminating ghosting, preventing needless screen flashes, and staying razor-sharp under direct sunlight.

![Simple E-ink Collection Cards Preview](images/preview.png)

![Month Calendar and Vertical Weather Preview](images/month-vertical-weather.png)

---

## Why Choose This Collection for E-ink?

- **Zero Ghosting & Longer Battery Life:** No animations, no blinking colons, and no per-second refreshes. The clock syncs cleanly to each minute boundary so battery-powered displays last far longer.
- **True 1-Bit Contrast:** Crisp pure black and white, solid borders, and fixed-width numbers that never jitter when values change—no muddy gray shadows or dithering artifacts.
- **Inverted Night Mode:** Every card supports `inverted: true` (crisp white on solid black) for dark dashboards or inverted panels.
- **100% Visual Configuration:** Pick entities, icons, layouts, and tap/hold actions straight from the Home Assistant visual editor—no YAML required.
- **Works Everywhere:** Equally at home on interactive Android E-ink tablets and headless screenshot-based ESPHome frames.

---

## 9 Cards Included

| Card | Type | Best Used For |
|---|---|---|
| **Hero Metric** | `custom:eink-hero-metric` | One standout metric (outdoor temp, solar power, energy) in bold typography with an optional trend delta. |
| **Grid Metrics** | `custom:eink-grid-metrics` | 2 to 4 related sensors (temperature, humidity, CO₂, pressure) in a crisp divided grid. |
| **Status List** | `custom:eink-status-list` | Doors, windows, locks, or presence with high-contrast inverted active badges. |
| **Alert Banner** | `custom:eink-alert-banner` | Critical warnings (low battery, rain, outage) that appear as a bold banner when triggered and take **0 px** when clear. |
| **Sparkline Bar** | `custom:eink-sparkline-bar` | Clean 12h/24h history trends rendered as sharp bars or solid lines. |
| **Schedule Agenda** | `custom:eink-schedule-agenda` | Upcoming calendar events in a compact chronological list. |
| **Month Calendar** | `custom:eink-month-calendar` | Full monthly calendar with week numbers, highlighted today, and multi-calendar events. |
| **Clock & Date** | `custom:eink-time` | Large minute-synced digital clock with localized date and up to 2 secondary sensor chips. |
| **Weather Forecast** | `custom:eink-forecast` | Current weather, multi-day forecast (horizontal or vertical), and an optional extra metric slot. |

<!-- ha-marketplace:exclude-start -->
---

## Installation

### Home Assistant Marketplace (Recommended)

[![Open your Home Assistant instance and open a repository in the Marketplace.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=Lean724&repository=simple-eink-collection-cards&category=plugin)

1. In Home Assistant, open **Settings → Marketplace** *(or **HACS** on older versions)*.
2. Search for **Simple E-ink Collection Cards** and click **Install** *(or **Download**)*.
3. Reload your browser or dashboard resources when prompted. All 9 cards will appear in the visual card picker.

<details>
<summary>Manual Installation</summary>

1. Download `simple-eink-collection-cards.js` from the [Releases](https://github.com/Lean724/simple-eink-collection-cards/releases) page.
2. Copy it to `<config>/www/simple-eink-collection-cards.js`.
3. Go to **Settings → Dashboards → Resources → Add Resource**:
   - **URL:** `/local/simple-eink-collection-cards.js`
   - **Resource type:** `JavaScript Module`
4. Refresh your browser.

</details>
<!-- ha-marketplace:exclude-end -->

---

## Dashboard Ideas

- **Entryway E-ink Wall Panel:** Combine **Clock & Date**, **Weather Forecast**, **Status List** (doors/locks), and **Alert Banner** (low batteries or rain) on a wall-mounted Boox or Kindle.
- **Desk Agenda & Calendar Display:** Pair **Month Calendar** with **Schedule Agenda** and **Grid Metrics** (room climate + CO₂) for a distraction-free workspace monitor.
- **Solar & Energy Frame:** Use **Hero Metric** for live solar production alongside **Sparkline Bar** for the 24-hour curve—zero flicker, ultra-low power.
- **Tip for Icons:** Solid/filled MDI icons (like `mdi:door-open`, `mdi:weather-sunny`, `mdi:bell-alert`) stay sharpest on low-DPI e-paper screens.

---

## YAML Configuration Examples

All 9 cards can be configured visually. If you prefer YAML, expand the examples below:

<details>
<summary>View YAML examples for all 9 cards</summary>

#### 1. Hero Metric
```yaml
type: custom:eink-hero-metric
entity: sensor.outdoor_temperature
name: OUTSIDE TEMP
unit: °C
show_trend: true
trend_value: "▲ +1.2°"
inverted: false
```

#### 2. Grid Metrics
```yaml
type: custom:eink-grid-metrics
title: LIVING ROOM CLIMATE
columns: 3
metrics:
  - entity: sensor.living_room_temperature
    name: TEMP
    unit: °C
    icon: mdi:thermometer
  - entity: sensor.living_room_humidity
    name: HUMIDITY
    unit: "%"
    icon: mdi:water-percent
  - entity: sensor.living_room_co2
    name: CO2
    unit: ppm
    icon: mdi:molecule-co2
```

#### 3. Status List
```yaml
type: custom:eink-status-list
title: ACCESS POINTS
entities:
  - entity: binary_sensor.front_door
    name: Front Door
    icon: mdi:door
    invert_when_active: true
  - entity: binary_sensor.garage_gate
    name: Garage Gate
    icon: mdi:garage
    invert_when_active: true
  - entity: lock.main_door
    name: Deadbolt
    icon: mdi:lock
```

#### 4. Alert Banner
```yaml
type: custom:eink-alert-banner
entity: sensor.smoke_detector_battery
condition: below
value: 20
message: "SMOKE DETECTOR BATTERY IS BELOW 20%!"
icon: mdi:battery-alert
```

#### 5. Sparkline Bar
```yaml
type: custom:eink-sparkline-bar
entity: sensor.living_room_temperature
name: TEMP 24H TREND
hours_to_show: 24
chart_type: bars # or 'line'
unit: °C
```

#### 6. Schedule Agenda
```yaml
type: custom:eink-schedule-agenda
title: TODAY'S AGENDA
entity: calendar.family
max_items: 4
```

#### 7. Month Calendar
```yaml
type: custom:eink-month-calendar
entities:
  - calendar.family
  - calendar.work
first_day_of_week: monday # 'monday' or 'sunday'
time_format: auto # 'auto', '24h', or '12h'
show_week_numbers: true
max_events: 2
```

#### 8. Clock & Date
```yaml
type: custom:eink-time
time_format: 24h # or '12h'
show_date: true
date_format: long # 'short', 'long', or 'combined'
entity_1: sensor.outdoor_temperature
entity_2: sensor.tablet_battery_level
```

#### 9. Weather Forecast
```yaml
type: custom:eink-forecast
title: WEATHER
entity: weather.home
layout: vertical # 'horizontal' or 'vertical'
location: LONDON
days_to_show: 3
extra_attribute: none # 'none', 'humidity', 'pressure', 'wind_speed', or 'precipitation'
```

</details>

---

## Supported Languages

All card labels, dates, weather conditions, and visual editors automatically adapt to your Home Assistant language across **10 languages**:
English (`en`), Español (`es`), 简体中文 (`zh-Hans`), Deutsch (`de`), Italiano (`it`), Français (`fr`), Português (`pt`), Русский (`ru`), Polski (`pl`), and Nederlands (`nl`).

## License

MIT License — see [LICENSE](LICENSE).
