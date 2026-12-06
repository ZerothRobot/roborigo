<div align="center">
  <h1>Roborigo</h1>
  <p><strong>简体中文</strong> ｜ <a href="README_EN.md">English</a></p>
  <h3>Print it. Build it. Train it. Make it move. And share it.</h3>
  <p><strong>打印它，组装它，训练它，让它动起来，再把它分享出去。</strong></p>
  <p>
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache--2.0-2563EB" alt="License"></a>
    <img src="https://img.shields.io/badge/Version-v0.5-111827" alt="Version v0.5">
    <img src="https://img.shields.io/badge/21-DoF-16A34A" alt="21 DoF">
    <img src="https://img.shields.io/badge/FDM-Printable-CA8A04" alt="FDM Printable">
    <img src="https://img.shields.io/badge/RDK-X5-EA580C" alt="RDK X5">
  </p>
  <p>
    <strong>v0.5 · 2026-12-07</strong><br>
    <sub>全项目 12 个仓库 · 已公开 8 个 · 其余 4 个计划于 2026 年内开放<br>
    仓库状态与许可证以 GitHub 组织公开列表及各仓库说明为准</sub>
  </p>
  <img src="docs/assets/roborigo-real-photo.jpg" alt="Roborigo 真实样机与研发条件" width="900">
  <br><sub>Roborigo 真实样机与研发条件</sub>
</div>

---

<h2 align="center">我们不是又造了一台开源人形机器人</h2>

<p align="center">我们要开源的，是一台人形机器人的<strong>诞生过程</strong>，<br>并让每一次复刻、改进与发现，都能被分享、被接续。</p>

Roborigo 面向机器人开发者、学生和创客，是元点开发者生态中的「工程可复现与硬件共创」样板，也是一个由开发者共同扩展的开源硬件与研发知识库。

它要解决的问题不是「世界上没有开源机器人」，而是：

- **代码可以下载，不代表机器人能够复现。**
- **动作能够运行，不代表研发过程能够接续。**

因此，我们不把某个运控算法或单个动作当作作品本身，而是努力打通：

```text
打印 → 装配 → 标定 → 仿真 → 训练 → 部署 → 实机验证 → 分享
```

现场动作是这条链路真实闭环的证据；**研发闭环和知识分享，才是 Roborigo 的核心。**

## 当前版本已经做了什么

Roborigo 以 21 自由度（双腿 12、躯干 1、双臂 8）、模块化关节和 FDM 可打印结构的人形机器人本体为基础：整机 **<10 kg，实测约 9.89 kg，单手可持**；关节峰值扭矩为 **25 N·m × 6（腿部）+ 10 N·m × 15（手臂、腰、踝）**。机械设计、统一机器人描述、动作生成、策略训练、RDK X5 部署和运行验证被组织在同一个项目体系中。

| 链路 | 当前内容 | 当前进展 |
|---|---|---|
| 打印与结构 | V0.2 SolidWorks 零件与装配体、21 自由度样机、模块化关节 | CAD 已公开；完整打印参数与材料规范持续整理 |
| 装配与 BOM | 参考物料清单 `BOM.xlsx`（含价格快照、采购汇总和两张逐根线束表）、机械设计与装配经验 | 参考 BOM 已公开；装配指南与校准流程持续整理 |
| 标定 | 电机状态读取、EEPROM 只读检查、零位标定、回读与复测工具 | 已有实机记录；本体复刻时需核对零位和关节映射 |
| 统一描述 | URDF／MJCF／网格、关节顺序、限位、IMU 与执行器参数 | `roborigo-description` 是共同基准；URDF v2.2 资产包已公开，旧资产归档为 URDF_v0 |
| 仿真与训练 | 动作重定向、mjlab／Isaac Lab 训练后端、动作跟踪实验、ONNX 导出 | 已覆盖仿真训练、动作跟踪与模型导出；部分组件遵循上游许可 |
| 部署 | C++17、ONNX Runtime、SocketCAN FD、启动检查、保护、遥测与浏览器控制台 | 已有 RDK X5 板端原生构建与站立保持记录 |
| 验证 | 自动化测试、golden 离线回归、板载检查、运行日志与实机记录 | 测试、回归、板载检查与实机记录分类归档 |
| 分享 | 公开仓库、重建手册、标定台账、故障记录、演示脚本 | 复刻案例与社区回流机制持续完善 |

