# Documentation

Guides for **unitree-robot-control-suite** — GTK3 control of Unitree G1 and GO2W-U5 robots.
Install commands and default IPs are on the [project README](../README.md); everything below
goes into detail.

```bash
./install.sh
./scripts/verify_installation.sh
python3 unitree_robot_control_suite.py
```

| Guide | What it covers |
| --- | --- |
| [INSTALL.md](INSTALL.md) | Manual install, environment variables, SLAM workflow, troubleshooting |
| [BUILDING_WITHOUT_A_COMMUNITY.md](BUILDING_WITHOUT_A_COMMUNITY.md) | Why the menus are split, network bring-up, G1 vs GO2W |
| [development.md](development.md) | Source layout, tests, CI, coverage scope |
| [../SECURITY.md](../SECURITY.md) | LAN control, local API key file, reporting |
| [../CONTRIBUTING.md](../CONTRIBUTING.md) | Setup, pull requests, hardware notes |
| [../CHANGELOG.md](../CHANGELOG.md) | Release history |

Suggested path: [INSTALL.md](INSTALL.md) → start the GUI → G1 or GO2W menu for the robot
on the bench.
