---
$id: ent_paper_liang_comebench_a_contract_structure_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'CoMeBench: A Contract-Structured Benchmark for Memory-Dependent Humanoid Loco-Manipulation'
  zh: 'CoMeBench: A Contract-Structured Benchmark for Memory-Dependent Humanoid Loco-Manipulation'
  ko: 'CoMeBench: A Contract-Structured Benchmark for Memory-Dependent Humanoid Loco-Manipulation'
summary:
  en: Humanoid loco-manipulation extends robotic interaction beyond fixed workspaces, enabling everyday tasks that span multiple
    locations and stages. A task-level success rate alone cannot distinguish a wrong choice of destination from the loss of
    an object on the way there. Evaluating these failures requires specifying what information a decision depends on and what
    physical conditions each skill ...
  zh: CoMeBench 是一个面向人形机器人移动操作的分层基准，由 Tianjiao Liang、Yu Huang 等人提出，将基础技能形式化为“契约”并组合成任务图，以显式刻画规划与执行语义。该基准基于 G1-Dex1 平台的人类监督遥操作流程采集数据，包含
    20 个任务、2.8k 条轨迹和超过 40 小时的数据，覆盖通用移动操作、依赖记忆的行为与长时程执行三类。作者在 Unitree G1 上评测了 13 种 VLA 与 WAM 策略，每个策略在每个任务上各进行 10 次试验。
  ko: Humanoid loco-manipulation extends robotic interaction beyond fixed workspaces, enabling everyday tasks that span multiple
    locations and stages. A task-level success rate alone cannot distinguish a wrong choice of destination from the loss of
    an object on the way there. Evaluating these failures requires specifying what information a decision depends on and what
    physical conditions each skill ...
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
- benchmark
- memory_dependent_behavior
- long_horizon_execution
- vision_language_action
- teleoperation
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-28'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-28). Bibliographic metadata from arXiv API (2612.36576);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.36576 CoMeBench: A Contract-Structured Benchmark for Memory-Dependent Humanoid Loco-Manipulation'
  url: https://arxiv.org/abs/2612.36576
  date: '2026-12-22'
  accessed_at: '2026-12-28'
---

## 概述

人形机器人的移动操作把交互范围从固定工作空间扩展到跨地点、跨阶段的日常任务，但仅凭任务级成功率无法区分“选错目的地”与“途中丢失物体”这类不同性质的失败。为此，CoMeBench 提出一种带显式规划与执行语义的分层基准：把基础技能形式化为契约，再组合为以具体物体和场景实例化的任务图，从而明确每个决策依赖哪些信息、每项技能需满足哪些物理条件。数据方面，作者借助 G1-Dex1 本体上的人类监督遥操作流程，汇集了带三路相机图像、关键帧与细粒度标注的高质量人形移动操作数据，共 20 个任务、2.8k 条轨迹、逾 40 小时，分为通用移动操作、依赖记忆的行为和长时程执行三类。评测在 Unitree G1 上进行，涵盖 13 种 VLA 与 WAM 策略，每个策略在每个任务上试验 10 次；技能契约用于追踪朝向完成的合法进展，任务专属指标则记录首个依赖历史的决策以及长时程任务中达成目标的比例。作者期望该基准成为通用人形移动操作的结构化测试平台，并支持对依赖记忆的决策及其物理执行的分析。

## 核心内容

### 问题背景

人形移动操作使机器人能够跨越多个地点与多个阶段完成日常任务，突破了固定工作空间的限制。然而，单一的任务级成功率指标存在明显局限：它无法区分“目的地选择错误”与“在前往途中丢失物体”这两类本质不同的失败。要评估这类失败，就必须明确决策所依赖的信息，以及每项技能必须满足的物理条件。

### 方法

CoMeBench 是一个引入显式规划与执行语义的分层基准，其核心设计包括：

- **技能契约**：将基础技能形式化为契约，明确每项技能的前置条件与执行要求。
- **任务图组合**：把契约组合成任务图，并用具体的物体与场景对任务图进行实例化。
- **数据采集**：依托 G1-Dex1 本体上的人类监督遥操作流程，汇集高质量的人形移动操作数据，包含三路相机图像、关键帧以及细粒度标注。

### 数据规模与任务分类

- 轨迹数量：2.8k 条
- 数据时长：超过 40 小时
- 任务数量：20 个，分为 3 类
- 三类任务：通用移动操作、依赖记忆的行为、长时程执行

### 实验设置

评测在 Unitree G1 上进行，共评估 13 种 VLA 与 WAM 策略；每个策略在每个任务上各进行 10 次试验，覆盖全部 20 个任务。

### 评价指标

- **技能契约**：追踪朝向任务完成的合法进展。
- **任务专属指标**：记录首个依赖历史的决策，以及长时程任务中达成目标的比例。

### 结论

作者期望 CoMeBench 能作为通用人形移动操作的结构化测试平台，并支持对依赖记忆的决策及其物理执行过程进行分析。

## Overview

Humanoid loco-manipulation extends robotic interaction beyond fixed workspaces, enabling everyday tasks that span multiple locations and stages. A task-level success rate alone cannot distinguish a wrong choice of destination from the loss of an object on the way there. Evaluating these failures requires specifying what information a decision depends on and what physical conditions each skill must satisfy. We introduce CoMeBench, a hierarchical benchmark for humanoid loco-manipulation that incorporates explicit planning and execution semantics. We formalize primitive skills as contracts and compose them into task graphs instantiated with concrete objects and scenes. Leveraging a human-supervised teleoperation pipeline in the G1-Dex1 embodiment, CoMeBench aggregates high-quality humanoid loco-manipulation data with three-camera images, keyframes, and fine-grained annotations. It comprises 2.8k trajectories and over 40 hours of data across 20 tasks in 3 categories, involving general loco-manipulation, memory-dependent behavior, and long-horizon execution. We evaluate 13 VLA and WAM policies on the Unitree G1, with 10 trials per policy on each of the 20 tasks. Skill contracts track valid progress toward completion, while task-specific measures record the first history-dependent decision and the fraction of goals achieved on long-horizon tasks. We expect CoMeBench to serve as a structured testbed for general-purpose humanoid loco-manipulation and support analysis of memory-dependent decisions and their physical execution.

## 参考
- https://arxiv.org/abs/2612.36576
