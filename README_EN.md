<div align="center">
  <h1>Roborigo</h1>
  <p><a href="README.md">简体中文</a> ｜ <strong>English</strong></p>
  <h3>Print it. Build it. Train it. Make it move. And share it.</h3>
  <p><strong>Open-sourcing the birth of a humanoid robot.</strong></p>
  <p>
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache--2.0-2563EB" alt="License"></a>
    <img src="https://img.shields.io/badge/Version-v0.5-111827" alt="Version v0.5">
    <img src="https://img.shields.io/badge/21-DoF-16A34A" alt="21 DoF">
    <img src="https://img.shields.io/badge/FDM-Printable-CA8A04" alt="FDM Printable">
    <img src="https://img.shields.io/badge/RDK-X5-EA580C" alt="RDK X5">
  </p>
  <p>
    <strong>v0.5 · 2026-12-07</strong><br>
    <sub>12 repositories · 8 public · 4 more scheduled to open in 2026<br>
    Refer to the GitHub organization's public repository list and each repository's documentation for current availability and licensing</sub>
  </p>
  <img src="docs/assets/roborigo-real-photo.jpg" alt="Roborigo physical prototype and development setup" width="900">
  <br><sub>The Roborigo physical prototype and development setup</sub>
</div>

---

<h2 align="center">We Are Not Building Just Another Open-Source Humanoid Robot</h2>

<p align="center">We are open-sourcing the <strong>process of bringing a humanoid robot to life</strong>,<br>so that every replication, improvement, and discovery can be shared and carried forward.</p>

Roborigo is designed for robotics developers, students, and makers. It serves as a model for **engineering reproducibility and hardware co-creation** within the Yuandian developer ecosystem, and as an open-source hardware and R&D knowledge base expanded by its community.

The problem is not that the world lacks open-source robots. It is that:

- **Downloadable code does not necessarily mean a reproducible robot.**
- **A working motion does not necessarily mean the R&D process can be carried forward.**

Rather than treating a single motion-control algorithm or individual action as the finished work, we aim to connect the complete pipeline:

```text
Print → Assemble → Calibrate → Simulate → Train → Deploy → Validate on robot → Share
```

Live demonstrations provide evidence that this pipeline has closed the loop in the real world; **the R&D loop and knowledge sharing are at the heart of Roborigo.**

## What the Current Version Includes

Roborigo is based on a humanoid robot with 21 degrees of freedom (12 in the legs, 1 in the torso, and 8 in the arms), modular actuators, and an FDM-printable structure. The complete robot weighs **under 10 kg, measured at approximately 9.89 kg, and can be carried with one hand**. Peak actuator torque is **25 N·m × 6 (legs) + 10 N·m × 15 (arms, waist, and ankles)**. Mechanical design, a unified robot description, motion generation, policy training, RDK X5 deployment, and runtime validation are organized within one project.

| Stage | Current content | Current progress |
|---|---|---|
| Printing and structure | V0.2 SolidWorks parts and assemblies, 21-DoF prototype, modular actuators | CAD is public; complete printing parameters and material specifications are being prepared |
| Assembly and BOM | Reference `BOM.xlsx` with price snapshots, procurement summaries, and two wire-by-wire harness tables; mechanical design and assembly experience | Reference BOM is public; assembly and calibration guides are being prepared |
| Calibration | Motor status reading, read-only EEPROM checks, zero-position calibration, readback, and retesting tools | Real-world records are available; verify zero positions and joint mapping when replicating a robot |
| Unified description | URDF / MJCF / meshes, joint ordering, limits, IMU and actuator parameters | `roborigo-description` is the shared reference; the URDF v2.2 asset package is public, with legacy assets archived as URDF_v0 |
| Simulation and training | Motion retargeting, mjlab / Isaac Lab training backends, motion-tracking experiments, ONNX export | Covers simulation training, motion tracking, and model export; some components follow upstream licenses |
| Deployment | C++17, ONNX Runtime, SocketCAN FD, startup checks, protection, telemetry, and a browser console | Native RDK X5 builds and standing-hold records are available |
| Validation | Automated tests, golden offline regression, onboard checks, runtime logs, and real-world records | Tests, regressions, onboard checks, and real-world records are archived by category |
| Sharing | Public repositories, rebuild manuals, calibration logs, failure records, and demo scripts | Replication cases and community contribution workflows continue to expand |

