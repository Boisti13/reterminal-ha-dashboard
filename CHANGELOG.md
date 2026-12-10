# Changelog

## Unreleased

## v0.3.1 — 2026-12-10

### Changed
- **Waste collections**: no more white-on-black for today and tomorrow;
  all three are drawn plain.

## v0.3.0 — 2026-12-10

### Added
- **Waste collections in the header** (Overview, top left): next Restmüll,
  Papier and Gelbe Tonne with an icon each and *Today*, *Tmrw*, the weekday
  (within 6 days) or the date. Today and tomorrow are drawn white on black.
  New package `packages/waste_reterminal.yaml` reads the waste calendar and
  writes `sensor.reterminal_waste_next`.

## v0.2.2 — 2026-11-13

### Changed
- `packages/water_leak.yaml`: Telegram messages go through
  `notify.send_message` to the Telegram bot's notify entity (set your own
  `notify.telegram_bot_…`); Home Assistant 2026.11 removed the legacy
  `notify.telegram` platform.
- **Car**: the i30's range comes from `sensor.i30_total_driving_range`
  (the integration's `sensor.i30_fuel_driving_range` is no longer
  available).

## v0.2.1 — 2026-10-29

### Changed
- **Homelab page**: the second host's title is the substitution
  `homelab_host2_title`. The device shows *Proxmox RPTU* again; only the
  screenshot demo uses *Proxmox PVE2*.

### Under the hood
- `CLAUDE.md`: the device keeps its real labels; only the screenshot demo
  overrides them.

## v0.2.0 — 2026-10-29

### Added
- **Public on GitHub** under the MIT License, with branches `main`
  (releases) and `dev` (work) and the history squashed into one commit; with
  `THIRD_PARTY_NOTICES.md` for the two fonts and the Ubuntu Font Licence
  text next to the font (`esphome/fonts/UFL.txt`).
- **Screenshots without the device**: `esphome/screenshot-demo.yaml` draws
  the three pages on a PC (ESPHome `host` platform, SDL display) with
  made-up values; `scripts/screenshots.sh` renders them into `docs/images/`.
- README rewritten: highlights, screenshots, install steps, the entities to
  change, an example, layout and development.
- `CLAUDE.md` with the working rules for this repository.

### Fixed
- **Battery Level** (2026-10-29): `device_class: battery`. As a `copy` of
  Battery Voltage it inherited the `voltage` class, and Home Assistant
  warned that `%` is not a voltage unit. Same change made in Home
  Assistant's copy; takes effect with the next flash.

### Changed
- **Synced with the live copy in Home Assistant** (2026-10-29), which had
  moved on since 0.1.0: Homelab page with both Proxmox hosts and Pi-hole
  (`homelab_entities.yaml`), radiator state and open windows on the Climate
  page (`climate_entities.yaml`), shared page header (`ui_header.h`), car
  fuel and range, battery % from a LiPo discharge curve, 6 h sleep below
  15 % battery, no wakes before 06:00, and the combined alarm bar
  (`packages/reterminal_alarms.yaml`).
- **Homelab page**: the second host is titled *Proxmox PVE2* (was *Proxmox RPTU*).

### Removed
- `packages/alert_reterminal.yaml` (replaced by `reterminal_alarms.yaml`)
  and `esphome/reterminal_modules/scripts.yaml` — no longer used in Home
  Assistant.

### Under the hood
- `esphome.project` name and version, so Home Assistant shows the firmware version.
- `secrets.example.yaml` has a valid dummy API key, so the build-server
  check works straight from the repository (ESPHome rejects placeholders and
  all-zero keys). Compiles like the live copy (RAM 34.5 %, flash 58.8 %).

## v0.1.0 — 2026-09-28

### Added
- First import of the live config from the Home Assistant ESPHome add-on: device config, modules, fonts, and the HA packages that feed the display.
- `secrets.example.yaml`, README.

### Changed
- The OTA password now comes from `!secret reterminal_ota_password` instead of being written inline.
