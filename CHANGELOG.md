# Changelog

All notable changes to **Prospect Missions Tweak**.
The `version` attribute in `content.xml` is the release without dots (`110` = 1.1.0).

## [1.1.0] — 2026-12-31

Thanks for the comments on Nexus, they led to these fixes.

### Fixed
- **The default leniency had no effect.** The game rates resources in whole stars only, but the default was
  two thirds of a star. Leniency is set in whole stars now, the default is one star. A setting of 1 to 5
  in an existing savegame becomes one star.
- Probes you already placed are checked every 30 s instead of every 300 s. That also covers probes placed by
  an AI pilot and changed settings.
- The briefing is only refreshed when a resource was newly found. Before, the mission objective was
  re-created with every check.
- Hints in brackets were missing in the options menu.

### Added
- Option: placed probes count only inside the search area shown on the map (default: off).
- Option: time between two checks of the placed probes, 10 to 300 s (default: 30 s).

### Docs
- Corrected the explanation: the mission demands the best rating of the whole sector.
- The tweak also applies to the resource search in the supervised mining and assistance missions, because
  they use the same game script.

## [1.0.1] — 2026-06-24

- Debug log can be switched off (default: off).

## [1.0.0]

- Tolerance for the yield rating.
- Resource probes that are already placed in the target sector count.
- Optional options menu (SirNukes Mod Support APIs).
