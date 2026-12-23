<div align="center">

<h1 align="center">
unitree-robot-control-suite<br>

[![CI](https://github.com/Airuxn/unitree-robot-control-suite/actions/workflows/ci.yml/badge.svg)](https://github.com/Airuxn/unitree-robot-control-suite/actions/workflows/ci.yml)
[![codecov](https://codecov.io/gh/Airuxn/unitree-robot-control-suite/graph/badge.svg)](https://codecov.io/gh/Airuxn/unitree-robot-control-suite)
![Python](https://img.shields.io/badge/python-3.10%2B-blue)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue)](LICENSE)

</h1>

### Desktop control for Unitree G1 and GO2W — SDK2, ROS 2, SLAM, camera, Inspire Hand

<table>
  <tr>
    <td align="center">
      <a href="docs/images/ui_walkthrough.mp4">
        <img src="docs/images/ui_walkthrough.webp" width="70%" alt="GTK walkthrough: main menu, G1 launcher, G1 SLAM, and GO2W-U5 launcher">
      </a>
      <br />
      <sub><b>Desktop walkthrough</b> — main menu, G1 launcher, G1 SLAM, and GO2W-U5 launcher. Recorded from the real GTK app; robots were not on the network.</sub>
    </td>
  </tr>
</table>

**[Install](#quick-start)** · **[Documentation](#documentation)** · **[Requirements](#requirements)** · **[License](#license)**

One GTK3 app for lab work on a **Unitree G1** or **GO2W-U5**: network bring-up, SDK2 and
ROS 2 terminals, MuJoCo simulation, camera streaming, Hesai XT16 SLAM, and Inspire Hand
serial control. Official Unitree SDKs stay at fixed paths under the home directory.

<sub>By <a href="https://github.com/Airuxn">Airuxn</a> · GTK3 · Ubuntu 20.04 / 22.04</sub>

| Highlight | Detail |
| --- | --- |
| Robots | Unitree **G1** (`192.168.123.164`) and **GO2W-U5** (`192.168.123.18`) |
| UI | GTK3 launcher; SDK, ROS 2, and SLAM commands run from menus |
| Hands | Inspire Hand over CH340 USB (`inspire_hand` submodule) |
| SLAM | G1 lidar configs and GO2W Hesai XT16 mapping / relocation |
| Host | Ubuntu PC, ROS 2 Humble, Unitree SDK2 at the paths below |

</div>

---

## Quick start

**Ubuntu 20.04 or 22.04**, a G1 or GO2W on the lab network, and the Unitree SDK stack.

```bash
git clone --recurse-submodules https://github.com/Airuxn/unitree-robot-control-suite.git
cd unitree-robot-control-suite
chmod +x install.sh
./install.sh
./scripts/verify_installation.sh
python3 unitree_robot_control_suite.py
```

`install.sh` writes the SDK trees to the fixed paths the app expects. Manual steps
(ROS 2, SDK2, MuJoCo, CycloneDDS): [docs/INSTALL.md](docs/INSTALL.md).

| Optional | Command / link |
| --- | --- |
| Desktop launcher | `scripts/install-desktop.sh` |
| Camera only | `python3 go2w_camera_viewer.py enp3s0` |
| Inspire Hand CLI | `python3 -m inspire_hand.cli interactive` |
| Existing clone without submodules | `git submodule update --init --recursive` |

## How it fits together

```mermaid
flowchart TB
  UI[GTK3 main menu]
  UI --> G1[G1 menu]
  UI --> GO2W[GO2W-U5 menu]
  UI --> Hand[Inspire Hand]
  G1 --> Net[Network check]
  G1 --> ROS[ROS 2 / SDK2]
  G1 --> SLAM[G1 SLAM]
  G1 --> Sim[MuJoCo]
  GO2W --> Cam[Camera stream]
  GO2W --> XT16[Hesai XT16 SLAM]
  GO2W --> ROS
  Hand --> USB[CH340 serial]
```

G1 and GO2W keep separate menus: different default IPs, DDS interfaces, and example
binaries. Details: [docs/BUILDING_WITHOUT_A_COMMUNITY.md](docs/BUILDING_WITHOUT_A_COMMUNITY.md).

## Documentation

Full guides: **[docs/](docs/README.md)**

| Guide | Topics |
| --- | --- |
| [Install](docs/INSTALL.md) | ROS 2, SDK2, MuJoCo, CycloneDDS, Inspire Hand, SLAM workflow |
| [Lab notes](docs/BUILDING_WITHOUT_A_COMMUNITY.md) | G1 vs GO2W split, network layer, SLAM menus |
| [Development](docs/development.md) | Layout, tests, CI, coverage scope |
| [Security](SECURITY.md) | LAN control, API key file, reporting |
| [Changelog](CHANGELOG.md) | Release history |

## Requirements

| | |
| --- | --- |
| **Hardware** | Unitree G1 or GO2W-U5; Ubuntu PC; Ethernet or WiFi to the robot; USB CH340 for Inspire Hand |
| **Software** | Python 3.10+, ROS 2 Humble, GTK3, OpenCV, pcl-tools, Unitree SDK2 stack |

The application expects **fixed install locations**. Do not relocate them without updating the app.

| Component | Path |
| --- | --- |
| Unitree SDK2 (C++) | `~/unitree_sdk2/` |
| Unitree SDK2 Python | `~/unitree_sdk2_python/` |
| Unitree ROS 2 | `~/unitree_ros2/` |
| Unitree MuJoCo | `~/unitree_mujoco/` |
| CycloneDDS workspace | `~/unitree_ros2/cyclonedds_ws/` |
| Unitree G1 Autonomous | `~/unitree-g1-autonomous/` |
| ROS 2 Humble | `/opt/ros/humble/setup.bash` |
| Inspire Hand module | `./inspire_hand/` (git submodule) |

Official SDKs: [unitree_sdk2](https://github.com/unitreerobotics/unitree_sdk2) ·
[unitree_sdk2_python](https://github.com/unitreerobotics/unitree_sdk2_python) ·
[unitree_ros2](https://github.com/unitreerobotics/unitree_ros2) ·
[unitree_mujoco](https://github.com/unitreerobotics/unitree_mujoco)

Default Ethernet interface: `enp3s0`. SSH user on the robot: `unitree`. Change lab defaults
before any production network.

## Capabilities

- G1 and GO2W-U5 control from one GTK3 GUI
- Network check and GO2W Ethernet / WiFi selection
- Camera streaming (`go2w_camera_viewer.py`)
- Inspire Hand serial control (`inspire_hand/`, [Sentdex/inspire_hands](https://github.com/Sentdex/inspire_hands))
- G1 SLAM mapping and relocation; GO2W Hesai XT16 SLAM (RViz configs in the repo root)
- PCD map listing and `pcl_viewer`
- MuJoCo simulation launchers
- C++ and Python SDK example menus

## Usage

```bash
python3 unitree_robot_control_suite.py
python3 go2w_camera_viewer.py enp3s0
python3 -m inspire_hand.cli interactive
```

SLAM maps save on the robot as `.pcd` files under `/home/unitree/`. Workflow and
troubleshooting: [docs/INSTALL.md](docs/INSTALL.md).

## License

Licensed under **[Apache License 2.0](LICENSE)** — commercial use allowed. Redistribution
must include [LICENSE](LICENSE) and [NOTICE](NOTICE) (copyright and **Airuxn** attribution).
For academic work, cite via [CITATION.cff](CITATION.cff).

<details>
<summary><b>Third-party components</b></summary>

Inspire Hand support uses the [Sentdex/inspire_hands](https://github.com/Sentdex/inspire_hands)
submodule. Robot control uses Unitree SDK2, ROS 2, and the vendor MuJoCo models. Those
projects keep their own licenses.

</details>

## Support

Questions and bugs: [open an issue](https://github.com/Airuxn/unitree-robot-control-suite/issues).
Install: [docs/INSTALL.md](docs/INSTALL.md).
Security: [SECURITY.md](SECURITY.md).
Contributing: [CONTRIBUTING.md](CONTRIBUTING.md).

---

<div align="center">

⭐ **If this project has been useful, please star the repo.**

[![Star on GitHub](https://img.shields.io/github/stars/Airuxn/unitree-robot-control-suite?style=social&label=Star)](https://github.com/Airuxn/unitree-robot-control-suite)

</div>
