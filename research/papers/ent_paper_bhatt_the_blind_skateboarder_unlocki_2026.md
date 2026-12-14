---
$id: ent_paper_bhatt_the_blind_skateboarder_unlocki_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'The Blind Skateboarder: Unlocking Dexterous Robotic Skateboarding via Interactive Perception'
  zh: 'The Blind Skateboarder: Unlocking Dexterous Robotic Skateboarding via Interactive Perception'
  ko: 'The Blind Skateboarder: Unlocking Dexterous Robotic Skateboarding via Interactive Perception'
summary:
  en: 'Skateboarding combines dynamic whole-body control with manipulation of an underactuated object. We present, to our
    knowledge, the first humanoid system to execute skateboard tricks, with a diverse skill library comprising mounting, pushing,
    dismounting, manuals, ollies, shove-its, kickflips, and walk-the-dog. Crucially, these skills are \textit{blind}: they
    rely on the robot''s onboard ...'
  zh: 该论文提出首个能够执行滑板技巧的人形机器人系统，由 Aditya Bhatt、Ansh Prakash、João Carvalho、Puze Liu 与 Jan Peters 完成。其技能库涵盖上板、蹬地、下板、manual、ollie、shove-it、kickflip
    与 walk-the-dog 共八项技能，且全部仅依赖机器人本体感知，不使用滑板位姿、视觉、跟踪标记、触觉传感器或力/力矩反馈。作者还提出一种 funneling 课程，使狭窄的参考模仿策略能从多样初始状态出发，先通过接触寻找技巧专属的落脚点再执行动作。
  ko: 'Skateboarding combines dynamic whole-body control with manipulation of an underactuated object. We present, to our
    knowledge, the first humanoid system to execute skateboard tricks, with a diverse skill library comprising mounting, pushing,
    dismounting, manuals, ollies, shove-its, kickflips, and walk-the-dog. Crucially, these skills are \textit{blind}: they
    rely on the robot''s onboard ...'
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
- skateboarding
- interactive_perception
- whole_body_control
- imitation_learning
- blind_manipulation
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-14'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-14). Bibliographic metadata from arXiv API (2612.11084);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.11084 The Blind Skateboarder: Unlocking Dexterous Robotic Skateboarding via Interactive Perception'
  url: https://arxiv.org/abs/2612.11084
  date: '2026-12-07'
  accessed_at: '2026-12-14'
- id: src_002
  type: website
  title: Project page
  url: https://aditya.bhatts.org/TheBlindSkateboarder
  accessed_at: '2026-12-14'
---

## 概述

滑板运动将动态全身控制与对欠驱动对象的操作结合在一起，对人形机器人构成挑战。本文构建了一个人形机器人滑板系统，其技能库包含上板、蹬地、下板、manual、ollie、shove-it、kickflip 和 walk-the-dog 八项技能，据作者所知是首个执行滑板技巧的人形系统。这些技能是“盲”的，仅依靠机器人机载本体感知，不获取滑板位姿、视觉、跟踪标记、触觉或力/力矩反馈。为让狭窄的参考模仿策略适用于多样初始状态，作者引入 funneling 课程，使每个策略在执行前通过接触寻找技巧专属落脚点。仿真实验对四项技能的落脚点获取与技能执行进行了量化，完整八项技能库则在真实机器人上部署；状态估计分析与受控干预表明，接触驱动的交互感知使机器人能够盲操作运动中的滑板。

## 核心内容

### 问题背景
滑板需要动态全身控制与对欠驱动对象的操作相结合。现有方法通常依赖视觉、跟踪标记、触觉或力/力矩反馈来感知滑板状态，而本文关注的是在完全缺乏这些外部感知的条件下完成滑板技巧。

### 方法
- **盲技能库**：系统包含上板、蹬地、下板、manual、ollie、shove-it、kickflip 与 walk-the-dog 共八项技能，全部仅依赖机器人机载本体感知，不使用滑板位姿、视觉、跟踪标记、触觉传感器或力/力矩反馈。
- **funneling 课程**：针对参考模仿策略适用范围狭窄的问题，该课程教会每个策略在执行技巧前先通过接触寻找技巧专属的落脚点，从而可从多样初始状态启动。

### 实验设置与结果
- 仿真实验对四项技能的落脚点获取与技能执行进行了量化。
- 完整八项技能库在真实机器人上部署。
- 状态估计分析与受控干预提供了证据，表明接触驱动的交互感知能够支撑对运动滑板的盲操作。

### 结论
作者认为这是首个执行滑板技巧的人形机器人系统，并表明仅凭本体感知与接触驱动的交互感知即可实现滑板技巧的盲操作。

## Overview

Skateboarding combines dynamic whole-body control with manipulation of an underactuated object. We present, to our knowledge, the first humanoid system to execute skateboard tricks, with a diverse skill library comprising mounting, pushing, dismounting, manuals, ollies, shove-its, kickflips, and walk-the-dog. Crucially, these skills are \textit{blind}: they rely on the robot's onboard proprioception alone, without any access to board pose, vision, tracking markers, tactile sensors, or force/torque feedback. To make narrow reference-imitation policies usable from diverse initial states, we introduce a \textit{funneling} curriculum that teaches each policy to seek trick-specific footholds through contact before execution. Simulation experiments quantify foothold acquisition and skill execution for four skills, while we deploy the complete eight-skill repertoire on the real robot. State-estimation analysis and controlled interventions provide evidence that contact-driven interactive perception enables blind manipulation of the moving board.

## 参考
- https://arxiv.org/abs/2612.11084
- https://aditya.bhatts.org/TheBlindSkateboarder
