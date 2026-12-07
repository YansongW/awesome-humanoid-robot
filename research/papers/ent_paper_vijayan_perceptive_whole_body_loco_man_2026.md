---
$id: ent_paper_vijayan_perceptive_whole_body_loco_man_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: Perceptive whole-body loco-manipulation in the wild
  zh: Perceptive whole-body loco-manipulation in the wild
  ko: Perceptive whole-body loco-manipulation in the wild
summary:
  en: Legged manipulators have the promise to excel in unstructured environments, yet existing systems remain confined to
    flat ground, stationary tasks, or suffer from low precision. We present a perceptive whole-body policy that unifies the
    capabilities of the best existing rough-terrain locomotion policies with precise task-space end-effector twist tracking.
    Precision is achieved through a ...
  zh: 该论文提出一种感知式全身策略，将崎岖地形行走能力与精确的任务空间末端执行器速度跟踪统一起来，由 Aravind Elanjimattathil Vijayan、Emilio Palma、Andrei Cramariuc、Christian
    Gehring、Marco Hutter 完成。其精度来自地形自适应控制框架下的操作参考表达、基于螺旋线性插值的恒定速度轨迹训练以及末端速度指令中的基座运动补偿。硬件上平均末端精度达 1.58 cm 与 0.91°，并同时适用于带臂四足机器人与
    humanoid 机器人。
  ko: Legged manipulators have the promise to excel in unstructured environments, yet existing systems remain confined to
    flat ground, stationary tasks, or suffer from low precision. We present a perceptive whole-body policy that unifies the
    capabilities of the best existing rough-terrain locomotion policies with precise task-space end-effector twist tracking.
    Precision is achieved through a ...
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
- whole_body_control
- loco_manipulation
- legged_manipulation
- rough_terrain
- end_effector_tracking
- humanoid_robotics
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-07'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-07). Bibliographic metadata from arXiv API (2612.00607);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: arXiv:2612.00607 Perceptive whole-body loco-manipulation in the wild
  url: https://arxiv.org/abs/2612.00607
  date: '2026-12-01'
  accessed_at: '2026-12-07'
---

## 概述

该工作面向足式操作机器人在非结构化环境中的应用，指出现有系统多局限于平坦地面、静止任务或精度不足。作者提出一种感知式全身策略，把当前最优的崎岖地形运动策略与精确的任务空间末端执行器速度跟踪能力整合到同一控制器中。精度提升依靠三项技术：在地形自适应控制框架中表达操作参考、用螺旋线性插值构造恒定速度轨迹进行训练、以及在末端速度指令中补偿基座运动。通过将地形通行与动态协调抽象为统一控制接口，该方法为任务级规划器与基础模型在野外任意位置执行操作任务拓展了空间。实验在崎岖地形上验证了多项高层技能，并同时适用于带臂四足机器人与 humanoid 机器人。

## 核心内容

### 问题背景

足式操作机器人有望在非结构化环境中发挥优势，但现有系统仍受限于平坦地面、静止任务，或存在精度偏低的问题。作者希望在同一控制器中同时获得崎岖地形行走能力与精确的末端执行器操作能力。

### 方法

论文提出一种感知式全身策略，统一了现有最优崎岖地形运动策略的能力与精确的任务空间末端执行器速度（twist）跟踪。精度主要通过三项技术实现：

- 将操作参考表达在地形自适应控制框架中；
- 使用螺旋线性插值（screw linear interpolation）构造恒定速度轨迹进行训练；
- 在末端执行器速度指令中补偿基座运动。

该方法将地形通行与动态协调抽象为统一的控制接口，从而为任务级规划器与基础模型在野外任意位置执行操作任务提供基础。

### 实验设置与关键结果

方法在硬件上通过崎岖地形上的多项高层技能进行验证：

- 在攀爬户外楼梯的同时书写连笔文字，平均误差为 4.9 cm；
- 在崎岖地面上抛掷物体，末端执行器速度最高达 7.7 ms$^{-1}$；
- 在湿滑楼梯上到达定时目标，中位误差为 3.4 cm。

在遥操作下，同一控制器打开了高扭矩工业阀门，并推动了 30 kg 的包裹，展现出高力输出能力与对环境交互的理解。整个过程中，硬件上的平均末端执行器精度为 1.58 cm 与 0.91$^\circ$。

### 结论

作者表明该方法同样适用于带臂四足机器人与 humanoid 机器人，可作为将这两类平台推向崎岖地形操作任务的基础。

## Overview

Legged manipulators have the promise to excel in unstructured environments, yet existing systems remain confined to flat ground, stationary tasks, or suffer from low precision. We present a perceptive whole-body policy that unifies the capabilities of the best existing rough-terrain locomotion policies with precise task-space end-effector twist tracking. Precision is achieved through a combination of the following techniques: expressing manipulation references in a terrain-adaptive control frame, training with constant-twist trajectories via screw linear interpolation, and compensating for base motion in end-effector twist commands. By abstracting terrain traversal and dynamic coordination into a unified control interface, we expand the horizon of future task-level planners and foundation models to execute manipulation tasks anywhere in the wild. Our approach is validated through the execution of multiple high-level skills on rough terrain, from writing cursive text while climbing outdoor stairs with a mean error of 4.9 cm, throwing objects from rough ground at end-effector speeds of up to 7.7 ms$^{-1}$, and to reaching timed targets on wet stairs with a median error of 3.4 cm. Under teleoperation, the same controller opened a high-torque industrial valve and pushed a 30 kg package, demonstrating high-force capability and an understanding of environmental interactions. All the while, we maintain an average end-effector precision of 1.58 cm and 0.91$^\circ$ on hardware. We show that our method applies equally well to quadruped robots with an arm and humanoid robots, and thus serves as a basis for moving these platforms to rough-terrain manipulation tasks.

## 参考
- https://arxiv.org/abs/2612.00607