<p align="center">
  <img src="docs/assets/roborigo-blender-joints.gif" alt="Range of motion and limits for all 21 joints" width="720"><br>
  <sub>Blender animation labeling each motor ID, motion limit, and torque class to explain the robot's structure</sub>
</p>

<h3 align="center">Real-Robot and Simulation Footage</h3>

<p align="center">
  <img src="docs/assets/roborigo-supermimic-walk.gif" alt="Roborigo walking simulation comparing policy output with reference motion" width="800"><br>
  <sub>Walking simulation: the solid gray robot shows the policy output, and the blue translucent figure shows the reference motion</sub>
</p>

<p align="center">
  <img src="docs/assets/roborigo-blender-walk.gif" alt="Roborigo walking and velocity-tracking visualization" width="720"><br>
  <sub>Blender animation: commanded and tracked velocities in the simulation are shown in the lower-left corner</sub>
</p>

<p align="center">
  <img src="docs/assets/roborigo-demo-interaction.gif" alt="DDC 2026 live demonstration featuring Roborigo interacting with other robots" width="360"><br>
  <sub>DDC 2026 live demonstration: Roborigo interacts with RP0-vbot, Qiyuan Q1, and other robots</sub>
</p>

## A Shared Description Connecting Models, Training, and the Real Robot

`roborigo-description` centrally maintains geometry, kinematics, joint ordering, limits, and actuator parameters, reducing model drift across motion retargeting, training, and deployment.

```text
Human or source-robot motion data
        │
        ▼
roborigo-retarget: motion retargeting and quality checks
        │  Roborigo joint trajectories
        ▼
roborigo-rl-mjlab / roborigo-rl-isaaclab: policy training
        │  checkpoint
        ▼
ONNX model + task configuration + golden validation assets
        │
        ▼
roborigo-deploy on RDK X5
        │  Observation assembly, policy inference, state transitions,
        │  protection, and logging
        ▼
SocketCAN FD → targets and feedback for 21 joint actuators
        │
        ▼
Real-world validation, failure records, configurations,
and improvements shared again
```

Each stage produces inspectable inputs for the next. Validation results then return to the public knowledge base, forming a continuously improving R&D loop.

## How RDK X5 and S600 Contribute

The computing platform uses a **cerebellum + brain** division of labor: **RDK X5 is the motion-control cerebellum**, while **S600 is the interaction brain for local vision**.

RDK X5 handles Roborigo's policy inference, state processing, real-time control, demo interaction, and evidence recording. S600 runs two vision models concurrently on the board. All inference is local, and images do not leave the event LAN:

- **Motion recognition**: YOLO11n-pose (BPU) tracks people frame by frame and recognizes a wave when a wrist is raised above the shoulder and moves left and right within approximately 2.5 seconds. Median processing time is **7.7 ms per frame**, including approximately 2 ms of BPU inference. The AI assistant Xiaozhi then initiates a greeting. Frame-by-frame pose tracking is used to recognize this continuous motion.
- **Scene understanding**: Qwen3-VL-2B (w4 quantized, BPU) interprets the live camera feed or game footage and generates a Chinese description in approximately **0.2–0.5 seconds**. Xiaozhi uses the description to respond and make decisions. The model is integrated through an OpenAI-compatible API.

S600 has been validated in live on-robot runs. On the evening of 2026-12-06, Xiaozhi initiated a verbal welcome approximately 1 second after S600 recognized a person waving. From 2026-12-04 to 2026-12-06, Xiaozhi processed 25 visual queries—21 from the live camera and 4 from game footage—**all answered by S600, with 0 falling back to the cloud**. This was noticeably faster than cloud-based image understanding at approximately 1.6 seconds. Both models run concurrently without slowing each other down. Pose recognition uses a wired connection, while image understanding uses Wi-Fi. If S600 disconnects, wave recognition falls back to MediaPipe on a local laptop and image understanding falls back to the cloud; both automatically switch back when S600 reconnects.

In the current configuration, Xiaozhi's conversational service runs in the cloud, while S600 handles local vision. Wave recognition supports the raised-hand, left-and-right waving gesture.

The current deployment environment is **RDK X5 V1.0, Ubuntu 22.04.5 LTS, aarch64, and ONNX Runtime 1.22.0**. The final task configuration uses `roborigo-flat-v22-amp025-0000.onnx` (flat v2.2 drC amp025 foot-lift version, iteration 28350; see `config/task/posture.conf`).

