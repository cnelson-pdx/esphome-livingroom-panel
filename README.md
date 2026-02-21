# ESPHome Living Room Panel

A 5-page LVGL touchscreen interface for the **Guition ESP32-S3-4848S040** (4" 480×480 round-ish smart display), designed for Home Assistant integration.

![ESPHome](https://img.shields.io/badge/ESPHome-LVGL-blue)
![Display](https://img.shields.io/badge/Display-480x480-green)
![Pages](https://img.shields.io/badge/Pages-5+Screensaver-orange)

## Pages

| Page | Description |
|------|-------------|
| **EVs** | Two EV charging cards with battery percentage bars, charging status, and color-coded levels |
| **TV Control** | 2×3 button grid — power, play/pause, movie scene, volume up/down/mute |
| **Thermostat** | Current + target temp, HVAC mode buttons (heat/cool/auto/off), room temps, CO₂, AQI |
| **Lights** | 2×3 toggle grid for switches and lights with on/off color feedback |
| **Doors** | 5 door sensor cards with open/closed status, icons, and "time since" labels |
| **Screensaver** | Clock, date, weather icon + temp + condition (activates after 60s idle, dims backlight) |

## Features

- **Bottom tab bar** — persistent navigation across all pages, auto-hides during screensaver
- **Color-coded indicators** — battery levels (green/blue/red), CO₂ (green/yellow/amber), AQI, door status
- **HVAC animations** — living room temp chip pulses when heating/cooling
- **Screensaver** — 60s idle → dim to 40%, 20min → screen off. Touch to wake and return to last page
- **Weather integration** — screensaver shows current conditions with MDI weather icons

## Hardware

- **Board:** Guition ESP32-S3-4848S040
- **Display:** 480×480 ST7701S with SPI init
- **Touch:** GT911 capacitive (I2C)
- **Framework:** ESP-IDF
- **PSRAM:** Octal, 80MHz

## Setup

1. Copy `livingroom-panel.yaml` to your ESPHome config directory
2. Search for `# <-- Replace` comments and update entity IDs to match your Home Assistant setup
3. Create a `secrets.yaml` with:
   ```yaml
   wifi_ssid: "your_wifi"
   wifi_password: "your_password"
   fallback_password: "your_fallback_password"
   api_encryption_key: "your_api_key"
   ota_password: "your_ota_password"
   ```
4. You'll need the **MDI webfont** in a `fonts/` directory — download `materialdesignicons-webfont.ttf` from [MDI](https://materialdesignicons.com/)
5. For the door "time since" labels, create template sensors in HA (example below)

### Door Template Sensor Example

```yaml
template:
  - sensor:
      - name: "Front Door Last Changed"
        state: >
          {% set last = states.binary_sensor.front_door.last_changed %}
          {% set diff = (now() - last).total_seconds() | int %}
          {% if diff < 60 %}just now
          {% elif diff < 3600 %}{{ (diff // 60) }}m ago
          {% elif diff < 86400 %}{{ (diff // 3600) }}h ago
          {% else %}{{ (diff // 86400) }}d ago{% endif %}
```

## Customization

The config is structured so you can easily:

- **Add/remove pages** — each page is self-contained in the LVGL pages section
- **Change the grid layout** — lights and doors use simple x/y positioning
- **Swap icons** — all MDI glyphs are defined in the font section with comments
- **Adjust colors** — all colors use hex values (e.g., `0xFF8C00` for "on" state amber)
- **Modify screensaver timing** — change the `on_idle` timeout values

## License

MIT — do whatever you want with it.
