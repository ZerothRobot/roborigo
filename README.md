<div align="center">
  <h1><img src="docs/assets/roborigo-motion.svg" width="100%" alt="Roborigo — Print it. Build it. Train it. Make it move. And share it."></h1>
  <p>
    <a href="https://huggingface.co/spaces/ZerothRobot/ZerothRobot-simulator">Simulator</a> &ensp;
    <a href="#repositories">Repositories</a> &ensp;
    <a href="https://zerothrobot.github.io/docs/assets/roborigo/roborigo-v0.2-assembly-zh.html?theme=slate">Assembly&nbsp;Guide</a> &ensp;
    <a href="README.zh-CN.md">中文</a>
  </p>
</div>

**Roborigo is an open-source humanoid robot from Zeroth.** We bring together 3D printing, modular joints and reinforcement learning so more people can design, build and train their own humanoid robots.

We’re sharing mechanical designs, robot models and training code as the project grows. Start by refining a printed part, or take Roborigo for a walk in your browser and try climbing a flight of stairs.

<table align="center">
  <tr>
    <td align="center" width="33%"><img src="docs/assets/roborigo-blender-build.gif" alt="Blender assembly animation" width="182"><br><sub>Assembly</sub></td>
    <td align="center" width="33%"><img src="docs/assets/roborigo-walk-debug.gif" alt="Roborigo walking on hardware" width="182"><br><sub>Walking</sub></td>
    <td align="center" width="33%"><img src="docs/assets/roborigo-demo-interaction.gif" alt="Roborigo at the DDC 2026 live demo" width="182"><br><sub>Live demo</sub></td>
  </tr>
</table>

**Motion Control.** Roborigo uses reinforcement learning for velocity tracking and motion tracking. It can move at a commanded velocity or coordinate its whole body to follow a reference motion. We deployed policies trained in simulation to the D-Robotics RDK X5 and validated them on the physical robot.

**Intelligent Interaction.** We use the D-Robotics RDK S600 as an optional platform for experiments with a vision-language model. You can describe a goal in your own words. Roborigo uses visual information to interpret your instructions and can complete some tasks autonomously.

## Quick Start

- **Try the Simulator.** Control Roborigo in the [browser simulator](https://huggingface.co/spaces/ZerothRobot/ZerothRobot-simulator). No installation is required.
- **Build Your Robot.** Plan your build with the [3D assembly guide in Chinese](https://zerothrobot.github.io/docs/assets/roborigo/roborigo-v0.2-assembly-zh.html?theme=slate).
- **Train a Motion Policy.** Choose the [mjlab](https://github.com/ZerothRobot/roborigo-rl-mjlab) or [Isaac Lab](https://github.com/ZerothRobot/roborigo-rl-isaaclab) repository for your simulation environment.

## Repositories

| Repository | Purpose |
|---|---|
| [roborigo-description](https://github.com/ZerothRobot/roborigo-description) | Robot models and parameters |
| [roborigo-hardware](https://github.com/ZerothRobot/roborigo-hardware) | Mechanical design and assembly models |
| [roborigo-retarget](https://github.com/ZerothRobot/roborigo-retarget) | Motion retargeting |
| [roborigo-rl-mjlab](https://github.com/ZerothRobot/roborigo-rl-mjlab) | Reinforcement learning with mjlab |
| [roborigo-rl-isaaclab](https://github.com/ZerothRobot/roborigo-rl-isaaclab) | Reinforcement learning with Isaac Lab |
| [roborigo-supermimic](https://github.com/ZerothRobot/roborigo-supermimic) | Reference motion tracking |
| [roborigo-WYS](https://github.com/ZerothRobot/roborigo-WYS) | Perception and motion control |
| [roborigo-PushMimic](https://github.com/ZerothRobot/roborigo-PushMimic) | Loco-manipulation research |
| [zerothrobot-simulator](https://github.com/ZerothRobot/zerothrobot-simulator) | Browser simulation |

<details>
<summary><strong>Coming soon</strong></summary>

`roborigo-deploy`<br>
`roborigo-pipeline`<br>
`roborigo-mocap`<br>
`roborigo-rdk-gen`<br>
`roborigo-app`<br>
`roborigo-navigation`<br>
`roborigo-agent`<br>
`roborigo-game`

</details>

## Specifications

| Item | Value |
|---|---|
| Degrees of freedom | 21 in total, with 12 in the legs, 1 in the torso and 8 in the arms |
| Mass | 9.89 kg |
| Structure | FDM-printed parts and modular joints |
| Peak actuator torque | 25 Nm × 6, 10 Nm × 15 |
| Battery | 48 V, 5 Ah |
| Motion control platform | RDK X5 |
| Model and mesh formats | URDF, MJCF, STL |

## Research Directions

| Area | Next steps |
|---|---|
| Embodied AI and decision-making | Select motion skills based on the task and adapt the plan as the environment changes. |
| Loco-manipulation | Start with simple two-arm tasks and study how to coordinate arm movements with walking. |
| Whole-body control | Improve tracking accuracy and stability during complex movements and smooth the transitions between them. |
| Sim-to-real transfer | Compare the same policy in simulation and on hardware, reduce differences in behavior and improve reliability across environments. |

## Join the Community

We want Roborigo to grow with the people who build it. A part that’s easier to print, a new motion or a detailed assembly note can help the next builder.

Show us what you’ve built. Open issues and pull requests in the relevant component repository. For problems that span repositories, [open an issue here](https://github.com/ZerothRobot/roborigo/issues) with the version, steps to reproduce the problem and what you observed. Include the source and license when contributing third-party code, models or data.

If you find Roborigo useful, give the project a ⭐ on [GitHub](https://github.com/ZerothRobot/roborigo).

**Print it. Build it. Train it. Make it move. And share it.**

[Third-party notices](THIRD_PARTY_NOTICES.md)

## License

This repository uses the [Apache License 2.0](LICENSE).