| Item | Current implementation |
|---|---|
| Policy activation | After startup checks, use the browser, keyboard, or gamepad to transition between M posture and P policy; X / STOP triggers an emergency stop |
| Model input | The past 4 frames at 72 dimensions each, totaling 288 dimensions: angular velocity, gravity direction, velocity commands, joint positions and velocities, and the previous action |
| Model output | 21-dimensional action increments, integrated, clipped, checked against feedback, and processed by a state machine to produce joint targets |
| Operating frequency | 50 Hz policy inference and 200 Hz low-level control |
| Actuator communication | Four SocketCAN FD channels connect to 21 joint actuators, reading feedback and sending targets |
| Operator interface | Local browser console with a digital twin, phase, feedback age, voltage, velocity commands, and gamepad input |
| Reproduction tools | Environment setup, asset verification, on-board builds, configuration freezing, offline self-checks, and an independent runtime directory |
| Runtime evidence | Telemetry, events, pre-anomaly windows, parameter snapshots, and real-world videos stored separately |

Standing hold has been validated on the physical robot, with steady-state feedback age of approximately 10 ms. Live records from 2026-12-05 to 2026-12-06 show that **velocity-tracking walking has been achieved on the physical robot**: body tilt during walking was approximately 1–4°, with current draw of 2.6–3.4 A against an 8 A current limit. During one session, feedback from three motors in the right arm was interrupted. The issue was traced to a physical connection, which was reconnected; the interruption did not recur.

<p align="center">
  <img src="docs/assets/roborigo-walk-debug.gif" alt="Roborigo on-robot debugging footage" width="360"><br>
  <sub>Roborigo on-robot debugging footage</sub>
</p>

In addition to our own flat ONNX pipeline, the team adapted the G3 walking policy on site (Python + NumPy forward pass, `.npz` weights). To accommodate differences in observation definitions, elbow and shoulder axes, and action scaling, the current implementation controls 12 leg joints and the waist. Full-ID scanning, read-only observation, and staged startup were used to validate stepping and velocity-tracking walking.

Offline regression verifies inference and data consistency. When `device_calls=0`, no hardware is accessed.

## Engineering Materials and Current Progress

### Engineering Materials

- **Hardware design**: Roborigo V0.2 SolidWorks parts and assemblies, reference `BOM.xlsx` with price snapshots and two wiring-harness tables, bilingual hardware documentation, and licenses.
- **Robot description**: The URDF v2.2 asset package is public, with legacy assets archived as URDF_v0. Robot mass is recorded using two references: approximately 9.55 kg from the model sum and approximately 9.89 kg from physical measurement.
- **Deployment rebuild**: `docs/REBUILD.md` covers system setup, asset verification, CAN routing, on-board builds, and startup.
- **Demo workflow**: `docs/DEMO_SCRIPT.md` records action validation status, startup, shutdown, recovery, and fault handling.
- **Calibration knowledge**: `docs/ZERO_CALIBRATION.md` preserves tools, formulas, real-world logs, misdiagnoses, and recovery procedures.
- **Runtime evidence**: `docs/EVIDENCE.md` describes summaries, events, window aggregation, and tick-by-tick records leading up to anomalies.
- **Software validation**: Project records include 42 retarget tests, 49 pipeline tests, 14 web tests, and the existing `speech_ft3` 499-frame offline regression, covering their respective modules and workflows.

These deployment documents are located in the `jax-deploy` branch of `roborigo-deploy` and will be released with that repository.

### Ongoing Improvements

- The hardware repository includes the reference `BOM.xlsx`. Assembly and calibration guides, printing parameters and material recommendations, and electronics and PCB design files are being prepared for future release.
- Velocity-tracking walking was validated on the physical robot from 2026-12-05 to 2026-12-06. The team will continue collecting real-world data over longer periods and across more scenarios.
- The console layout is constrained at 1366 × 768 resolution and benefits from a larger display or layout adjustments.
- The current G3 adaptation covers 12 leg joints and the waist.
- Protection mechanisms include refusing policy entry, returning to M and holding, disabling actuators before exit, and hardware and software emergency stops. Graded degradation events are included in runtime logs.
- The main project uses Apache-2.0; third-party code, models, and data follow their respective licenses.
- Extension modules such as `roborigo-appearance` and `roborigo-navigation` are under active development.
- Validation materials are organized into automated tests, simulation, offline regression, onboard checks, and real-world runs.

