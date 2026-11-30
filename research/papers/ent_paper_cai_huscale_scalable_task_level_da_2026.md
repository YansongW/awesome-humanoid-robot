---
$id: ent_paper_cai_huscale_scalable_task_level_da_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'HuScale: Scalable Task-Level Data Generation for Humanoid Loco-Manipulation with KeypointVLA'
  zh: 'HuScale: Scalable Task-Level Data Generation for Humanoid Loco-Manipulation with KeypointVLA'
  ko: 'HuScale: Scalable Task-Level Data Generation for Humanoid Loco-Manipulation with KeypointVLA'
summary:
  en: Scaling humanoid loco-manipulation requires diverse demonstrations of whole-body interaction. However, reliance on human
    motion demonstrations or per-trajectory engineering remains a major bottleneck to scaling up data generation. We introduce
    HuScale, a pipeline for scalable task-level data generation and humanoid loco-manipulation with KeypointVLA. For data
    generation, reusable atomic skills ...
  zh: HuScale 是一套面向人形机器人全身移动操作（loco-manipulation）的可扩展任务级数据生成流程，由 Guanyu Cai、Zheng Cao、Quanbao Lin 等作者提出，并配套 KeypointVLA 策略。其核心思路是用可复用的原子技能，通过关键帧上的物体中心关键点位姿进行标定，再组合成全身参考序列，由共享的全身跟踪器在随机化场景中执行，从而无需逐任务的人类运动演示即可批量生成数据。在单张
    NVIDIA RTX 4090 上，该流程每小时可生成最多 683 条轨迹（8.62 小时演示数据）。
  ko: Scaling humanoid loco-manipulation requires diverse demonstrations of whole-body interaction. However, reliance on human
    motion demonstrations or per-trajectory engineering remains a major bottleneck to scaling up data generation. We introduce
    HuScale, a pipeline for scalable task-level data generation and humanoid loco-manipulation with KeypointVLA. For data
    generation, reusable atomic skills ...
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
- data_generation
- vision_language_action
- keypoint_based_control
- whole_body_tracking
- zero_shot_transfer
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-11-30'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-11-30). Bibliographic metadata from arXiv API (2611.36260);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2611.36260 HuScale: Scalable Task-Level Data Generation for Humanoid Loco-Manipulation with KeypointVLA'
  url: https://arxiv.org/abs/2611.36260
  date: '2026-11-26'
  accessed_at: '2026-11-30'
---

## 概述

人形机器人移动操作的数据规模化长期受制于对人类运动演示的依赖以及逐轨迹的工程化设计。HuScale 将数据生成拆解为可复用的原子技能，这些技能由人类操作者或 GPT6 Astra 在关键帧上以物体中心关键点位姿进行标定，随后被组合为全身参考序列。一个共享的全身跟踪器被训练用于在随机化场景中执行这些参考，覆盖仿真与真实世界，从而在不需要任务专属人类运动演示的前提下实现任务级数据生成。成功执行的过程会产出同步的视觉观测、全身动作与任务指令配对数据。策略侧，KeypointVLA 采用基于关键点的动作头从生成数据中学习空间目标，并以先前动作块为条件、通过混合目标监督学习，以支持跨块纠错与连续性。实验在单张 NVIDIA RTX 4090 上每小时最多生成 683 条轨迹（8.62 小时演示数据），并在三种 VLA 主干与六个任务上验证了所生成演示对策略训练的效用；结合视觉增强后，KeypointVLA 可在无真实世界演示的情况下零样本迁移至实体 Unitree G1。

## 核心内容

### 问题背景

人形机器人移动操作（loco-manipulation）的能力扩展依赖多样化的全身交互演示数据。现有做法主要依赖人类运动演示，或需要对每条轨迹单独进行工程化设计，这成为数据规模化的主要瓶颈。作者提出 HuScale，目标是在不依赖任务专属人类运动演示的条件下，实现任务级数据的可扩展生成，并配套设计策略模型 KeypointVLA。

### 方法

**数据生成流程（HuScale）**

- 以可复用的原子技能为基本单元。
- 原子技能通过物体中心的关键点位姿进行标定，这些关键点位姿由人类操作者在关键帧上指定，或由 GPT6 Astra 指定。
- HuScale 将这些技能组合成全身参考序列。
- 训练一个共享的全身跟踪器，用于在随机化场景中执行上述参考序列，覆盖仿真与真实世界两种环境。
- 该设计使得任务级数据生成无需任务专属的人类运动演示。
- 成功的执行过程（rollout）产出同步的视觉观测与全身动作，并与任务指令配对。

**策略学习与执行（KeypointVLA）**

- 使用基于关键点的动作头，从生成的演示中学习空间目标。
- 以先前的动作块（action chunks）为条件进行学习。
- 采用混合目标监督（blended-target supervision），以支持跨动作块的误差纠正与连续性。

### 实验设置与关键结果

- 生成效率：在单张 NVIDIA RTX 4090 上，HuScale 每小时最多生成 683 条轨迹，相当于 8.62 小时的演示数据。
- 数据效用研究：在三种 VLA 主干与六个任务上开展数据研究，验证了所生成演示用于策略训练的有效性。
- 迁移能力：KeypointVLA 结合视觉增强后，可在无真实世界演示的情况下零样本迁移至实体 Unitree G1。

### 结论

HuScale 通过原子技能标定与组合、共享全身跟踪器的随机化场景执行，绕开了对人类运动演示与逐轨迹工程的依赖，实现了任务级人形移动操作数据的可扩展生成；KeypointVLA 则借助关键点动作头与混合目标监督有效利用这些数据，并展现出向实体 Unitree G1 的零样本迁移能力。

## Overview

Scaling humanoid loco-manipulation requires diverse demonstrations of whole-body interaction. However, reliance on human motion demonstrations or per-trajectory engineering remains a major bottleneck to scaling up data generation. We introduce HuScale, a pipeline for scalable task-level data generation and humanoid loco-manipulation with KeypointVLA. For data generation, reusable atomic skills are calibrated through object-centric keypoint poses specified at keyframes by human operators or GPT6 Astra. HuScale then composes these skills into whole-body reference sequences. A shared whole-body tracker is trained to execute these references across randomized scenes, both in simulation and in the real world, enabling scalable task-level data generation without task-specific human motion demonstrations. Successful rollouts yield synchronized visual observations and whole-body actions paired with task instructions. For policy learning and execution, KeypointVLA uses a keypoint-based action head to learn spatial targets from the generated demonstrations. Conditioned on previous action chunks, it learns through blended-target supervision to support error correction and continuity across chunks. Experiments show that HuScale generates up to 683 trajectories (8.62 hours of demonstration data) per hour on a single NVIDIA RTX 4090. A data study across three VLA backbones and six tasks verifies the utility of the generated demonstrations for policy training. We also demonstrate that KeypointVLA, combined with visual augmentation, enables zero-shot transfer to a physical Unitree G1 without real-world demonstrations.

## 参考
- https://arxiv.org/abs/2611.36260
