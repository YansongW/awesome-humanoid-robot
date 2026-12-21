---
$id: ent_paper_zhu_interharness_agentic_synthesis_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'InterHarness: Agentic Synthesis of Diverse Dexterous Humanoid Loco-Manipulation'
  zh: 'InterHarness: Agentic Synthesis of Diverse Dexterous Humanoid Loco-Manipulation'
  ko: 'InterHarness: Agentic Synthesis of Diverse Dexterous Humanoid Loco-Manipulation'
summary:
  en: General-purpose humanoid loco-manipulation in human environments demands large-scale, diverse whole-body interaction
    data with dexterous hand-object contact. Teleoperation demands skilled operators, while motion capture or video retargeted
    to a robot imposes human contacts on a different body, leaving hands inside objects and feet sliding. We present InterHarness,
    a simulation harness where a ...
  zh: InterHarness 是一个面向人形机器人全身移动操作（loco-manipulation）的仿真数据合成框架，由 Yufei Zhu、Runyi Yu、Yinhuai Wang 等人提出。其核心思路是让编码智能体在持续增长的技能库之上编写程序，无需任务示教即可合成“具身原生”的灵巧手-物体交互数据。在
    G1 与 H2 人形机器人上，该框架将手-物体穿透帧比例从 30–47% 降至 1% 以下，物体漂浮帧比例从 10–35% 降至至多 1%。
  ko: General-purpose humanoid loco-manipulation in human environments demands large-scale, diverse whole-body interaction
    data with dexterous hand-object contact. Teleoperation demands skilled operators, while motion capture or video retargeted
    to a robot imposes human contacts on a different body, leaving hands inside objects and feet sliding. We present InterHarness,
    a simulation harness where a ...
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
- humanoid_loco_manipulation
- dexterous_manipulation
- data_synthesis
- agentic_generation
- simulation
- whole_body_control
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-21'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-21). Bibliographic metadata from arXiv API (2612.29980);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.29980 InterHarness: Agentic Synthesis of Diverse Dexterous Humanoid Loco-Manipulation'
  url: https://arxiv.org/abs/2612.29980
  date: '2026-12-18'
  accessed_at: '2026-12-21'
---

## 概述

通用人形机器人在人类环境中执行移动操作，需要大规模、多样化的全身交互数据，且必须包含灵巧的手-物体接触。遥操作依赖熟练操作员，而动作捕捉或视频重定向到机器人时，会把人体接触关系强加到不同构型的身体上，导致手部陷入物体、足部滑动。InterHarness 通过一个编码智能体在仿真环境中自动合成数据：每个技能将代码规划的 kinematic 参考、在机器人自身手上经物理验证的抓取、稀疏全身跟踪器与可执行检查配对；视觉-语言评审器审阅渲染出的 rollout，智能体再把每条批评转化为新的检查项，使通过检查的程序可以无人值守地规模化扩展。作者的关键洞见是“组合降低多样性成本”：技能库越大，新复杂任务越能复用已有技能与累积检查，所需新代码与评审越少。一周内，该智能体为 G1、H2 人形机器人及 SMPL-X 编写了 60 余个任务程序，覆盖从抓取放置到在单次 190 s rollout 中拖洗三个房间，仅在 G1 上就产出超过 70 小时经检查的数据。

## 核心内容

### 问题背景
通用人形机器人在人类环境中进行移动操作，需要大规模、多样化的全身交互数据，并具备灵巧的手-物体接触。现有数据获取方式存在明显缺陷：遥操作需要熟练操作员；动作捕捉或视频重定向到机器人时，会把人体接触关系施加到不同构型的身体上，造成手部陷入物体、足部滑动等问题。

### 方法
InterHarness 是一个仿真 harness，其中编码智能体通过在不断增长的技能库之上编写程序，在无任务示教的情况下合成具身原生数据。每个技能包含四个组成部分：
- 由代码规划的 kinematic 参考；
- 在机器人自身手上经物理验证的抓取；
- 稀疏全身跟踪器；
- 可执行检查。

视觉-语言评审器（vision-language critic）审阅渲染出的 rollout，智能体将每条批评转化为一项新的检查，从而使通过检查的程序能够无人值守地规模化扩展。作者的关键洞见是组合能够降低多样性的成本：随着技能库增长，新的复杂任务可复用已有技能与累积的检查，所需的新代码与评审更少。

### 实验设置
- 机器人平台：G1 与 H2 人形机器人，以及 SMPL-X。
- 对比基线：重定向后的 GRAB 与 OMOMO（UMR-retargeted）。
- 评估指标：手-物体穿透帧比例、物体漂浮帧比例、运动多样性。

### 关键结果
- 一周内，编码智能体为 G1、H2 及 SMPL-X 编写了 60 余个任务程序，任务范围从抓取放置到在单次 190 s rollout 中拖洗三个房间。
- 仅在 G1 上就产出超过 70 小时经检查的数据。
- 在 G1 与 H2 上对比 UMR-retargeted GRAB 与 OMOMO：手-物体穿透从 30–47% 的帧降至 1% 以下；物体漂浮从 10–35% 的运输帧降至至多 1%；同时取得更高的运动多样性。

### 结论
InterHarness 降低了合成功能性灵巧移动操作数据的门槛，将原本专业化、劳动密集的流程转变为任何人都能轻松完成的常规任务。

## Overview

General-purpose humanoid loco-manipulation in human environments demands large-scale, diverse whole-body interaction data with dexterous hand-object contact. Teleoperation demands skilled operators, while motion capture or video retargeted to a robot imposes human contacts on a different body, leaving hands inside objects and feet sliding. We present InterHarness, a simulation harness where a coding agent synthesizes embodiment-native data without task demonstrations by writing programs over a growing skill library. Each skill pairs code-planned kinematic references with physics-validated grasps on the robot's own hand, a sparse whole-body tracker, and executable checks. A vision-language critic reviews rendered rollouts, and the agent turns each critique into a new check, so passing programs scale unattended. Our key insight is that composition lowers the cost of diversity: as the library grows, new complex tasks reuse existing skills and accumulated checks, requiring less new code and critique. In one week, the coding agent wrote more than 60 task programs for the G1 and H2 humanoids and SMPL-X, from pick-and-place to mopping three rooms in one 190 s rollout, and produced over 70 h of checked data on the G1 alone. Evaluated on the G1 and H2 against UMR-retargeted GRAB and OMOMO, InterHarness reduces hand-object penetration from 30-47% to under 1% of frames and object floating from 10-35% to at most 1% of transport frames, while achieving higher motion diversity. We hope InterHarness lowers the barrier to synthesizing functional dexterous loco-manipulation data, turning a specialized, labor-intensive process into a routine task anyone can accomplish effortlessly.

## 参考
- https://arxiv.org/abs/2612.29980
