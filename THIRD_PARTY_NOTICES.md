# Third-Party Notices

Roborigo 使用了若干第三方组件。本文件列出这些组件的来源、许可证与版权声明。

> 注：下表中的 `ccrpRepo/robot_retargeter` **并非开源许可组件**——其上游未声明任何许可证，
> 详见「内嵌第三方组件」一节的说明。

---

## 直接依赖

### mjlab

- **来源**：<https://github.com/mujocolab/mjlab>
- **许可证**：Apache License 2.0
- **版权**：Copyright The MjLab Developers

### MuJoCo / MuJoCo-Warp

- **来源**：<https://github.com/google-deepmind/mujoco>、<https://github.com/google-deepmind/mujoco_warp>
- **许可证**：Apache License 2.0
- **版权**：Copyright Google DeepMind

### Isaac Lab

- **来源**：<https://github.com/isaac-sim/IsaacLab>
- **许可证**：BSD 3-Clause
- **版权**：Copyright (c) 2024, The Isaac Lab Project Developers

### RSL-RL

- **来源**：<https://github.com/leggedrobotics/rsl_rl>
- **许可证**：BSD 3-Clause
- **版权**：Copyright (c) 2021, ETH Zurich, Robotic Systems Lab

### 参考实现（未内嵌）

- [GMR (General Motion Retargeting)](https://github.com/Yanjieze/GMR) — MIT License，Copyright 2025 Yanjieze。

### mink

- **来源**：<https://github.com/kevinzakka/mink>
- **许可证**：Apache License 2.0
- **版权**：Copyright Kevin Zakka

---

## 内嵌第三方组件

### 已内嵌

以下组件以源码或文档形式内嵌于本项目，其许可证原文必须随附保留。

| 组件 | 位置 | 许可证 | 版权 |
|---|---|---|---|
| ccrpRepo/robot_retargeter | `roborigo-retarget/` | **上游未声明许可证**（默认保留所有权利） | ccrpRepo © 2026（同组织 `wbc_fsm` 自署「ccrpRepo / ZSTU Robotics」） |
| BeyondMimic (whole_body_tracking) | `roborigo-rl-isaaclab/` | MIT | Copyright (c) 2024, The Isaac Lab Project Developers |

### ccrpRepo/robot_retargeter（迁移进 `roborigo-retarget`）

- **来源**：<https://github.com/ccrpRepo/robot_retargeter>
- **版权**：ccrpRepo © 2026（`robot_retargeter` 自身未标注版权主体；同组织 `wbc_fsm` 自署「ccrpRepo / ZSTU Robotics © 2026」）
- **许可证**：**上游未声明任何许可证**。经核对：仓库根目录没有 `LICENSE` / `NOTICE` / `COPYING`，
  中英文 README 中也没有许可证章节，GitHub 的 license 字段为空。按默认规则属于「保留所有权利」。
- **⚠️ 限制**：上游未授予明确许可证，迁移部分的再分发范围以上游作者的实际约定为准。
- **本地修改清单**：见 [`roborigo-retarget`](https://github.com/ZerothRobot/roborigo-retarget) 的 `THIRD_PARTY_NOTICES.md`

> `roborigo-retarget` 以 MIT 许可证发布（见该仓库的 `LICENSE`）；涉及上游迁移部分时，
> 需同时遵循上游约定，本文件不转授任何权利。

### BeyondMimic（whole_body_tracking，迁移进 `roborigo-rl-isaaclab`）

- **来源**：<https://github.com/HybridRobotics/whole_body_tracking>
- **许可证**：MIT License
- **版权**：Copyright (c) 2024, The Isaac Lab Project Developers
- **许可证原文**：[`LICENSES/MIT-LICENCE.txt`](https://github.com/ZerothRobot/roborigo-rl-isaaclab/blob/main/LICENSES/MIT-LICENCE.txt)
- **本地修改清单**：见 [`roborigo-rl-isaaclab`](https://github.com/ZerothRobot/roborigo-rl-isaaclab/blob/main/THIRD_PARTY_NOTICES.md) 的 `THIRD_PARTY_NOTICES.md`

> MIT 与 Apache-2.0 兼容：`roborigo-rl-isaaclab` 自身按 Apache-2.0 使用，
> 迁移部分保留上游 MIT 的版权与许可声明即可。
> 相关动作数据派生自 LAFAN1（CC BY-NC-ND 4.0），仅限内部研究使用。

### ONNX Runtime

- **来源**：<https://github.com/microsoft/onnxruntime>
- **许可证**：Apache License 2.0
- **版权**：Copyright Microsoft Corporation
