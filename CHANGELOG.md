# Changelog

All notable changes to **Prospect Missions Tweak**.
The `version` attribute in `content.xml` is the release without dots (`102` = 1.0.2).

## [1.0.2] — 2026-12-30

### Fixed
- The check for probes you already placed runs every 300 s. It re-created the mission
  objective each time, even without any change. Now the briefing is only refreshed when a
  resource was newly found.

### Docs
- Corrected the explanation: the mission demands the **best value of the whole sector**.
  The probe display does not round, it shows third stars.
- The tweak also applies to the resource search in the supervised mining and assistance
  missions, because they use the same game script.

## [1.0.1] — 2026-06-24

- Debug log can be switched off (default: off).

## [1.0.0]

- Tolerance for the yield rating (default -2 points, about 2/3 of a star).
- Resource probes that are already placed in the target sector count.
- Optional options menu (SirNukes Mod Support APIs).
