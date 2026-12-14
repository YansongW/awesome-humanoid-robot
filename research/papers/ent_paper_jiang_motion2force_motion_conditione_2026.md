---
$id: ent_paper_jiang_motion2force_motion_conditione_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'Motion2Force: Motion-Conditioned Interaction-Force Augmentation for Humanoid Whole-Body Control'
  zh: 'Motion2Force: Motion-Conditioned Interaction-Force Augmentation for Humanoid Whole-Body Control'
  ko: 'Motion2Force: Motion-Conditioned Interaction-Force Augmentation for Humanoid Whole-Body Control'
summary:
  en: Humanoid robots can imitate complex whole-body motions from kinematic demonstrations, but these demonstrations typically
    lack interaction-force information, making it difficult to construct diverse training loads compatible with a given motion.
    Random-force augmentation may introduce loads inconsistent with motion dynamics, whereas explicit-object training typically
    requires task-specific scene ...
  zh: 该论文提出 Motion2Force，一种面向人形机器人全身控制的运动条件化交互力增强方法，可在不显式建模被操作物体的情况下，为已有运动示教补充交互力信息。方法结合质心线动量与角动量平衡、足部支撑约束以及手臂交互力矩预算，为静态与动态运动构建随相位变化的双手可行力集合，并通过时间耦合采样生成相邻时刻变化有界的多样化力轨迹。在
    Unitree G1 人形机器人上的仿真与零样本实机部署表明，该方法训练的策略在多种负载条件下均能保持参考运动跟踪，而仅运动与随机力基线在部分条件下失败。
  ko: Humanoid robots can imitate complex whole-body motions from kinematic demonstrations, but these demonstrations typically
    lack interaction-force information, making it difficult to construct diverse training loads compatible with a given motion.
    Random-force augmentation may introduce loads inconsistent with motion dynamics, whereas explicit-object training typically
    requires task-specific scene ...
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
- humanoid_whole_body_control
- motion_imitation
- interaction_force_augmentation
- sim_to_sim
- zero_shot_deployment
- unitree_g1
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-14'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-14). Bibliographic metadata from arXiv API (2612.12764);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.12764 Motion2Force: Motion-Conditioned Interaction-Force Augmentation for Humanoid Whole-Body Control'
  url: https://arxiv.org/abs/2612.12764
  date: '2026-12-08'
  accessed_at: '2026-12-14'
---

## 概述

人形机器人虽能从运动学示教中模仿复杂全身动作，但这类示教通常缺少交互力信息，难以构造与给定运动相匹配的多样化训练负载。随机力增强可能引入与运动动力学不一致的负载，而显式物体训练往往依赖任务特定的场景模型。为此，作者提出 Motion2Force，一种运动条件化的负载增强方法，无需显式建模被操作物体即可为现有运动示教提供交互力。该方法融合质心线动量与角动量平衡、足部支撑约束和手臂交互力矩预算，为静态与动态运动构造随相位变化的双手可行力集合，并以时间耦合采样生成相邻时刻变化有界的多样化力轨迹，再按相位与参考运动配对用于模仿训练。作者将生成的力分布与物体接触仿真结果进行比较，并在现有运动模仿框架内通过 sim-to-sim 测试与零样本实机部署评估策略。仿真中每个任务策略在所有测试负载下 20 次试验全部成功，而仅运动与随机力基线在若干条件下失败；在 35 kg 的 Unitree G1 上，每个任务仅需单一策略即可支持 57–130 kg 推、73–168 kg 拉、双手搬运 4 kg 箱子以及双手持握最高 10 kg 负载，同时保持行走与参考运动跟踪。

## 核心内容

### 问题背景
人形机器人能够从运动学示教中模仿复杂的全身动作，但这类示教通常不包含交互力信息，因此难以针对给定运动构造多样且合理的训练负载。随机力增强可能产生与运动动力学不相容的负载，而基于显式物体的训练通常需要任务特定的场景模型，泛化与构建成本较高。

### 方法
Motion2Force 是一种运动条件化的负载增强方法，目标是在不显式建模被操作物体的前提下，为已有运动示教提供交互力。

- **可行力集合构建**：结合质心线动量与角动量平衡、足部支撑约束以及手臂交互力矩预算，为静态与动态运动构造随相位变化的双手可行力集合。
- **时间耦合采样**：生成多样化的力轨迹，并约束相邻时间步之间的变化幅度，使力轨迹在时间上平滑有界。
- **配对与训练**：将生成的力轨迹按相位与参考运动配对，用于模仿训练。

### 实验设置与评估
- 将生成的力分布与来自物体接触仿真的力分布进行比较。
- 在现有运动模仿框架内训练策略，并通过 sim-to-sim 测试与零样本实机部署进行评估。
- 对比基线包括仅运动（motion-only）与随机力（random-force）方法。

### 关键结果
- 仿真中，每个任务策略在所有测试负载下 20 次试验全部成功，同时保持参考运动跟踪；仅运动与随机力基线在若干测试条件下失败。
- 在 35 kg 的 Unitree G1 人形机器人上，每个任务仅需单一策略即可支持：推负载 57–130 kg、拉负载 73–168 kg、双手搬运 4 kg 箱子、双手持握最高 10 kg 负载，并在这些条件下保持行走与参考运动跟踪。

### 结论
Motion2Force 通过运动条件化的可行力集合与时间耦合采样，为运动示教补充了与动力学一致的交互力信息，在不依赖显式物体模型的情况下提升了人形机器人全身控制策略对多样化负载的适应能力，并在仿真与实机零样本部署中得到验证。

## Overview

Humanoid robots can imitate complex whole-body motions from kinematic demonstrations, but these demonstrations typically lack interaction-force information, making it difficult to construct diverse training loads compatible with a given motion. Random-force augmentation may introduce loads inconsistent with motion dynamics, whereas explicit-object training typically requires task-specific scene models. We propose a motion-conditioned load-augmentation method that provides interaction forces for existing motion demonstrations without explicitly modeling manipulated objects. The method combines centroidal linear and angular momentum balance, foot-support constraints, and arm interaction-torque budgets to construct phase-dependent feasible sets of bimanual hand forces for both static and dynamic motions. Temporally coupled sampling generates diverse force trajectories with bounded changes between successive time steps, which are paired with reference motions by phase for imitation training. To assess the utility of the generated data, we compare force distributions with those from object-contact simulations and evaluate policies trained within an existing motion-imitation framework through sim-to-sim tests and zero-shot hardware deployment. In simulation, each task policy succeeds in all 20 trials at every tested load while tracking reference motions, whereas motion-only and random-force baselines fail under several tested conditions. On a 35-kg Unitree G1 humanoid robot, a single policy per task supports pushing loads of 57-130 kg, pulling loads of 73-168 kg, carrying a 4 kg box bimanually, and holding loads up to 10 kg with both hands, while maintaining walking and reference-motion tracking.

## 参考
- https://arxiv.org/abs/2612.12764
