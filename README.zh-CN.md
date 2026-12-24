<div align="center">
  <h1><img src="docs/assets/roborigo-motion.svg" width="100%" alt="Roborigo — Print it. Build it. Train it. Make it move. And share it."></h1>
  <p>
    <a href="https://huggingface.co/spaces/ZerothRobot/ZerothRobot-simulator">在线仿真</a> &ensp;
    <a href="#仓库索引">仓库索引</a> &ensp;
    <a href="https://zerothrobot.github.io/docs/assets/roborigo/roborigo-v0.2-assembly-zh.html?theme=slate">装配指南</a> &ensp;
    <a href="README.md">English</a>
  </p>
</div>

**Roborigo 是 Zeroth 推出的开源人形机器人项目。** 我们将 3D 打印、模块化关节与强化学习结合起来，希望让更多人能够亲手设计、制造和训练自己的人形机器人。

我们正逐步开放机械设计文件、机器人模型和训练代码。你可以从改进一个打印件开始，也可以直接在浏览器里操控 Roborigo，体验它如何行走、转向和登上台阶。

<table align="center">
  <tr>
    <td align="center" width="33%"><img src="docs/assets/roborigo-blender-build.gif" alt="Blender 装配动画" width="182"><br><sub>整机装配</sub></td>
    <td align="center" width="33%"><img src="docs/assets/roborigo-walk-debug.gif" alt="Roborigo 实机行走" width="182"><br><sub>实机行走</sub></td>
    <td align="center" width="33%"><img src="docs/assets/roborigo-demo-interaction.gif" alt="Roborigo 在 DDC 2026 现场" width="182"><br><sub>现场演示</sub></td>
  </tr>
</table>

**运动控制**　我们基于强化学习构建了 Roborigo 的基础运控系统，支持速度跟踪与动作跟踪。机器人可以按目标速度移动，也可以跟随输入的参考动作协调全身运动。我们已将仿真中训练的策略部署到地瓜机器人 RDK X5，并完成实机验证。

**智能交互**　我们在地瓜机器人 RDK S600 扩展实验平台上部署了视觉语言模型。你可以用自然语言描述目标，Roborigo 能结合视觉信息理解指令，自主完成部分任务。

## 快速开始

- **在线仿真**　打开[浏览器仿真器](https://huggingface.co/spaces/ZerothRobot/ZerothRobot-simulator)，无需安装即可体验运动控制。
- **组装机器人**　查看[三维装配指南](https://zerothrobot.github.io/docs/assets/roborigo/roborigo-v0.2-assembly-zh.html?theme=slate)，了解机械结构和装配方式。
- **训练运动策略**　根据仿真环境选择 [mjlab](https://github.com/ZerothRobot/roborigo-rl-mjlab) 或 [Isaac Lab](https://github.com/ZerothRobot/roborigo-rl-isaaclab) 训练仓库。

## 仓库索引

| 仓库 | 用途 |
|---|---|
| [roborigo-description](https://github.com/ZerothRobot/roborigo-description) | 机器人模型与参数 |
| [roborigo-hardware](https://github.com/ZerothRobot/roborigo-hardware) | 机械设计与装配模型 |
| [roborigo-retarget](https://github.com/ZerothRobot/roborigo-retarget) | 动作重定向 |
| [roborigo-rl-mjlab](https://github.com/ZerothRobot/roborigo-rl-mjlab) | 基于 mjlab 的强化学习 |
| [roborigo-rl-isaaclab](https://github.com/ZerothRobot/roborigo-rl-isaaclab) | 基于 Isaac Lab 的强化学习 |
| [roborigo-supermimic](https://github.com/ZerothRobot/roborigo-supermimic) | 参考动作跟踪 |
| [roborigo-WYS](https://github.com/ZerothRobot/roborigo-WYS) | 感知与运动控制 |
| [roborigo-PushMimic](https://github.com/ZerothRobot/roborigo-PushMimic) | 移动操作研究 |
| [zerothrobot-simulator](https://github.com/ZerothRobot/zerothrobot-simulator) | 浏览器仿真 |

<details>
<summary><strong>即将开放</strong></summary>

`roborigo-deploy`<br>
`roborigo-pipeline`<br>
`roborigo-mocap`<br>
`roborigo-rdk-gen`<br>
`roborigo-app`<br>
`roborigo-navigation`<br>
`roborigo-agent`<br>
`roborigo-game`

</details>

## 机器人参数

| 项目 | 参数 |
|---|---|
| 自由度 | 共 21 个，双腿 12 个，躯干 1 个，双臂 8 个 |
| 整机质量 | 9.89 kg |
| 机械结构 | FDM 3D 打印结构件与模块化关节 |
| 执行器峰值扭矩 | 25 Nm × 6，10 Nm × 15 |
| 电池规格 | 48 V，5 Ah |
| 运动控制平台 | RDK X5 |
| 模型与网格格式 | URDF、MJCF、STL |

## 研究方向

| 方向 | 下一步 |
|---|---|
| 具身智能与自主决策 | 让机器人根据任务目标选择运动技能，并在环境变化时调整执行计划。 |
| 移动操作 | 从简单的双臂操作开始，研究机器人如何在移动时协调双臂与步态。 |
| 全身运动控制 | 提高复杂动作的跟踪精度和稳定性，让连续动作之间的过渡更自然。 |
| 仿真与实机一致性 | 对比同一策略在仿真和实机上的表现，缩小两者的差异，提高策略在不同环境中的可靠性。 |

## 一起构建 Roborigo

我们希望 Roborigo 成为一个长期演进的开源人形机器人平台。一个更容易打印的零件、一段新的机器人动作、一份详细的装配记录，都能帮助下一位开发者。

欢迎分享你的 Roborigo。请在对应组件仓库提交 Issue 或 Pull Request。涉及多个仓库的问题，请在[主仓库提交 Issue](https://github.com/ZerothRobot/roborigo/issues)，并附上所用版本、复现步骤和实际表现。引入第三方代码、模型或数据时，请注明来源与许可证。

如果 Roborigo 对你有帮助，欢迎在 [GitHub](https://github.com/ZerothRobot/roborigo) 上给项目一颗 ⭐。

**Print it. Build it. Train it. Make it move. And share it.**

[第三方声明](THIRD_PARTY_NOTICES.md)

## 许可证

本仓库采用 [Apache License 2.0](LICENSE)。