## How to Reproduce

<p align="center">
  <img src="docs/assets/roborigo-blender-build.gif" alt="Assembly from individual parts to a complete robot" width="360"><br>
  <sub>Blender animation illustrating the assembly process from individual parts and modules to the complete robot</sub>
</p>

### 1. Get the Code

Place the core components in sibling directories:

```text
<workspace>/
├── roborigo/
├── roborigo-description/
├── roborigo-rl-mjlab/
├── roborigo-rl-isaaclab/
├── roborigo-hardware/
├── roborigo-supermimic/
├── roborigo-retarget/
└── zerothrobot-simulator/
```

The main repository provides documentation and a component index. Install and run each component in its own directory; refer to the corresponding repository for availability and licensing.

`roborigo-deploy`, `roborigo-pipeline`, `roborigo-appearance`, and `roborigo-navigation` are not yet public and are scheduled to open in 2026. `roborigo-retarget` is public under the MIT License. The eight repositories marked as public in the repository guide can currently be cloned.

Deployment reproduction materials are located in the `jax-deploy` branch of `roborigo-deploy`. Once the repository is public, obtain them with:

```bash
git clone -b jax-deploy https://github.com/ZerothRobot/roborigo-deploy.git
cd roborigo-deploy
```

### 2. Prepare the Environment

- Training and retargeting: Python 3.10+; prepare dependencies and any additional models or data according to each component's README.
- Deployment: RDK X5, Ubuntu 22.04.5, CMake 3.16+, g++ 11+, and ONNX Runtime 1.22.0.
- Hardware: A matching 21-axis robot, CAN FD interfaces, IMU, power supply, external support, and a working emergency stop.

Run the following in the deployment directory on RDK X5:

```bash
# Configure and verify the environment
sudo bash tools/setup_board.sh
bash tools/setup_board.sh --check

# Verify model, golden, mesh, and script assets
python3 tools/verify_deploy.py

# Build on the board and run offline checks
export ROBORIGO_ORT_DIR=/opt/onnxruntime-1.22.0
bash tools/build_board.sh
bash tests/run_all.sh
```

See `docs/REBUILD.md` for complete dependencies, hardware requirements, and troubleshooting. Check physical wiring and CAN routing before deployment.

### 3. Start the Console

```bash
bash tools/start_console.sh
```

Then open `http://<board-ip>:8080`. To stop the console:

```bash
bash tools/stop_console.sh
```

Before operating the physical robot, confirm the robot variant, joint mapping, zero positions, power supply, external support, operating area, and emergency stop. Perform read-only, offline, and staged checks first, then transition to the policy according to the current phase. Keep entry checks, feedback checks, and safety limits enabled throughout operation.

### 4. Train and Export Policies

Prepare each training backend according to its repository README. Preserve the following items with every exported policy:

- ONNX model and source version;
- Task configuration, observation definitions, and action definitions;
- Golden or equivalent validation assets;
- Consistency checks between training and deployment parameters;
- Simulation, offline, and real-world validation results.

The release scope of some retargeting and training components is subject to third-party licenses. Read the corresponding `THIRD_PARTY_NOTICES.md` before reproduction.

## DDC 2026: Pre-Event Foundation and On-Site Additions

### Pre-Event Foundation

Before the event, the project already included the physical robot and mechanical design, a unified robot description, motion retargeting and training experiments, 21-axis deployment control, selected calibration and bus diagnostics, automated tests, and offline regression. Pre-event R&D materials are archived in the event submission records and corresponding versions.

### On-Site Additions

The on-site additions focus not simply on more isolated actions, but on making the existing technical foundation easier to reproduce, operate, document, and share.

