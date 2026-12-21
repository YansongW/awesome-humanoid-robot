---
$id: ent_paper_lin_mimic_free_humanoid_loco_manip_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: Mimic-Free Humanoid Loco-Manipulation via Agentic Reset Synthesis
  zh: Mimic-Free Humanoid Loco-Manipulation via Agentic Reset Synthesis
  ko: Mimic-Free Humanoid Loco-Manipulation via Agentic Reset Synthesis
summary:
  en: Learning humanoid loco-manipulation often relies on task-specific motion references and imitation-based training. Collecting
    or generating these references is costly, and generalizing to diverse start and goal configurations may require strategies
    beyond those demonstrated. Initializing reinforcement learning from diverse intermediate task states offers a way to explore
    alternative strategies in ...
  zh: 本文提出 ResetBot，一种无需任务特定运动参考的人形机器人全身 loco-manipulation 技能学习框架，由 Yifan Lin、Bowen Li、Ziyong Ma、Patrick Yin、Wenshan Wang
    与 Sebastian Scherer 完成。其核心是 agentic reset synthesis：利用编码智能体在任务工作范围内生成并验证强力重置状态，同时恢复执行器目标与底层控制器历史，以保留维持承载接触所需的力矩。策略以冻结的行为基础模型作为平衡先验，在笛卡尔空间中探索，并在多种人形
    loco-manipulation 任务上以共享奖励训练，还评估了在实体人形机器人上的 sim-to-real 迁移。
  ko: Learning humanoid loco-manipulation often relies on task-specific motion references and imitation-based training. Collecting
    or generating these references is costly, and generalizing to diverse start and goal configurations may require strategies
    beyond those demonstrated. Initializing reinforcement learning from diverse intermediate task states offers a way to explore
    alternative strategies in ...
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
- reinforcement_learning
- reset_synthesis
- sim_to_real
- whole_body_control
- agentic_learning
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-21'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-21). Bibliographic metadata from arXiv API (2612.31359);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: arXiv:2612.31359 Mimic-Free Humanoid Loco-Manipulation via Agentic Reset Synthesis
  url: https://arxiv.org/abs/2612.31359
  date: '2026-12-18'
  accessed_at: '2026-12-21'
---

## 概述

人形机器人 loco-manipulation 的学习通常依赖任务特定的运动参考与模仿式训练，而参考数据的采集或生成成本高，且难以泛化到多样的起始与目标构型。作者假设：在高自由度机器人上学习接触丰富技能时，多样化重置的收益取决于策略接管时机器人所能维持的中间交互范围。为此提出 ResetBot，通过编码智能体自动生成并验证覆盖任务工作范围的强力重置，每个重置在恢复机器人及场景物理状态的同时，也恢复执行器目标与底层控制器历史，从而保留承载接触所需的力矩。策略从这些状态出发，借助冻结的行为基础模型作为平衡先验在笛卡尔空间探索，并在多个任务上使用共享奖励训练；实验对比了基线方法、分析了学习动态，并在实体人形机器人上评估了 sim-to-real 迁移。

## 核心内容

### 问题背景
人形机器人 loco-manipulation 的学习往往依赖任务特定的运动参考和基于模仿的训练。这类参考的采集或生成代价高昂，而面对多样的起始与目标构型时，仅靠示范可能不足以覆盖所需策略。作者提出假设：在高自由度机器人上学习接触丰富技能时，多样化重置的价值取决于策略接管时机器人能够维持的中间交互范围。

### 方法
- **ResetBot**：一种 agentic 方法，用于在无任务特定运动参考的条件下学习目标条件化的全身技能。
- **agentic reset synthesis**：使用编码智能体在任务的工作范围内生成并验证强力重置（forceful resets）。
- **状态恢复**：每个重置在恢复机器人及场景物理状态的同时，也恢复执行器目标与底层控制器历史，以保留维持承载接触所需的力矩。
- **策略探索**：从这些重置状态出发，策略以冻结的行为基础模型作为平衡先验，在笛卡尔空间中探索。

### 实验设置
在多种人形 loco-manipulation 任务上，使用共享奖励训练策略；与基线方法进行对比，并研究学习动态；此外在实体人形机器人上评估所学策略的 sim-to-real 迁移。

### 结论
ResetBot 展示了在不依赖任务特定运动参考的情况下学习目标条件化全身 loco-manipulation 技能的可行性，并验证了所学策略向实体人形机器人的迁移。

## Overview

Learning humanoid loco-manipulation often relies on task-specific motion references and imitation-based training. Collecting or generating these references is costly, and generalizing to diverse start and goal configurations may require strategies beyond those demonstrated. Initializing reinforcement learning from diverse intermediate task states offers a way to explore alternative strategies in simulation. We hypothesize that when learning contact-rich skills on high-degree-of-freedom robots, the benefit of diverse resets depends on the range of intermediate interactions the robot can sustain as the policy takes control. We propose ResetBot, an agentic approach to learning goal-conditioned whole-body skills without task-specific motion references. At its core, agentic reset synthesis uses a coding agent to generate and validate forceful resets across the task's operating envelope. Each reset restores actuator targets and low-level controller history alongside the physical state of the robot and scene, preserving the effort needed to sustain load-bearing contacts. From these states, the policy explores in Cartesian space using a frozen behavior foundation model as a balance prior. Across diverse humanoid loco-manipulation tasks, we train policies with a shared reward. We evaluate ResetBot against baselines and study its learning dynamics. We further assessed sim-to-real transfer of the learned policy on a physical humanoid.

## 参考
- https://arxiv.org/abs/2612.31359
