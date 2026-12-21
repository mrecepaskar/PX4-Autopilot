<p align="center">
  <img src="docs/assets/site/px4_logo.svg" alt="PX4 Autopilot" width="200">
</p>

<h1 align="center">PX4-Autopilot · mrecepaskar</h1>

<p align="center">
  My working line of the PX4 flight stack: started from the stable v1.18.0 release, fixed, and developed further from here.
</p>

<p align="center">
  <a href="https://github.com/mrecepaskar/PX4-Autopilot/releases"><img src="https://img.shields.io/github/v/release/mrecepaskar/PX4-Autopilot?display_name=release&label=release" alt="Release"></a>
  <a href="https://github.com/PX4/PX4-Autopilot/releases/tag/v1.18.0"><img src="https://img.shields.io/badge/based%20on-PX4%20v1.18.0-blue" alt="Based on PX4 v1.18.0"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-BSD--3--Clause-green" alt="License"></a>
</p>

---

## What this is

This repository is my own line of [PX4](https://github.com/PX4/PX4-Autopilot), the open-source autopilot for drones and other unmanned vehicles.

- **Starting point:** the official PX4 **v1.18.0** stable release (tag [`v1.18.0`](https://github.com/mrecepaskar/PX4-Autopilot/tree/v1.18.0)).
- **On top of it:** fixes I found and verified in simulation, one commit each.
- **From here on:** my own development continues on `main`. It does not track upstream PX4 release by release; useful upstream fixes are brought in selectively.

It is the flight stack used in the **[Drone Sim Lab](https://github.com/mrecepaskar/drone-sim-lab)** series, where we build a full drone simulation lab (Ubuntu 24.04, Gazebo Harmonic, PX4, ROS 2 Jazzy) from scratch.

## Releases

| Release | Git tag | Contents |
|---|---|---|
| **1.0.0** | [`v1.18.0-1.0.0`](https://github.com/mrecepaskar/PX4-Autopilot/releases/tag/v1.18.0-1.0.0) | PX4 v1.18.0 + the 3 fixes below |

Every change since the official release: [`v1.18.0...main`](https://github.com/mrecepaskar/PX4-Autopilot/compare/v1.18.0...main)

### Changes in 1.0.0

| Area | Fix |
|---|---|
| Gazebo bridge | Magnetometer data uses the corrected Gazebo frame and units (upstream [#28877](https://github.com/PX4/PX4-Autopilot/pull/28877) by megavedl, 1.18 backport [#30183](https://github.com/PX4/PX4-Autopilot/pull/30183) by Grittch). |
| Fixed-wing Offboard | After switching from Mission to Offboard, stale previous/next setpoints are reset, so the position setpoint is no longer flown as a line from lat 0 / lon 0 ([PX4#30130](https://github.com/PX4/PX4-Autopilot/issues/30130)). |
| Fixed-wing TECS | When the local origin altitude moves, TECS now follows it instead of chasing the old altitude reference. |

## Versioning

Release names are my own numbering: **1.0.0, 1.1.0, 2.0.0 …** (major = breaking behaviour, minor = new features, patch = fixes).

Git tags keep the format `v<PX4 base>-<release>`, for example `v1.18.0-1.0.0`. PX4's build reads this tag and reports both numbers to the ground station: the PX4 base as the flight software version (so QGroundControl and other tools treat it as a 1.18 autopilot) and the release as the vendor version. Published tags are never moved.

## Branches

| Branch | Purpose |
|---|---|
| `main` | Ongoing development. Always builds and runs in SITL. |
| `feature/*`, `fix/*` | Work in progress; merged into `main` and then deleted. |

## Quick start (SITL)

On Ubuntu 24.04:

```bash
git clone --recursive -b v1.18.0-1.0.0 https://github.com/mrecepaskar/PX4-Autopilot.git
cd PX4-Autopilot
bash ./Tools/setup/ubuntu.sh        # dependencies, including Gazebo Harmonic
make px4_sitl gz_x500               # build and fly a quadcopter in Gazebo
```

For everything else (hardware targets, parameters, flight modes, ROS 2), the official [PX4 User Guide](https://docs.px4.io/main/en/) applies.

## Credits and license

This work is built on PX4, created and maintained by the PX4 development team and its contributors under the [Dronecode Foundation](https://dronecode.org/). The full upstream history is kept in this repository.

PX4 is licensed under the [BSD 3-Clause License](LICENSE); this repository keeps the same license and all original copyright notices. "PX4" is a trademark of its owners; this is an independent line and is not an official PX4 release.

Maintained by [Mehmet Recep Aşkar](https://github.com/mrecepaskar).