<p align="center">
  <img src="docs/assets/roborigo-blender-joints.gif" alt="21 个关节的活动范围与限位标注" width="720"><br>
  <sub>Blender 渲染动画：逐个标注电机编号、限位与力矩档位，用于讲解结构</sub>
</p>

<h3 align="center">真实画面与仿真画面</h3>

<p align="center">
  <img src="docs/assets/roborigo-supermimic-walk.gif" alt="Roborigo 步行仿真：策略输出与参考动作对照" width="800"><br>
  <sub>步行仿真：灰色实体为策略输出，蓝色虚影为参考动作</sub>
</p>

<p align="center">
  <img src="docs/assets/roborigo-blender-walk.gif" alt="Roborigo 步行与速度跟踪可视化" width="720"><br>
  <sub>Blender 渲染动画：左下角显示仿真内的指令与跟踪速度</sub>
</p>

<p align="center">
  <img src="docs/assets/roborigo-demo-interaction.gif" alt="DDC 2026 现场实机演示：Roborigo 与 RP0-vbot、启元 Q1 等机器人同框互动" width="360"><br>
  <sub>DDC 2026 现场实机演示：Roborigo 与 RP0-vbot、启元 Q1 等机器人同框互动</sub>
</p>

## 一套共同描述，连接模型、训练与实机

`roborigo-description` 统一维护几何、运动学、关节顺序、限位和执行器参数，减少动作重定向、训练与部署之间的模型漂移。

```text
人体或源机器人动作数据
        │
        ▼
roborigo-retarget：动作重定向与质量检查
        │  Roborigo 关节轨迹
        ▼
roborigo-rl-mjlab / roborigo-rl-isaaclab：策略训练
        │  checkpoint
        ▼
ONNX 模型 + 任务配置 + golden 验证资产
        │
        ▼
roborigo-deploy on RDK X5
        │  观测装配、策略推理、状态交接、保护与记录
        ▼
SocketCAN FD → 21 轴关节目标与反馈
        │
        ▼
实机验证、失败记录、配置与改进再次分享
```

前一环节的产物成为后一环节可检查的输入，最后的验证结果再回到公开知识库，形成持续迭代的研发闭环。

## RDK X5 与 S600 如何参与

计算平台按「小脑 + 大脑」分工：**RDK X5 是运控小脑**，**S600 是交互大脑（本地视觉）**。

RDK X5 承担 Roborigo 的策略推理、状态处理、实时控制、演示交互和证据记录。S600 在板上同时运行两个视觉模型，全部推理在本地完成，画面不出现场局域网：

- **看动作**：YOLO11n-pose（BPU）逐帧跟踪现场人员，按「手腕举过肩、约 2.5 秒内左右摆动」判定招手，每帧处理中位 **7.7 ms**（BPU 推理约 2 ms）；判定后由 AI 助手小智主动打招呼。为识别持续动作，系统采用逐帧姿态跟踪。
- **看懂画面**：Qwen3-VL-2B（w4 量化，BPU）理解现场相机或游戏画面，实测约 **0.2–0.5 秒**给出一句中文描述，小智据此回答、做决定；通过 OpenAI 兼容接口接入。

S600 已有现场实机运行记录：2026-12-06 晚，真人招手后经 S600 判定，约 1 秒后小智主动开口欢迎；2026-12-04 至 2026-12-06，小智看图共 25 次（现场相机 21 次、游戏画面 4 次），**全部由 S600 回答，0 次退回云端**，相比云端看图约 1.6 秒明显更快。两个模型同时运行，互不拖慢；姿态识别走有线网络，看图走 Wi-Fi。S600 断连时，招手识别退回笔记本本地 MediaPipe，看图退回云端，恢复后自动切回。

当前配置中，小智对话使用云端服务，S600 负责本地视觉；招手识别支持「举手过肩、左右摆」手势。

当前部署环境为 **RDK X5 V1.0、Ubuntu 22.04.5 LTS、aarch64、ONNX Runtime 1.22.0**。最终任务配置使用 `roborigo-flat-v22-amp025-0000.onnx`（flat v2.2 drC amp025 抬脚版，it 28350，见 `config/task/posture.conf`）。

