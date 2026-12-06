# ZerothRobot:Roborigo

[English](README.md) | **简体中文**

**一个面向开发者与极客的开源人形机器人项目。**

**开源一台人形机器人的诞生过程。**
Print it. Build it. Train it. Make it move. And share it. —— 打印它，组装它，训练它，让它动起来，再把它分享出去。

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
  <img src="docs/assets/roborigo-real-photo.jpg" alt="Roborigo 实拍照片" width="49%">
  <img src="docs/assets/roborigo-solidworks-front.jpg" alt="Roborigo SolidWorks 正视图" width="49%">
</div>

## 关于本项目

Roborigo 是一台 3D 打印、模块化关节的人形机器人，研发资料按仓库陆续开放。
整机 **21 个自由度**（双腿 12 · 躯干 1 · 双臂 8），**25 N·m × 6（腿部）＋ 10 N·m × 15（手臂、腰、踝）**，
整机质量 **<10 kg，实测约 9.89 kg，单手可持**，
目标是让开发者与极客用尽可能低的门槛上手真实的人形机器人研究：

- **可打印** — 结构件 3D 打印，普通 FDM 设备即可完成
- **可复刻** — SolidWorks 零件与装配体已公开；完整 BOM、装配指南与打印参数仍在整理，随 2026 年内开放补齐
- **可训练** — 内置强化学习训练工作流，支持多种仿真后端
- **可部署** — 训练出的策略可导出到实机（部署仓库 2026 年内开放）
- **可扩展** — 适配主流与前沿机器人框架，技术栈自由选择

---

## 演示

![Roborigo 正面步行演示](docs/assets/roborigo-supermimic-walk.gif)

步行动作，灰色实体为策略输出，蓝色虚影为参考动作。
**本节 GIF 均为仿真画面，不是实机视频**；实机验证记录随部署仓库开放一并公布。

### 舞蹈演示

<table>
  <tr>
    <td align="center"><img src="docs/assets/roborigo-dance-best-mates.gif" alt="Roborigo Best Mates 舞蹈" width="100%"><br>Best Mates</td>
    <td align="center"><img src="docs/assets/roborigo-dance-chicken-dance.gif" alt="Roborigo Chicken Dance 舞蹈" width="100%"><br>Chicken Dance</td>
  </tr>
  <tr>
    <td align="center"><img src="docs/assets/roborigo-dance-robot-dance.gif" alt="Roborigo Robot Dance 舞蹈" width="100%"><br>Robot Dance</td>
    <td align="center"><img src="docs/assets/roborigo-dance-macarena.gif" alt="Roborigo Macarena 舞蹈" width="100%"><br>Macarena</td>
  </tr>
  <tr>
    <td align="center"><img src="docs/assets/roborigo-dance-ymca.gif" alt="Roborigo YMCA 舞蹈" width="100%"><br>YMCA</td>
    <td align="center"><img src="docs/assets/roborigo-dance-salsa.gif" alt="Roborigo Salsa 舞蹈" width="100%"><br>Salsa</td>
  </tr>
</table>

---

## 组件导览

