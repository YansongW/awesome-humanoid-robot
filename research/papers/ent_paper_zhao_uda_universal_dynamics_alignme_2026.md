---
$id: ent_paper_zhao_uda_universal_dynamics_alignme_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'UDA: Universal Dynamics Alignment for Humanoid Loco-Manipulation'
  zh: 'UDA: Universal Dynamics Alignment for Humanoid Loco-Manipulation'
  ko: 'UDA: Universal Dynamics Alignment for Humanoid Loco-Manipulation'
summary:
  en: 'Humanoid loco-manipulation policy learning faces a dynamics alignment problem: recovering the commands from heterogeneous
    demonstrations, that make a behavior foundation model (BFM) physically reproduce paired vision-motion data is hard. Because
    a floating-base humanoid is governed by its BFM''s closed-loop dynamics rather than kinematic targets, centimeter-scale
    drift breaks world-frame ...'
  zh: UDA（Universal Dynamics Alignment）是一种面向人形机器人 loco-manipulation 策略学习的前馈模型，用于将世界坐标系下的身体轨迹直接映射为 BFM 原生指令，从而在单次仿真 rollout
    中完成动力学对齐。该方法由 Zehui Zhao、Jiajun Hu 等人提出，无需指令标注的演示数据，也不依赖特定接口假设，通过以 BFM 原生运动先验正则化的动力学一致参考来缓解逆问题的不适定性。其核心价值在于将演示数据与执行控制器解耦，使人形数据可跨异构来源累积并跨代
    BFM 持续复用。
  ko: 'Humanoid loco-manipulation policy learning faces a dynamics alignment problem: recovering the commands from heterogeneous
    demonstrations, that make a behavior foundation model (BFM) physically reproduce paired vision-motion data is hard. Because
    a floating-base humanoid is governed by its BFM''s closed-loop dynamics rather than kinematic targets, centimeter-scale
    drift breaks world-frame ...'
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
- dynamics_alignment
- behavior_foundation_model
- inverse_dynamics
- motion_prior
- teleoperation
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-28'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-28). Bibliographic metadata from arXiv API (2612.34636);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.34636 UDA: Universal Dynamics Alignment for Humanoid Loco-Manipulation'
  url: https://arxiv.org/abs/2612.34636
  date: '2026-12-21'
  accessed_at: '2026-12-28'
---

## 概述

人形机器人 loco-manipulation 策略学习面临动力学对齐难题：由于浮动基座人形机器人受 BFM 闭环动力学支配而非运动学目标，厘米级漂移就会破坏世界坐标系下的视觉-接触一致性，且每次 BFM 升级都会使既有遥操作指令失效。现有方法需对每条演示进行昂贵的逐条仿真器搜索来反演 BFM 动力学，难以随数据集规模扩展，且监督信号不一致。UDA 将这一搜索摊销为一个前馈模型，把世界坐标系身体轨迹映射为 BFM 原生指令，仅需单次仿真 rollout。该方法既不要求指令标注的演示，也不依赖接口特定假设，并通过在动力学一致参考上训练、向 BFM 原生运动先验正则化来解决逆问题的不适定性。通过将演示与执行它们的控制器解耦，UDA 使人形数据能够跨异构来源累积，并在多代 BFM 之间持久保留。

## 核心内容

### 问题背景

人形机器人 loco-manipulation 策略学习中的核心障碍是**动力学对齐问题**：需要从异构演示中恢复指令，使行为基础模型（BFM）在物理上复现成对的视觉-运动数据。这一问题的根源在于，浮动基座人形机器人由 BFM 的闭环动力学支配，而非由运动学目标支配。因此，厘米级的漂移就会破坏世界坐标系下的视觉-接触一致性；同时，每次 BFM 升级都会使此前的遥操作指令失效，导致数据无法跨代复用。

现有方法通过昂贵的逐条演示仿真器搜索来反演 BFM 动力学，存在两方面缺陷：一是难以随数据集规模扩展，二是产生的监督信号不一致。

### 方法

UDA（Universal Dynamics Alignment）将上述搜索过程摊销为一个前馈模型，该模型把世界坐标系下的身体轨迹映射为 BFM 原生指令，且只需单次仿真 rollout 即可完成。

方法的关键设计包括：

- **无需指令标注的演示**：不要求演示数据带有指令标签。
- **不依赖接口特定假设**：不绑定特定 BFM 接口。
- **解决逆问题不适定性**：通过在动力学一致的参考上训练，并向 BFM 原生运动先验进行正则化，缓解逆问题的不适定性。
- **解耦演示与控制器**：将演示数据与执行它们的控制器分离，使人形数据能够跨异构来源累积，并在多代 BFM 之间持久保留。

### 实验设置与关键结果

摘要未提供具体实验设置、基准名称或量化结果数据。

### 结论

UDA 通过前馈式动力学对齐，将演示数据与执行控制器解耦，使人形机器人数据能够跨异构来源累积并跨代 BFM 复用，从而缓解了逐条仿真器搜索带来的扩展性与监督一致性问题。

## Overview

Humanoid loco-manipulation policy learning faces a dynamics alignment problem: recovering the commands from heterogeneous demonstrations, that make a behavior foundation model (BFM) physically reproduce paired vision-motion data is hard. Because a floating-base humanoid is governed by its BFM's closed-loop dynamics rather than kinematic targets, centimeter-scale drift breaks world-frame visual-contact consistency, and each BFM upgrade strands prior teleoperation commands. Existing methods invert BFM dynamics via costly per-demonstration simulator search, scaling poorly with dataset size and yielding inconsistent supervision. We propose Universal Dynamics Alignment (UDA), which amortizes this search into a feed-forward model mapping world-frame body trajectories to native BFM commands in a single simulated rollout. Requiring neither command-labeled demonstrations nor interface-specific assumptions, UDA resolves inverse-problem ill-posedness by training on dynamics-consistent references regularized toward a BFM-native motion prior. By decoupling demonstrations from the controller that executes them, UDA lets humanoid data accumulate across heterogeneous sources and persist across generations of BFMs.

## 参考
- https://arxiv.org/abs/2612.34636
