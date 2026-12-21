---
$id: ent_paper_cao_narcissus_any_video_any_robot_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'Narcissus: Any-Video, Any-Robot Real-to-Sim for Sim-to-Real Agent Evolution'
  zh: 'Narcissus: Any-Video, Any-Robot Real-to-Sim for Sim-to-Real Agent Evolution'
  ko: 'Narcissus: Any-Video, Any-Robot Real-to-Sim for Sim-to-Real Agent Evolution'
summary:
  en: A visually convincing real-to-sim replay does not guarantee a controller will survive on physical hardware. For embodied
    agents, a digital twin pays off when it serves real-to-sim for sim-to-real--letting agents practice under realistic hardware
    quirks, deploy to the robot, and use real logs to refine the twin. We present Narcissus, an open-source framework for
    any-video, any-robot real-to-sim ...
  zh: Narcissus 是一个面向 sim-to-real 智能体演化的开源 real-to-sim 框架，由 Jin Cao、Wenkun He 等人提出。它仅凭普通机器人视频与已知机器人几何（可选关节或深度日志）即可构建数字孪生，将快速物理仿真与离线路径追踪相机光学解耦，并在统一的无焊接摩擦求解器中融合刚体、弹性毛绒、线缆与薄片。在桌面、双臂、移动与人形机器人上，该框架构建的孪生体可让未经修改的
    $π_{0.5}$ 策略零样本运行，并在双臂 YAM 工作站上通过失败驱动的规则演化完成整板拼图装配。
  ko: A visually convincing real-to-sim replay does not guarantee a controller will survive on physical hardware. For embodied
    agents, a digital twin pays off when it serves real-to-sim for sim-to-real--letting agents practice under realistic hardware
    quirks, deploy to the robot, and use real logs to refine the twin. We present Narcissus, an open-source framework for
    any-video, any-robot real-to-sim ...
domains:
- 07_ai_models_algorithms
layers:
- intelligence
functional_roles:
- knowledge
- intelligence
theoretical_depth:
- system
tags:
- real_to_sim
- sim_to_real
- digital_twin
- robot_learning
- physics_simulation
- humanoid_robotics
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-21'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-21). Bibliographic metadata from arXiv API (2612.26114);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.26114 Narcissus: Any-Video, Any-Robot Real-to-Sim for Sim-to-Real Agent Evolution'
  url: https://arxiv.org/abs/2612.26114
  date: '2026-12-16'
  accessed_at: '2026-12-21'
- id: src_002
  type: website
  title: Project page
  url: https://jin-cao-tma.github.io/narcissus/
  accessed_at: '2026-12-21'
---

## 概述

Narcissus 针对“视觉上逼真的 real-to-sim 回放并不保证控制器能在真实硬件上存活”这一问题，提出以 sim-to-real 为目标的 real-to-sim 框架：让智能体在贴近真实硬件特性的环境中练习、部署到机器人，再用真实日志反过来精修孪生体。框架从普通机器人视频和已知机器人几何出发（有关节或深度日志时一并利用），把快速物理与离线路径追踪相机光学分离，并在一个无焊接摩擦求解器中统一处理刚体、弹性毛绒、线缆和薄片。它还配套了可配置的硬件压力测试套件、自主恢复机制以及基于真实反馈的标定流程。作者在桌面、双臂、移动和人形等多类机器人上验证：盲测视觉语言裁判区分真实帧与渲染帧的准确率接近随机水平，未经修改的 $π_{0.5}$ 策略可零样本运行，配备 harness 的编码智能体能通过基础模型单独无法通过的物理与视觉检查。

## 核心内容

### 问题背景
视觉上令人信服的 real-to-sim 回放，并不能保证控制器在物理硬件上存活。对具身智能体而言，数字孪生的价值在于服务于 sim-to-real：让智能体在贴近真实硬件特性的条件下练习，部署到机器人上，并利用真实日志反过来改进孪生体。现有零样本与单样本 real-to-sim 基线在硬件上均告失败。

### 方法
- **输入**：普通机器人视频 + 已知机器人几何；在可用时额外使用关节或深度日志。
- **架构解耦**：将快速物理仿真与离线路径追踪相机光学分离。
- **统一求解器**：在一个无焊接（weld-free）摩擦求解器中统一处理刚体、弹性毛绒、线缆与薄片。
- **配套机制**：可配置的硬件压力测试套件、自主恢复，以及基于真实反馈的标定。

### 实验设置与关键结果
- 覆盖桌面、双臂、移动与人形等多类机器人，Narcissus 均能构建忠实的孪生体。
- 盲测视觉语言裁判对真实帧与渲染帧的分类准确率接近随机水平。
- 未经修改的 $π_{0.5}$ 策略可零样本运行。
- 配备 harness 的编码智能体能通过物理与视觉检查，而基础模型单独无法通过。
- 在双臂 YAM 工作站上，失败驱动的规则演化在仿真中无需权重更新即可求解整板拼图装配。
- 在单个物理拼图上标定一次后，可未经修改地迁移到五个未见布局，实现零安全中止、零人工重置；而零样本与单样本 real-to-sim 基线在硬件上失败。

### 结论
Narcissus 表明，以 sim-to-real 为目标的 real-to-sim 能够支撑智能体在真实硬件上的演化与迁移，其开源框架在多种机器人形态上均展现出忠实的孪生构建能力与零样本部署能力。

## Overview

A visually convincing real-to-sim replay does not guarantee a controller will survive on physical hardware. For embodied agents, a digital twin pays off when it serves real-to-sim for sim-to-real--letting agents practice under realistic hardware quirks, deploy to the robot, and use real logs to refine the twin. We present Narcissus, an open-source framework for any-video, any-robot real-to-sim built for sim-to-real agent evolution. From ordinary robot video and known robot geometry (with joint or depth logs when available), Narcissus decouples fast physics from offline path-traced camera optics, unifies rigid bodies with elastic plush, cables, and thin sheets in one weld-free friction solver, and pairs a configurable hardware stress suite and autonomous recovery with real-feedback calibration. Across diverse tabletop, bimanual, mobile, and humanoid robots, Narcissus builds faithful twins where blind vision-language judges classify real and rendered frames near chance, an unmodified $π_{0.5}$ policy runs zero-shot, and a harness-equipped coding agent passes physics and visual checks that the base model fails unaided. On our bimanual YAM workstation, failure-driven rule evolution solves full-board tile assembly in simulation without weight updates, and calibrating once on a single physical mosaic transfers unmodified to five unseen layouts with zero safety halts or human resets, while zero-shot and one-shot real-to-sim baselines fail on hardware.

## 参考
- https://arxiv.org/abs/2612.26114
- https://jin-cao-tma.github.io/narcissus/
