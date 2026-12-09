# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.3] - 2026-12-09

### Changed

- Trademark notice for Wiffi (no logo found on the official site)

## [0.1.2] - 2026-12-04

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.1] - 2026-11-06

### Added

- The stall.biz Wiffi sensors (weatherman, rainyman, airsniffer, wiffi-wz…),
  read only, from the JSON telegrams each Wiffi sends over TCP to a receiver
  sub-container (`wiffi-push`, same image, one port published by Gladys).
- Temperature, humidity, soil moisture, pressure, brightness, angle, speed,
  rain and motion sensors, and texts; a Wiffi keyed by its MAC address, its
  features by the variable names. Invalid, `nan` or out-of-range values are
  never published; other units are listed in the status.
- Rain amounts (`mm/h`, and `mm` of the day or of the hour by their name), CO2
  and CO (`ppm`) and VOC (`ppb`), by their name; a short word (`co`, `tag`, `pir`)
  counts only as a word of the name (`cooling` is no CO, `stage` no day).
- Allowed senders (private addresses by default), telegrams cut at 64 KB,
  bounded connections, duration and rate; every refusal counted in the status.
- A Wiffi silent for the configured delay (5 min by default) is shown
  unreachable and named in the status, as is a sensor without a valid value.

[Unreleased]: https://github.com/LM1LC3N7/gladys-wiffi/compare/v0.1.3...HEAD
[0.1.3]: https://github.com/LM1LC3N7/gladys-wiffi/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-wiffi/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-wiffi/releases/tag/v0.1.1