| Addition | Completed work | Code and evidence |
|---|---|---|
| Deployment reproduction | Environment setup, asset verification, rebuild-from-scratch manual, and common commands | `roborigo-deploy`: `e6c2b97`, `259e89d` |
| Demo pipeline | Browser panel, gamepad, service auto-start, configuration freezing, phase-based transitions, and demo script | `roborigo-deploy`: `6d3c02a`, `a89a058`, `2e1a86d` |
| Policy and on-robot adaptation | Measured CAN routing, posture policy and validation assets, final task configuration; G3 leg-and-waist adaptation, full-ID scanning, and read-only observation tools | `roborigo-deploy`: `5d64d3d`, `7506214` |
| Calibration and failure knowledge | Recalibrated torso motor 13 on 2026-12-04 with a residual of +0.745°; added retest and fault records; traced the right-arm feedback interruption to a physical connection and restored operation | `docs/ZERO_CALIBRATION.md` |
| Hardware release | V0.2 CAD, bilingual documentation and licenses, and reference `BOM.xlsx` | [`5907ade`](https://github.com/ZerothRobot/roborigo-hardware/commit/5907ade), [`8a3670a`](https://github.com/ZerothRobot/roborigo-hardware/commit/8a3670a), [`26619ab`](https://github.com/ZerothRobot/roborigo-hardware/commit/26619ab) |
| Robot description | Released the URDF v2.2 asset package, archived legacy assets, and revised mass and actuator parameter conventions | [`68bc1a4`](https://github.com/ZerothRobot/roborigo-description/commit/68bc1a4), [`257c8df`](https://github.com/ZerothRobot/roborigo-description/commit/257c8df) |
| S600 local vision | YOLO11n-pose wave recognition (7.7 ms median per frame) + Qwen3-VL-2B image understanding (0.2–0.5 seconds); Xiaozhi initiates a welcome approximately 1 second after a wave; all 25 visual queries answered locally | On-site measurements from 2026-12-04 to 2026-12-06 |
| Multi-robot coordination and virtual-real integration | Xiaozhi coordinates two physical robots, Roborigo Gen 2 and Gen 3; Unity digital avatar synchronized with real-robot combat, camera feed integrated into the game, and voice control | On-site runtime records; 20 in-game StudentVerify checks |
| Final on-robot results | Standing hold recorded; velocity-tracking walking achieved from 2026-12-05 to 2026-12-06, with approximately 1–4° tilt and 2.6–3.4 A current draw | Live-demo and on-robot debugging GIFs in this document |

### Multi-Robot Coordination and Virtual-Real Integration

The on-site demonstration brings Roborigo together as an integrated system: one AI assistant, two physical robots (Roborigo Gen 2 and Gen 3), and one Unity digital avatar.

- **Unified multi-robot control**: The same Xiaozhi AI assistant controls both physical robots through a UDP relay protected by HMAC verification and restricted to commands from two on-site hosts. Gen 2 performs punches, cheers, dance moves, dog-mode transformation, walking a few steps, and stopping; Gen 3 walks and stops. The same assistant controls both the game and the physical robots.
- **Unity digital avatar**: The Roborigo digital avatar appears in a customizable battle game with a loadout bay (6 paint schemes and 5 heads), structural visualization, dog-mode transformation using the physical robot's quadruped reference motion, and a mech battlefield level with four weapons, autonomous driving, and manual takeover at any time. Every keyboard-and-mouse operation is also available through Xiaozhi voice commands, and conversation text is displayed directly in the game.
- **Virtual-real integration**: Game combat states are synchronized to the physical Roborigo Gen 2. Its waist follows in-game turning up to ±30°, its elbows bend to raise the weapon when firing, and its legs remain stationary; synchronization is disabled by default. An ESP32 wireless camera streams live footage into the game at approximately 10 fps in-game, limited by the camera's original stream of approximately 6 fps. When S600 recognizes a wave, Xiaozhi initiates a welcome in the game; this feature is disabled by default, has a 20-second cooldown, and does not interrupt ongoing speech.
- **Validation**: Xiaozhi's tools for changing outfits and heads, adjusting viewpoints, entering dog mode, starting and pausing sorties, driving, and selecting weapons were all tested in the running game. The game also completed 20 StudentVerify self-checks. See “How RDK X5 and S600 Contribute” for wave-recognition and image-understanding measurements.

Runtime configuration: The game uses procedurally generated art and runs in the Unity Editor's Play mode. Combat synchronization currently connects to Roborigo Gen 2, while turning synchronization for Gen 3 is under development. On-site network records show two full switch outages on 2026-12-06, each lasting approximately 2 minutes, during which camera and real-robot integration paused.

<h2 align="center">And Share It: Replication Is Not the Finish Line</h2>

Sharing means more than publishing photos and videos. It also includes:

- Structural parts, CAD, BOM, and printing parameters;
- Assembly sequences, wiring, zero positions, and calibration methods;
- Robot descriptions, training configurations, models, and validation assets;
- Deployment environments, commands, parameter snapshots, and fault recovery;
- Failure records, operating conditions, manual intervention, and validation results.

You can start at any stage without rebuilding the entire robot from scratch:

```text
Replicate or modify → Record versions and parameters → Validate at the relevant level
                  → Share code, documentation, failures, and results
                  → Enable the next developer to continue
```

Each replication or improvement record should answer at least these questions:

1. Which version did you start from, and what did you change?
2. What structure, configuration, models, and dependencies did you use?
3. Which simulation, offline, onboard, or real-world validations did you perform?
4. What succeeded, what failed, and what manual intervention was required?
5. Where should the next developer begin?

For module-specific issues and pull requests, use the corresponding component repository. The main repository accepts improvements to documentation, indexes, and cross-repository narratives. Replication cases, hardware modifications, and validation records can continue to grow within the Yuandian developer ecosystem.

### One Contribution, Three Channels of Dissemination

- **Public GitHub repositories and READMEs**: Make the work readable and reproducible.
- **DDC showroom cards and detailed introductions**: Make the work discoverable and understandable.
- **Case contributions to the D-Robotics community and the Yuandian developer ecosystem**: Carry replication experience, hardware improvements, and R&D knowledge forward.

Reproduce on GitHub, discover through DDC, and build on the work through Yuandian—these are three parts of the same sharing pipeline.

## Repository Guide

The complete project comprises **12 repositories**: the main repository and 11 component repositories. As of 2026-12-07, **8 are public**, including `roborigo-retarget` under the MIT License. The remaining 4 component repositories are scheduled to open in **2026**, completing the open-source R&D pipeline.

Refer to the component guide in the main repository's [`README.zh-CN.md`](https://github.com/ZerothRobot/roborigo) for current status.

| Repository | Status | Responsibility |
|---|---|---|
| [roborigo](https://github.com/ZerothRobot/roborigo) | Public | Documentation and component index |
| [roborigo-description](https://github.com/ZerothRobot/roborigo-description) | Public | Authoritative robot description; URDF v2.2 asset package is public, with legacy assets archived as URDF_v0 |
| [roborigo-hardware](https://github.com/ZerothRobot/roborigo-hardware) | Public | SolidWorks parts and assemblies and reference `BOM.xlsx`; assembly guides, printing parameters, and PCB materials to follow |
| [roborigo-rl-mjlab](https://github.com/ZerothRobot/roborigo-rl-mjlab) | Public | mjlab + MuJoCo-Warp training backend |
| [roborigo-rl-isaaclab](https://github.com/ZerothRobot/roborigo-rl-isaaclab) | Public | Isaac Lab training backend |
| [roborigo-supermimic](https://github.com/ZerothRobot/roborigo-supermimic) | Public | SuperMimic reproduction and Roborigo transfer experiments |
| [roborigo-retarget](https://github.com/ZerothRobot/roborigo-retarget) | Public | Motion retargeting and quality checks (MIT License) |
| [zerothrobot-simulator](https://github.com/ZerothRobot/zerothrobot-simulator) | Public | Browser-based robot simulation with MuJoCo WASM + ONNX Runtime Web |
| roborigo-deploy | Private; scheduled to open in 2026 | RDK X5 policy deployment, on-robot control, and validation; current materials are in the `jax-deploy` branch |
| roborigo-pipeline | Private; scheduled to open in 2026 | Cross-repository workflows, packaging, and distribution |
| roborigo-appearance | Private; scheduled to open in 2026 | Enclosures and DIY assistance tools |
| roborigo-navigation | Private; scheduled to open in 2026 | Navigation, localization, and other extension examples |

<h2 align="center">Online Experience</h2>

<p align="center"><strong><a href="https://huggingface.co/spaces/ZerothRobot/ZerothRobot-simulator">Launch the Browser Simulator · Hugging Face</a></strong></p>

<h2 align="center">License</h2>

<p align="center">The main project is licensed under <a href="LICENSE"><strong>Apache License 2.0</strong></a>.<br>Refer to the corresponding documentation for the licenses of individual repositories, third-party components, models, data, and media assets.</p>

---

<div align="center">
  <h3>Print it. Build it. Train it. Make it move. And share it.</h3>
  <p><strong>Open-sourcing the birth of a humanoid robot.</strong></p>
  <p>Building a robot completes one stage. Sharing, replicating, and improving it allow it to grow.<br><strong>The Yuandian developer ecosystem aims to make every creation the starting point for the next.</strong></p>
</div>