| 项目 | 当前实现 |
|---|---|
| 策略触发 | 启动检查后，通过浏览器、键盘或手柄完成 M 姿态与 P 策略交接；X／STOP 急停 |
| 模型输入 | 过去 4 帧、每帧 72 维，共 288 维：角速度、重力方向、速度命令、关节位置与速度、上一步动作 |
| 模型输出 | 21 维动作增量，经积分、限幅、反馈检查和状态机形成关节目标 |
| 运行频率 | 策略推理 50 Hz，底层控制 200 Hz |
| 执行通信 | 四路 SocketCAN FD 连接 21 轴执行器，读取反馈并下发目标 |
| 操作界面 | 本地浏览器控制台：数字孪生、相位、反馈年龄、电压、速度命令与手柄输入 |
| 复现工具 | 环境配置、资产校验、板端构建、配置冻结、离线自检与独立运行目录 |
| 运行证据 | 遥测、事件、异常前窗口、参数快照与实机视频分别保存 |

站立保持已有实机验证记录，稳态反馈年龄约 10 ms。2026-12-05 至 2026-12-06 的现场记录表明，**速度跟踪行走已在实机跑通**：行走中倾角约 1–4°、电流 2.6–3.4 A（限流 8 A 以内）。期间一次右臂三颗电机反馈中断，定位为物理连接问题，接好后恢复，未再复现。

<p align="center">
  <img src="docs/assets/roborigo-walk-debug.gif" alt="Roborigo 真机调试画面" width="360"><br>
  <sub>Roborigo 真机调试片段</sub>
</p>

除自家 flat ONNX 主链路外，现场还适配了 G3 走路策略（Python + NumPy 前向，`.npz` 权重）：针对观测定义、肘肩轴向与动作尺度差异，当前控制范围为 12 个腿部关节与腰，配合全 ID 扫描、只读观测与分档启动，完成起步与速度跟踪行走验证。

离线回归用于验证推理与数据一致性，`device_calls=0` 时全程不访问硬件。

## 工程资料与当前进展

### 工程资料

- **硬件设计**：Roborigo V0.2 SolidWorks 零件与装配体、参考物料清单 `BOM.xlsx`（含价格快照与两张线束表）、双语硬件说明和许可证。
- **机器人描述**：URDF v2.2 资产包已公开，旧资产归档为 URDF_v0；整机质量区分模型求和约 9.55 kg 与实测约 9.89 kg 两种口径。
- **部署重建**：`docs/REBUILD.md` 记录从系统环境、资产校验、CAN 路由到板端构建和启动的步骤。
- **演示流程**：`docs/DEMO_SCRIPT.md` 记录动作验证状态，以及启动、停止、恢复和故障应对。
- **标定知识**：`docs/ZERO_CALIBRATION.md` 保留工具、公式、实机台账、误判和恢复过程。
- **运行证据**：`docs/EVIDENCE.md` 说明摘要、事件、窗口聚合与异常前逐 tick 记录。
- **软件验证**：项目记录包含 retarget 42 项、pipeline 49 项、web 14 项自动化测试，以及既有 `speech_ft3` 499 帧离线回归，覆盖对应模块与流程。

上述部署文档位于 `roborigo-deploy` 的 `jax-deploy` 分支，将随该仓库开放。

### 持续完善

- 硬件仓库已提供参考物料清单 `BOM.xlsx`；装配指南与校准流程、打印参数与材料建议、电子与 PCB 设计文件正在整理，将陆续发布。
- 速度跟踪行走已完成 2026-12-05 至 2026-12-06 的现场实机验证，后续将持续积累更长时段和更多场景的实机数据。
- 1366 × 768 分辨率下控制台布局受限，需更大屏或结构调整。
- G3 当前适配范围为 12 个腿部关节与腰。
- 保护机制包括拒绝进入策略、回 M 保持、断使能退出和软硬件急停；分级降级事件已纳入运行记录。
- 主项目采用 Apache-2.0；第三方代码、模型和数据分别遵循各自许可证。
- `roborigo-appearance`、`roborigo-navigation` 等扩展模块持续开发。
- 验证资料按自动化测试、仿真、离线回归、板载检查和实机运行分类整理。

## 如何复现

