# Changelog

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

The repository had no git tags before this changelog. Sections below 1.0.0 are dated
from commit history, not from published version numbers.

## [Unreleased]

README and documentation brought in line with the other public Airuxn repos: centered
project page, docs index, G1 and GO2W default IPs listed separately, and this changelog.

### Added

- README demo: `docs/images/ui_walkthrough.webp` / `ui_walkthrough.mp4`, a recording of the
  GTK menus (main, G1, G1 SLAM, GO2W-U5).

### Changed

- README hero order: demo video, then Install / Documentation / Requirements / License, then
  the intro paragraph, then the byline.

### Fixed

- README walkthrough holds each GTK menu longer, so the main menu, G1 launcher, G1 SLAM,
  and GO2W-U5 launcher stay readable. The demo is now 36 seconds.
- CycloneDDS clone URL and workspace path (`eclipse-cyclonedds/cyclonedds` into
  `~/unitree_ros2/cyclonedds_ws`), matching the paths the app and `verify_installation.sh`
  already used.

## [1.0.0] - 2026-12-15

### Changed

- License: [Apache-2.0](LICENSE) with [NOTICE](NOTICE) and [CITATION.cff](CITATION.cff).
  Commercial use and forks allowed; keep attribution when redistributing.

## [2026-08-08]

### Added

- CI: Python compile check, ShellCheck, submodule verification, unit tests, Codecov.
- Unit tests for GO2W config load/save, robot IP selection, and network interface selection.
- Coverage scope documented in `codecov.yml`.

## [2026-08-07]

### Added

- GitHub social preview image.
- UI screenshots and screenshot tooling (`scripts/capture_screenshots.py`,
  `scripts/generate_doc_screenshots.py`).
- Lab notes: [docs/BUILDING_WITHOUT_A_COMMUNITY.md](docs/BUILDING_WITHOUT_A_COMMUNITY.md).
- Dependabot, CodeQL, and Vercel preview wait for CI.

## [2026-08-06]

### Changed

- README and [docs/INSTALL.md](docs/INSTALL.md) rewritten for public install.
- CI added for compile, ShellCheck, and submodules.

## [2025-12-22]

### Added

- WiFi connection support for the GO2W robot (`~/.unitree_go2w_config.json`).

## [2025-10-30]

### Added

- G1 SLAM menu with on-robot keyDemo launcher.
- RViz profiles for G1 mapping, relocation, and lidar.

### Fixed

- G1 `visualize_slam` and lidar visualization; isolated transforms.
- Terminal stays open after RViz starts.

### Changed

- `unitree_l1_lidar.rviz` restored to the previous GO2W config.

## [2025-10-29]

### Added

- Application icon and desktop launcher.
- Saved-map visualisation with `pcl_viewer`.
- SLAM mapping notes and `pcl-tools` in the README.

### Changed

- `inspire_hand` replaced with the Sentdex/inspire_hands git submodule.
- RViz configs renamed (`hesai_xt16_*`, `unitree_l1_*`) and app paths updated.

### Fixed

- Camera viewer detects window close at start of the loop.

## [2025-10-28]

### Changed

- GO2W examples: network interface `eth0`, SSH commands, command display, mapping RViz config.

## [2025-10-24]

### Added

- Initial Unitree Robot Control Suite: GTK3 menus for G1 and GO2W, SDK examples, and
  Inspire Hand control.

[Unreleased]: https://github.com/Airuxn/unitree-robot-control-suite/compare/main...HEAD
[1.0.0]: https://github.com/Airuxn/unitree-robot-control-suite/commit/9091018
