---
$id: ent_paper_mori_state_dependent_effects_of_leg_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: State-Dependent Effects of Leg Linkage Mechanisms on Joint-Space Dynamics in Humanoid Robots
  zh: State-Dependent Effects of Leg Linkage Mechanisms on Joint-Space Dynamics in Humanoid Robots
  ko: State-Dependent Effects of Leg Linkage Mechanisms on Joint-Space Dynamics in Humanoid Robots
summary:
  en: Linkage mechanisms are commonly incorporated into humanoid robots to improve their motion capabilities. Although these
    mechanisms contribute to reducing distal inertia, they also make torque transmission from the actuators to the joints
    state-dependent. These state-dependent variations may introduce discrepancies between simulation and hardware, but their
    influence has not been sufficiently ...
  zh: 本研究由 Kenya Mori、Shoichi Matsuda、Taiki Ishigaki、Mehdi Benallegue、Marwan Hamze、Soh Yukizaki 与 Eiichi Yoshida 完成，探讨连杆机构对人形机器人关节空间动力学的影响。作者将连杆机构显式纳入关节级动力学模型，分析其如何使反射电机惯量等量产生状态依赖变化。仿真与实机实验表明，连杆机构的影响随运动变化，在大范围关节构型的动态运动及大幅运动中尤为显著，显式建模可提升硬件响应的复现精度。
  ko: Linkage mechanisms are commonly incorporated into humanoid robots to improve their motion capabilities. Although these
    mechanisms contribute to reducing distal inertia, they also make torque transmission from the actuators to the joints
    state-dependent. These state-dependent variations may introduce discrepancies between simulation and hardware, but their
    influence has not been sufficiently ...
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
- humanoid_robotics
- linkage_mechanism
- joint_space_dynamics
- reflected_motor_inertia
- sim_to_real
- state_dependent_dynamics
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-07'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-07). Bibliographic metadata from arXiv API (2612.03166);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: arXiv:2612.03166 State-Dependent Effects of Leg Linkage Mechanisms on Joint-Space Dynamics in Humanoid Robots
  url: https://arxiv.org/abs/2612.03166
  date: '2026-12-02'
  accessed_at: '2026-12-07'
---

## 概述

人形机器人常采用连杆机构以降低远端惯量、提升运动能力，但这类机构也使执行器到关节的力矩传递呈现状态依赖性，可能在仿真与硬件之间造成偏差，而此前对此缺乏充分研究。本文在关节级动力学中显式引入连杆机构，考察反射电机惯量等量的状态依赖变化规律。仿真结果显示，连杆机构的影响与机器人运动相关，在涉及大范围关节构型的动态运动中尤为突出。实机实验进一步表明，显式连杆建模能更好地复现硬件响应，尤其是在大幅运动时。作者认为，这些结果为后续研究显式连杆建模对基于学习的控制与 Sim-to-Real 迁移的影响提供了基础。

## 核心内容

### 问题背景

连杆机构常被人形机器人采用，用以改善运动能力并降低远端惯量。但这类机构同时使从执行器到关节的力矩传递具有状态依赖性，由此可能在仿真与硬件之间引入差异。摘要指出，这种状态依赖变化的影响尚未得到充分研究。

### 方法

研究将连杆机构显式纳入人形机器人的关节级动力学，并分析其如何引起反射电机惯量等量的状态依赖变化。

### 实验与结果

- 仿真结果表明，连杆机构的影响取决于机器人的运动，在涉及大范围关节构型的动态运动中尤为显著。
- 使用真实人形机器人的实验表明，显式连杆建模能够改善硬件响应的复现，在大幅运动时尤为明显。

### 结论

作者认为，这些发现为未来研究显式连杆建模对基于学习的控制以及 Sim-to-Real 迁移的影响提供了基础。

## Overview

Linkage mechanisms are commonly incorporated into humanoid robots to improve their motion capabilities. Although these mechanisms contribute to reducing distal inertia, they also make torque transmission from the actuators to the joints state-dependent. These state-dependent variations may introduce discrepancies between simulation and hardware, but their influence has not been sufficiently investigated. In this study, we explicitly incorporate linkage mechanisms into the joint-level dynamics of a humanoid robot and investigate how they induce state-dependent variations in quantities such as the reflected motor inertia. Simulation results demonstrate that the influence of the linkage mechanisms depends on the robot's motion and becomes particularly significant during dynamic motions involving a wide range of joint configurations. Experiments using a real humanoid robot further show that explicit linkage modeling can improve the reproduction of hardware responses, particularly during large-amplitude motions. These findings provide a basis for future investigations into the impact of explicit linkage modeling on learning-based control and Sim-to-Real transfer.

## 参考
- https://arxiv.org/abs/2612.03166
