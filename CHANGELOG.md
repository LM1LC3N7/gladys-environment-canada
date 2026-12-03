# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.2.2] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.2.1] - 2026-11-24

### Changed

- Integration SDK 0.16.1 (no change for the user); the test runner stops a
  hanging test after 60 s.
- Declared for Canada only (`countries: ["CA"]`): the Gladys catalog of an
  instance located elsewhere no longer lists it in its browse views (the
  search still finds it). Requires Gladys 5.3.0 or later.

## [0.2.0] - 2026-10-13

### Added

- Scene triggers "weather alert issued" and "weather alert ended", filterable
  by house, levels (1 to 4) and alert types, with the title, period and text
  as variables; what was announced is kept in `/data`, so a restart fires
  nothing again.
- Scene action "current weather alerts": a summary ready to send, with the
  count and the levels now and later.
- "Weather alerts" widget: the levels now and later as tiles, the alerts in
  force and the watches with their period, a badge and the official text; an
  alert that starts moves the widget within the minute.

### Changed

- Shared tooling of the LM1LC3N7 Gladys integrations: CI on Node 22 and 24 with `npm audit`, Release workflow driven by this changelog, GitHub Releases from its sections, grouped Dependabot updates.
- Gladys integration SDK 0.15: poll-frequency and batch validation of the discovered devices, state heartbeat, the SDK fake Gladys for the tests.

## [0.1.1] - 2026-10-12

### Fixed

- "Air quality" widget: the advice for the vulnerable people reads "People
  at risk:" instead of "At risk:", which read as if the air itself were a
  risk at a low index.

## [0.1.0] - 2026-10-11

### Added

- Environment Canada weather provider: the forecasts of the nearest ECCC city
  page (current conditions, 24 hours, about 6 days, UV index) in the Gladys
  pivot format, metric and US units, dated in the local time of the house
  (time zone from the province, daylight saving time included).
- Official Environment Canada alerts, with a refresh request to Gladys when
  they change (the core "weather alert" scene trigger fires within minutes).
- "Air quality" dashboard widget: the Air Quality Health Index of the nearest
  community, its risk level and the Health Canada advice, the 24-hour
  forecast, the forecast periods and the index expected in wildfire smoke.
- "Air quality level changed" scene trigger, one event per crossed level.
- Optional air quality alert from a high AQHI (off by default).
- "Feels like" dashboard widget and "feels-like level changed" scene trigger
  (humidex, wind chill, time to frostbite, black ice, muggy night, pressure
  trend), and optional feels-like alerts (off by default).
- Environment Canada precipitation radar as a provider image.
- "Test Environment Canada" button in the Configuration screen.

[Unreleased]: https://github.com/LM1LC3N7/gladys-environment-canada/compare/v0.2.2...HEAD
[0.2.2]: https://github.com/LM1LC3N7/gladys-environment-canada/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/LM1LC3N7/gladys-environment-canada/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/LM1LC3N7/gladys-environment-canada/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/LM1LC3N7/gladys-environment-canada/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/LM1LC3N7/gladys-environment-canada/releases/tag/v0.1.0