<p align="center">
  <img src="docs/assets/roborigo-blender-build.gif" alt="从零件到整机的组装过程示意" width="360"><br>
  <sub>Blender 渲染动画：从零件、模块到整机的组装过程示意</sub>
</p>

### 1. 获取代码

核心组件使用平级目录：

```text
<工作区>/
├── roborigo/
├── roborigo-description/
├── roborigo-rl-mjlab/
├── roborigo-rl-isaaclab/
├── roborigo-hardware/
├── roborigo-supermimic/
├── roborigo-retarget/
└── zerothrobot-simulator/
```

主仓库提供文档与组件索引，各组件在自己的目录中安装和运行；公开状态与许可证以对应仓库为准。

`roborigo-deploy`、`roborigo-pipeline`、`roborigo-appearance`、`roborigo-navigation` 尚未公开，计划于 2026 年内开放；`roborigo-retarget` 已公开，采用 MIT 许可证。当前可克隆的是「仓库导览」中标记为已公开的 8 个仓库。

部署复现资料位于 `roborigo-deploy` 的 `jax-deploy` 分支，仓库公开后可通过以下命令获取：

```bash
git clone -b jax-deploy https://github.com/ZerothRobot/roborigo-deploy.git
cd roborigo-deploy
```

### 2. 准备环境

- 训练与重定向：Python 3.10+；具体依赖和额外模型／数据按各组件 README 准备。
- 部署：RDK X5、Ubuntu 22.04.5、CMake 3.16+、g++ 11+、ONNX Runtime 1.22.0。
- 硬件：与配置一致的 21 轴本体、CAN FD 接口、IMU、供电、外部支撑与可用急停。

在 RDK X5 的部署目录执行：

```bash
# 环境配置与复核
sudo bash tools/setup_board.sh
bash tools/setup_board.sh --check

# 模型、golden、网格与脚本资产校验
python3 tools/verify_deploy.py

# 板端构建与离线检查
export ROBORIGO_ORT_DIR=/opt/onnxruntime-1.22.0
bash tools/build_board.sh
bash tests/run_all.sh
```

完整依赖、硬件清单和故障处理见 `docs/REBUILD.md`。开始部署前请完成物理接线与 CAN 路由核对。

### 3. 启动控制台

```bash
bash tools/start_console.sh
```

然后打开 `http://<板子IP>:8080`。停止控制台：

```bash
bash tools/stop_console.sh
```

实机操作前必须确认机器人变体、关节映射、零位、供电、外部支撑、活动区域和急停。先执行只读、离线和分阶段检查，再按实际相位完成策略交接，全程启用入场检查、反馈检查和安全限幅。

### 4. 训练与策略导出

训练后端分别按各自仓库 README 准备环境。导出的策略需要同时保留：

- ONNX 模型与来源版本；
- 任务配置、观测和动作定义；
- golden 或等价验证资产；
- 训练与部署参数的一致性检查；
- 仿真、离线和实机验证结果。

部分重定向与训练组件的公开范围受第三方许可约束，复现前请先阅读对应 `THIRD_PARTY_NOTICES.md`。

## DDC 2026：赛前基础与现场新增

### 赛前基础

入场前已有机器人本体与机械设计、统一机器人描述、动作重定向和训练实验、21 轴部署控制、部分标定与总线排查、自动化测试和离线回归。赛前研发内容已归档至赛事提交记录与对应版本。

### 现场新增

现场新增的重点不是孤立的「更多动作」，而是让已有技术基础更可复现、更可操作、更可留证、更可分享。

