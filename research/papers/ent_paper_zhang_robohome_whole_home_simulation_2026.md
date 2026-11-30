---
$id: ent_paper_zhang_robohome_whole_home_simulation_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'RoboHome: Whole-Home Simulation Scene and Data Generation for Embodied Long-Horizon Loco-Manipulation'
  zh: 'RoboHome: Whole-Home Simulation Scene and Data Generation for Embodied Long-Horizon Loco-Manipulation'
  ko: 'RoboHome: Whole-Home Simulation Scene and Data Generation for Embodied Long-Horizon Loco-Manipulation'
summary:
  en: Embodied AI is moving toward long-horizon loco-manipulation and large-scale pretraining, yet such data are costly to
    collect on real robots, which calls for generating whole-home scenes and trajectories automatically in simulation. We
    present RoboHome, a whole-home simulation scene and data generation framework for embodied long-horizon loco-manipulation.
    Scene generation is constrained by robot ...
  zh: RoboHome 是一个面向具身长程移动操作的全屋仿真场景与数据生成框架，由 Haifeng Zhang、Yuchen Wang 等作者提出。它依据机器人移动操作的可达性约束，在真实户型图上自动生成全屋场景，并通过编码智能体编写任务程序、结合生成视频作为类人运动参考，在无需人类示教的情况下产出动力学可行的长程轨迹。在
    20 个真实户型上的 60 余次生成尝试中，场景成功率达 91.7%，显著高于 Holodeck 与 EmbodiedGen V2。
  ko: Embodied AI is moving toward long-horizon loco-manipulation and large-scale pretraining, yet such data are costly to
    collect on real robots, which calls for generating whole-home scenes and trajectories automatically in simulation. We
    present RoboHome, a whole-home simulation scene and data generation framework for embodied long-horizon loco-manipulation.
    Scene generation is constrained by robot ...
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
- whole_home_simulation
- loco_manipulation
- long_horizon_tasks
- scene_generation
- data_generation
- embodied_ai
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-11-30'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-11-30). Bibliographic metadata from arXiv API (2611.37700);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2611.37700 RoboHome: Whole-Home Simulation Scene and Data Generation for Embodied Long-Horizon Loco-Manipulation'
  url: https://arxiv.org/abs/2611.37700
  date: '2026-11-27'
  accessed_at: '2026-11-30'
---

## 概述

RoboHome 针对具身智能走向长程移动操作与大规模预训练时真实数据采集成本高昂的问题，提出在仿真中自动生成全屋场景与轨迹。其场景生成以机器人移动操作可达性为约束，在真实户型图上依次进行户型选择、房间预布局与资产位姿联合搜索，保持资产原始尺寸并从入口检查机器人可通行性。数据生成方面，由编码智能体指定任务目标并将每个任务写成程序，生成视频提供类人运动参考，再借助仿真真值、状态回滚与确定性重放得到动力学可行的长程轨迹，全程无需人类示教。实验在 20 个真实户型上进行 60 余次生成尝试，场景保存成功率 91.7%，功能完整性与布局合理性分别超过最强基线 23.9 与 22.8 个百分点，碰撞物体率仅 0.2%。作者还在 Unitree G1、RoboParty RP1 与轮式双臂 Luna 上为六类长程任务生成数据，其中 G1 上平均生成通过率为 87.3%。

## 核心内容

### 问题背景

具身 AI 正朝长程移动操作（loco-manipulation）与大规模预训练方向发展，但此类数据在真实机器人上采集成本高昂，因此需要在仿真中自动生成全屋场景与轨迹。现有方法在场景生成的成功率、功能完整性与布局合理性上仍有不足。

### 方法

**场景生成**：以机器人移动操作可达性为约束，在真实户型图上执行三个步骤——户型选择、房间预布局、资产位姿联合搜索；过程中保持资产原始尺寸，并从入口处检查机器人能否通行。

**数据生成**：由编码智能体指定任务目标，并将每个任务编写为程序；生成的视频提供类人运动参考；结合仿真真值、状态回滚与确定性重放，在无人类示教的情况下产出动力学可行的长程轨迹。

### 实验设置

- 场景生成：在 20 个真实户型上进行 60 余次生成尝试，与 Holodeck、EmbodiedGen V2 等基线对比。
- 数据生成：在 Unitree G1、RoboParty RP1 以及轮式双臂平台 Luna 上，为六类长程任务生成数据。

### 关键结果

- 场景保存成功率为 91.7%，分别比 Holodeck 与 EmbodiedGen V2 高 28.3 与 43.3 个百分点。
- 功能完整性与布局合理性分别超过最强基线 23.9 与 22.8 个百分点。
- 碰撞物体率仅为 0.2%。
- 在 G1 上平均生成通过率为 87.3%；生成每小时数据所耗费的专家程序编写 API 费用约为 70 美元。
- 生成的轨迹在多个策略模型上被验证有效。

### 结论

RoboHome 能够以较高成功率自动生成受机器人可达性约束的全屋场景，并在无需人类示教的情况下产出动力学可行、经多策略模型验证有效的长程移动操作轨迹，为具身长程任务的大规模数据生成提供了可行途径。

## Overview

Embodied AI is moving toward long-horizon loco-manipulation and large-scale pretraining, yet such data are costly to collect on real robots, which calls for generating whole-home scenes and trajectories automatically in simulation. We present RoboHome, a whole-home simulation scene and data generation framework for embodied long-horizon loco-manipulation. Scene generation is constrained by robot loco-manipulation affordance: on real floorplans, it performs floorplan selection, room pre-layout, and joint asset-pose search, keeping assets at their original dimensions and checking robot traversal from the entrance. For data generation, a coding agent specifies the task goals and writes each task as a program, with generated videos providing human-like motion references; simulation ground truth, state rollback, and deterministic replay yield dynamically feasible long-horizon trajectories without human demonstrations. Over 60 generation attempts on 20 real floorplans, RoboHome saves a scene in 91.7% of the attempts, 28.3 and 43.3 percentage points more than Holodeck and EmbodiedGen V2; its functional completeness and layout plausibility exceed the strongest baseline by 23.9 and 22.8 points, with a collision object rate of only 0.2%. We generate data for six long-horizon tasks on the Unitree G1, the RoboParty RP1, and the wheeled dual-arm Luna. On G1, the average generation pass rate is 87.3%, authoring the expert programs costs about $70 of API fees per hour of generated data, and the generated trajectories are validated effective across multiple policy models.

## 参考
- https://arxiv.org/abs/2611.37700