Roborigo 由若干独立仓库组成。本仓库（[roborigo](https://github.com/ZerothRobot/roborigo)）是**聚合入口**——内容为文档与仓库索引，
实现代码位于各子仓库。**本仓库不提供统一命令入口**，各子仓库的命令在各自目录内执行。

| 仓库 | 状态 | 职责 | 依赖 / 入口 |
|---|---|---|---|
| **[roborigo-description](https://github.com/ZerothRobot/roborigo-description)** | `public` | **机器人描述的权威来源**<br>URDF / MJCF / 网格 / 关节定义 / 执行器参数 | — |
| **[roborigo-rl-mjlab](https://github.com/ZerothRobot/roborigo-rl-mjlab)** | `public` | RL 训练后端 A（mjlab + MuJoCo-Warp） | description, retarget |
| **[roborigo-rl-isaaclab](https://github.com/ZerothRobot/roborigo-rl-isaaclab)** | `public` | RL 训练后端 B（Isaac Lab） | description, retarget |
| **[roborigo-hardware](https://github.com/ZerothRobot/roborigo-hardware)** | `public` | 机械结构 / SolidWorks 零件与装配体<br>（BOM、装配指南、打印参数与 PCB 陆续补齐） | — |
| **[roborigo-supermimic](https://github.com/ZerothRobot/roborigo-supermimic)** | `public` | SuperMimic 复现与 Roborigo 迁移实验 | description, retarget |
| **[zerothrobot-simulator](https://github.com/ZerothRobot/zerothrobot-simulator)** | `public` | 基于 MuJoCo WASM 与 ONNX Runtime Web 的浏览器机器人仿真器 | description |
| **roborigo-deploy** | `2026 年内开放` | 策略部署与实机推理 | description |
| **roborigo-appearance** | `2026 年内开放` | 外壳与 DIY 辅助工具 | hardware |
| **roborigo-navigation** | `2026 年内开放` | 导航与定位等扩展示例 | description |
| **roborigo-pipeline** | `2026 年内开放` | 开发流水线 / 打包 / 分发 | 全部 |
| **roborigo-retarget** | `2026 年内开放` | 人体动作 → 机器人动作的重定向流水线 | description |

**开放节奏**：全项目共 **12 个仓库**（本仓库 + 11 个子仓库）。截至 2026-12，**已公开 7 个**
（本仓库与上表 6 个 `public` 子仓库），其余 5 个子仓库计划于 **2026 年内**陆续开放，
实现研发全链路开放。标记为 `2026 年内开放` 的仓库尚未公开，其目录与功能不得视为已可用。

### 依赖关系

```
                    roborigo-description   ★ 权威来源
                            │
        ┌───────────────────┼───────────────────┬──────────────────┐
        ▼                   ▼                   ▼                  ▼
  roborigo-retarget     roborigo-rl-mjlab     roborigo-rl-isaaclab    roborigo-deploy
  （重定向出动作）    （后端 A 训练）      （后端 B 训练）       （策略上机）
        │                   │                   │                  │
        └───────────────────┴───────────────────┴──────────────────┘
                            ▼
                         roborigo  （本仓库：文档 / 仓库索引）
```

**关键设计**：四个消费方以 `roborigo-description` 的关节顺序与执行器参数为准。

---

## 快速开始

已开放的子仓库可以以**平级目录**协作（本阶段不使用 submodule）：

```
<工作区>/
├── roborigo/                  ← 本仓库（文档 / 仓库索引）
├── roborigo-description/
├── roborigo-rl-mjlab/
├── roborigo-rl-isaaclab/
├── roborigo-hardware/
├── roborigo-supermimic/
└── zerothrobot-simulator/
```

在需要的那一侧目录内安装依赖并运行（下例为训练后端 A）：

```bash
conda activate roborigo_mjlab
cd roborigo-rl-mjlab

# 训练速度跟踪策略
python scripts/train.py Roborigo-Flat

# 回放（--agent zero 只看参考动作）
python scripts/play.py Roborigo-Flat --agent zero
```

> 具体命令以各子仓库 README 为准；本仓库不提供 `make` / `uv run` 之类的统一入口。

---

## 文档

| 文档 | 内容 |
|---|---|
| [`docs/architecture.md`](docs/architecture.md) | 系统架构与数据流 |
| [`docs/naming.md`](docs/naming.md) | 命名规范 |

---

## 贡献

Roborigo 由社区共同建设。贡献前请先阅读：

- [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) — 第三方组件与许可证

**模块级问题反馈和代码贡献请前往对应的子仓库。** 本仓库的 Issue / PR 用于
聚合层工作：根目录文档、仓库链接与元数据；跨仓库 CI、打包、分发与快照聚合在
[`roborigo-pipeline`](https://github.com/ZerothRobot/roborigo-pipeline)。

---

## 许可证

本项目采用 [Apache License 2.0](LICENSE)。

第三方组件及其许可证见 [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)。