| 新增项 | 完成内容 | 代码与证据 |
|---|---|---|
| 部署复现 | 环境配置、资产校验、从零重建手册、常用命令 | `roborigo-deploy`：`e6c2b97`、`259e89d` |
| 演示链路 | 浏览器面板、手柄、服务自启、配置冻结、按相位交接与演示脚本 | `roborigo-deploy`：`6d3c02a`、`a89a058`、`2e1a86d` |
| 策略与实机适配 | 实测 CAN 路由、posture 策略与验证资产、最终任务配置；G3 腿部＋腰部适配、全 ID 扫描与只读观测工具 | `roborigo-deploy`：`5d64d3d`、`7506214` |
| 标定与失败知识 | 2026-12-04 完成 13 号躯干电机重标，残差 +0.745°；补齐复测与故障记录；右臂反馈中断定位为物理连接并恢复 | `docs/ZERO_CALIBRATION.md` |
| 硬件公开 | V0.2 CAD、双语说明与许可证、参考物料清单 `BOM.xlsx` | [`5907ade`](https://github.com/ZerothRobot/roborigo-hardware/commit/5907ade)、[`8a3670a`](https://github.com/ZerothRobot/roborigo-hardware/commit/8a3670a)、[`26619ab`](https://github.com/ZerothRobot/roborigo-hardware/commit/26619ab) |
| 机器人描述 | URDF v2.2 资产包公开、旧资产归档，质量与执行器参数口径修订 | [`68bc1a4`](https://github.com/ZerothRobot/roborigo-description/commit/68bc1a4)、[`257c8df`](https://github.com/ZerothRobot/roborigo-description/commit/257c8df) |
| S600 本地视觉 | YOLO11n-pose 招手判定（每帧中位 7.7 ms）＋ Qwen3-VL-2B 看图（0.2–0.5 秒）；招手后约 1 秒小智主动欢迎；看图 25 次全部本地回答 | 2026-12-04 至 2026-12-06 现场实测记录 |
| 多机调度与虚实联动 | 小智统一指挥 Roborigo 二代／三代两台实体本体；Unity 数字分身与真机战斗同步、相机进游戏、语音指挥 | 现场运行记录；游戏内 StudentVerify 20 项自查 |
| 最终实机结果 | 站立保持已有记录；2026-12-05 至 2026-12-06 速度跟踪行走跑通，倾角约 1–4°、电流 2.6–3.4 A | 正文实机演示与真机调试 GIF |

### 多机统一调度与虚实联动

现场把 Roborigo 做成了可演示的整体：一个 AI 助手、两台实体本体（Roborigo 二代与三代）、一个 Unity 数字分身。

- **多机统一调度**：同一个小智 AI 助手通过带 HMAC 校验、仅接受现场两台主机命令的 UDP 中转，统一指挥 Roborigo 二代与三代两台实体本体——二代执行打拳、欢呼、舞步、变狗等动作，以及走几步、停；三代执行走路、停。同一个助手既控游戏也控真机。
- **Unity 数字分身**：Roborigo 数字分身换装对战游戏，含整备舱换装（6 种涂装、5 种头部）、结构展示、变狗（使用真机狗式参考动作）与机甲战场关卡（四种武器、可自动驾驶、可随时接管）；键鼠可做的操作均开放给小智语音指挥，对话文字直接显示在游戏内。
- **虚实联动**：游戏战斗状态同步到 Roborigo 二代真机（腰部随游戏转身，最大 ±30°；开火时弯肘端枪；腿不动；同步开关默认关闭）；ESP32 无线相机画面实时进入游戏（游戏内约 10 帧／秒，受相机原始流约 6 帧／秒上限约束）；现场有人招手经 S600 判定后，小智在游戏内主动欢迎（默认关闭、20 秒冷却、说话时不打断）。
- **验证情况**：小智控制游戏的换装、换头、视角、变狗、出击／暂停、驾驶、武器等工具均已在真实运行游戏中测试通过；游戏内完成 StudentVerify 20 项自查；招手欢迎与看图的实测数据见「RDK X5 与 S600 如何参与」。

运行配置：游戏采用程序生成美术，以 Unity 编辑器 Play 模式运行；战斗同步当前接入 Roborigo 二代，三代转向同步正在开发。现场网络记录显示，2026-12-06 交换机曾两次整体断开，每次约 2 分钟，期间相机与真机联动暂停。

<h2 align="center">And share it：复现不是终点</h2>

分享不只是发布照片和视频，还包括：

- 结构件、CAD、BOM 与打印参数；
- 装配顺序、接线、零位和标定方法；
- 机器人描述、训练配置、模型与验证资产；
- 部署环境、命令、参数快照和故障恢复；
- 失败记录、适用条件、人工干预和验证结果。

你可以从任何一个环节开始，而不必从头重造整机：

```text
复刻或修改 → 记录版本与参数 → 完成对应层级验证
          → 分享代码、文档、失败与结果 → 下一位开发者接续
```

建议每份复刻或改进记录至少回答：

1. 基于哪个版本，改了什么？
2. 使用了什么结构、配置、模型和依赖？
3. 做了哪些仿真、离线、板载或实机验证？
4. 哪些成功了，哪些失败了，需要什么人工干预？
5. 下一位开发者应从哪里开始？

模块级 Issue 和 PR 请前往对应子仓库；主仓库接收文档、索引和跨仓库叙事改进。复刻案例、硬件改件和验证记录可通过元点开发者生态继续沉淀。

### 一次提交，三层传播

- **GitHub 公开仓库与 README**：让作品可阅读、可复现。
- **DDC 展厅卡片与详细介绍**：让作品被发现、被理解。
- **地瓜社区案例回流与元点开发者生态**：让复刻经验、硬件改进和研发知识继续沉淀、继续传播。

GitHub 可复现，DDC 可发现，元点可接续——这不是三个故事，而是同一条分享链。

## 仓库导览

全项目共 **12 个仓库**（主仓库 + 11 个子仓库）。截至 2026-12-07，**已公开 8 个**（含采用 MIT 许可证的 `roborigo-retarget`），其余 4 个子仓库计划于 **2026 年内**陆续开放，实现**研发全链路开放**。

状态以主仓库 [`roborigo/README.zh-CN.md`](https://github.com/ZerothRobot/roborigo) 的组件导览为准。

| 仓库 | 状态 | 职责 |
|---|---|---|
| [roborigo](https://github.com/ZerothRobot/roborigo) | 已公开 | 文档与组件索引 |
| [roborigo-description](https://github.com/ZerothRobot/roborigo-description) | 已公开 | 机器人描述的权威来源；URDF v2.2 资产包已公开，旧资产归档为 URDF_v0 |
| [roborigo-hardware](https://github.com/ZerothRobot/roborigo-hardware) | 已公开 | SolidWorks 零件与装配体、参考物料清单 `BOM.xlsx`；装配指南、打印参数与 PCB 陆续补齐 |
| [roborigo-rl-mjlab](https://github.com/ZerothRobot/roborigo-rl-mjlab) | 已公开 | mjlab + MuJoCo-Warp 训练后端 |
| [roborigo-rl-isaaclab](https://github.com/ZerothRobot/roborigo-rl-isaaclab) | 已公开 | Isaac Lab 训练后端 |
| [roborigo-supermimic](https://github.com/ZerothRobot/roborigo-supermimic) | 已公开 | SuperMimic 复现与 Roborigo 迁移实验 |
| [roborigo-retarget](https://github.com/ZerothRobot/roborigo-retarget) | 已公开 | 动作重定向与质量检查（MIT 许可证） |
| [zerothrobot-simulator](https://github.com/ZerothRobot/zerothrobot-simulator) | 已公开 | 浏览器机器人仿真（MuJoCo WASM + ONNX Runtime Web） |
| roborigo-deploy | 未公开，计划 2026 年内开放 | RDK X5 策略部署、实机控制与验证；当前资料在 `jax-deploy` 分支 |
| roborigo-pipeline | 未公开，计划 2026 年内开放 | 跨仓库工作流、打包与分发 |
| roborigo-appearance | 未公开，计划 2026 年内开放 | 外壳与 DIY 辅助工具 |
| roborigo-navigation | 未公开，计划 2026 年内开放 | 导航与定位等扩展示例 |

<h2 align="center">在线体验</h2>

<p align="center"><strong><a href="https://huggingface.co/spaces/ZerothRobot/ZerothRobot-simulator">打开浏览器仿真 · Hugging Face</a></strong></p>

<h2 align="center">许可证</h2>

<p align="center">主项目采用 <a href="LICENSE"><strong>Apache License 2.0</strong></a>。<br>各子仓库、第三方组件、模型、数据和素材的许可证分别见对应说明。</p>

---

<div align="center">
  <h3>Print it. Build it. Train it. Make it move. And share it.</h3>
  <p><strong>打印它，组装它，训练它，让它动起来，再把它分享出去。</strong></p>
  <p>一台机器人被做出来，只是完成；它被分享、被复刻、被改进，才开始生长。<br><strong>元点开发者生态想做的，就是让每一次创造，都成为下一次创造的起点。</strong></p>
</div>
