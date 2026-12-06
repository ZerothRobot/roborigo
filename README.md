# ZerothRobot:Roborigo

[**English**](README.md) | [Chinese](README.zh-CN.md)

**An open-source humanoid robot project for developers and makers.**

**Open-sourcing the birth of a humanoid robot.**
Print it. Build it. Train it. Make it move. And share it.

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![Open Source](https://img.shields.io/badge/project-open--source-brightgreen.svg)](https://github.com/ZerothRobot/roborigo)<br>
[![MuJoCo](https://img.shields.io/badge/simulation-MuJoCo-orange.svg)](https://mujoco.org/)
[![MuJoCo Warp](https://img.shields.io/badge/simulation-MuJoCo--Warp-orange.svg)](https://github.com/google-deepmind/mujoco_warp)
[![Isaac Lab](https://img.shields.io/badge/simulation-Isaac%20Lab-silver.svg)](https://isaac-sim.github.io/IsaacLab)
[![URDF and MJCF](https://img.shields.io/badge/description-URDF%20%2B%20MJCF-007ec6.svg)](https://github.com/ZerothRobot/roborigo-description)<br>
[![Motion Retargeting](https://img.shields.io/badge/workflow-motion%20retargeting-1f8acb.svg)](https://github.com/ZerothRobot/roborigo-retarget)
[![Reinforcement Learning](https://img.shields.io/badge/workflow-reinforcement%20learning-7b2cbf.svg)](https://github.com/ZerothRobot/roborigo-rl-mjlab)
[![Sim to Real](https://img.shields.io/badge/workflow-sim--to--real-2ea44f.svg)](https://github.com/ZerothRobot/roborigo-deploy)
[![3D Printable](https://img.shields.io/badge/hardware-3D%20printable-blueviolet.svg)](https://github.com/ZerothRobot/roborigo-hardware)

<div align="center">
  <img src="docs/assets/roborigo-real-photo.jpg" alt="Roborigo real-world photo" width="49%">
  <img src="docs/assets/roborigo-solidworks-front.jpg" alt="Roborigo SolidWorks front view" width="49%">
</div>

## About

Roborigo is a 3D-printed humanoid robot with modular actuators, released repository by repository.
It has **21 degrees of freedom** (12 in the legs, 1 in the torso, 8 in the arms),
**25 N·m × 6 (legs) + 10 N·m × 15 (arms, waist, ankles)** peak actuator torque,
and weighs **under 10 kg — about 9.89 kg measured, light enough to carry with one hand**.
It aims to make hands-on humanoid robotics research more accessible to developers and makers:

- **Printable** — Structural components can be made with a standard FDM 3D printer.
- **Replicable** — SolidWorks parts and assemblies are public; the complete BOM, assembly guide, and print parameters are still being prepared and will follow during the 2026 rollout.
- **Trainable** — Reinforcement learning workflows support multiple simulation backends.
- **Deployable** — Trained policies can be exported for use on the physical robot (deployment repository opens during 2026).
- **Extensible** — Designed to work with widely used and emerging robotics frameworks.

---

## Demos

![Roborigo frontal walking demo](docs/assets/roborigo-supermimic-walk.gif)

Walking motion. The solid gray robot shows the policy output, and the blue translucent figure shows the reference motion.
**All GIFs in this section are simulations, not on-robot footage.** On-robot validation records will be published together with the deployment repository.

### Dance demos

<table>
  <tr>
    <td align="center"><img src="docs/assets/roborigo-dance-best-mates.gif" alt="Roborigo Best Mates dance" width="100%"><br>Best Mates</td>
    <td align="center"><img src="docs/assets/roborigo-dance-chicken-dance.gif" alt="Roborigo Chicken Dance" width="100%"><br>Chicken Dance</td>
  </tr>
  <tr>
    <td align="center"><img src="docs/assets/roborigo-dance-robot-dance.gif" alt="Roborigo Robot Dance" width="100%"><br>Robot Dance</td>
    <td align="center"><img src="docs/assets/roborigo-dance-macarena.gif" alt="Roborigo Macarena dance" width="100%"><br>Macarena</td>
  </tr>
  <tr>
    <td align="center"><img src="docs/assets/roborigo-dance-ymca.gif" alt="Roborigo YMCA dance" width="100%"><br>YMCA</td>
    <td align="center"><img src="docs/assets/roborigo-dance-salsa.gif" alt="Roborigo Salsa dance" width="100%"><br>Salsa</td>
  </tr>
</table>

---

## Repositories

Roborigo consists of several independent repositories. This repository ([roborigo](https://github.com/ZerothRobot/roborigo)) is the documentation and repository index. Implementation lives in the component repositories. **There is no unified command entry point here.** Run commands from the relevant component repository.

| Repository | Status | Responsibility | Dependencies / entry points |
|---|---|---|---|
| **[roborigo-description](https://github.com/ZerothRobot/roborigo-description)** | `public` | **Authoritative robot description**<br>URDF / MJCF / meshes / joint definitions / actuator parameters | — |
| **[roborigo-rl-mjlab](https://github.com/ZerothRobot/roborigo-rl-mjlab)** | `public` | RL training backend A (mjlab + MuJoCo Warp) | description, retarget |
| **[roborigo-rl-isaaclab](https://github.com/ZerothRobot/roborigo-rl-isaaclab)** | `public` | RL training backend B (Isaac Lab) | description, retarget |
| **[roborigo-hardware](https://github.com/ZerothRobot/roborigo-hardware)** | `public` | Mechanical design / SolidWorks parts and assemblies<br>(BOM, assembly guide, print parameters and PCB to follow) | — |
| **[roborigo-supermimic](https://github.com/ZerothRobot/roborigo-supermimic)** | `public` | SuperMimic reproduction and Roborigo transfer experiments | description, retarget |
| **[zerothrobot-simulator](https://github.com/ZerothRobot/zerothrobot-simulator)** | `public` | Browser-based robot simulator with MuJoCo WASM and ONNX Runtime Web | description |
| **roborigo-deploy** | `opening in 2026` | Policy deployment and on-robot inference | description |
| **roborigo-appearance** | `opening in 2026` | Enclosures and DIY tools | hardware |
| **roborigo-navigation** | `opening in 2026` | Navigation and localization examples | description |
| **roborigo-pipeline** | `opening in 2026` | Development pipeline / packaging / distribution | all |
| **roborigo-retarget** | `opening in 2026` | Human-to-robot motion retargeting pipeline | description |

**Release plan:** the project spans **12 repositories** (this one plus 11 component repositories).
As of 2026-12, **7 are public** (this repository and the six `public` components above);
the remaining five open **during 2026**, completing the full development chain.
Repositories marked `opening in 2026` are not public yet — their directories and features must not be treated as available.

### Dependency map

```
                    roborigo-description   ★ authoritative source
                            │
        ┌───────────────────┼───────────────────┬──────────────────┐
        ▼                   ▼                   ▼                  ▼
  roborigo-retarget     roborigo-rl-mjlab  roborigo-rl-isaaclab  roborigo-deploy
  (motion retargeting)  (backend A)        (backend B)           (on-robot policy)
        │                   │                   │                  │
        └───────────────────┴───────────────────┴──────────────────┘
                            ▼
               roborigo (documentation / repository index)
```

**Key design principle:** All four consumers follow the joint order and actuator parameters defined by `roborigo-description`.

---

## Quick start

The public component repositories can be checked out as sibling directories (the current setup does not use Git submodules):

```
<workspace>/
├── roborigo/                  ← documentation / repository index
├── roborigo-description/
├── roborigo-rl-mjlab/
├── roborigo-rl-isaaclab/
├── roborigo-hardware/
├── roborigo-supermimic/
└── zerothrobot-simulator/
```

Install dependencies and run commands inside the relevant repository. The following example trains and replays a velocity-tracking policy with backend A:

```bash
conda activate roborigo_mjlab
cd roborigo-rl-mjlab

# Train a velocity-tracking policy
python scripts/train.py Roborigo-Flat

# Replay with the reference motion only
python scripts/play.py Roborigo-Flat --agent zero
```

> Refer to each component repository's README for its commands. This repository does not provide a unified command such as `make` or `uv run`.

---

## Documentation

| Document | Contents |
|---|---|
| [`docs/architecture.md`](docs/architecture.md) | System architecture and data flow |
| [`docs/naming.md`](docs/naming.md) | Naming conventions |

---

## Contributing

Roborigo is built by the community. Before contributing, please read:

- [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) — third-party components and their licenses

**For issues and code contributions related to a specific module, use its component repository.** Issues and pull requests in this repository are for the documentation and repository index, repository links and metadata, and cross-repository CI, packaging, distribution, and snapshots. The cross-repository pipeline is maintained in [`roborigo-pipeline`](https://github.com/ZerothRobot/roborigo-pipeline).

---

## License

This project is licensed under the [Apache License 2.0](LICENSE).

See [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) for third-party components and their licenses.
