---
$id: ent_paper_xing_dynamimic_a_physics_informed_w_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'DynaMimic: A Physics-Informed World Model for Humanoid Motion Tracking'
  zh: 'DynaMimic: A Physics-Informed World Model for Humanoid Motion Tracking'
  ko: 'DynaMimic: A Physics-Informed World Model for Humanoid Motion Tracking'
summary:
  en: Whole-body motion tracking enables humanoid robots to reproduce diverse skills from human demonstrations. Existing model-free
    reinforcement learning methods either distill motion specialists into a single policy at the cost of performance or train
    a generalist policy directly using cluster-scale computation. SuperMimic reduces this computational cost through a differentiable
    world model that ...
  zh: DynaMimic 是一种面向人形机器人全身运动跟踪的可微世界模型，由 Chaoyue Xing、Linyi Huang、Yiting He、Yixuan Yin、Siqi Hou、Yi Zhang、Liyuan Pan、Miaomiao
    Liu 等人提出。其核心是在状态预测中显式引入共享物理规律：网络为每个候选支撑连杆预测接触力旋量（contact wrench）与残差广义力，再通过闭式 Lagrangian 前向动力学计算下一状态。在 60 条完整 LAFAN1 动作上，其平均每关节位置误差（MPJPE）相较
    SuperMimic 降低 18.6%。
  ko: Whole-body motion tracking enables humanoid robots to reproduce diverse skills from human demonstrations. Existing model-free
    reinforcement learning methods either distill motion specialists into a single policy at the cost of performance or train
    a generalist policy directly using cluster-scale computation. SuperMimic reduces this computational cost through a differentiable
    world model that ...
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
- humanoid_motion_tracking
- world_model
- differentiable_physics
- lagrangian_dynamics
- contact_wrench
- sim_to_real
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-11-30'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-11-30). Bibliographic metadata from arXiv API (2611.32944);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2611.32944 DynaMimic: A Physics-Informed World Model for Humanoid Motion Tracking'
  url: https://arxiv.org/abs/2611.32944
  date: '2026-11-24'
  accessed_at: '2026-11-30'
---

## 概述

全身运动跟踪让人形机器人能够复现人类演示中的多样技能，但现有无模型强化学习方法要么以性能为代价把多个运动专家蒸馏为单一策略，要么依赖集群级算力直接训练通用策略。SuperMimic 通过可微世界模型从当前状态与动作预测下一状态，隐式学习跨运动共享的物理规律，从而降低计算开销，但这种隐式建模未必能完整刻画底层物理过程，尤其在支撑切换附近的误差会在用于训练跟踪策略的想象 rollout 中累积。DynaMimic 针对这一问题，将共享物理显式写入状态预测：网络预测各候选支撑连杆上的接触力旋量与残差广义力，并借助闭式 Lagrangian 前向动力学推导下一状态。在 60 条完整 LAFAN1 动作上，DynaMimic 的平均每关节位置误差较 SuperMimic 降低 18.6%；在地形跟踪任务中，两者输入相同的局部高度图，DynaMimic 相较地形条件化的 SuperMimic 在 A3 Parkour 上降低 14.9%（66.15 至 56.28 mm），在 GRAIL 地形片段上降低 10.8%（141.88 至 126.57 mm）。在真实 A3 人形机器人上，所学策略可完成倒地恢复、侧手翻与箱体翻越等多样技能。

## 核心内容

### 问题背景

全身运动跟踪是人形机器人从人类演示中习得多样技能的关键途径。现有无模型强化学习路线存在两种取舍：一是将多个运动专家策略蒸馏为单一策略，但会损失性能；二是直接用集群规模算力训练通用策略，代价高昂。SuperMimic 通过可微世界模型降低这一计算成本，该模型以当前状态和动作为输入预测下一状态，从而隐式学习各运动共享的物理规律。然而，这种隐式形式可能无法充分刻画底层物理过程，导致支撑状态变化附近的误差在训练跟踪策略所用的想象 rollout 中逐步累积。

### 方法

DynaMimic 是一个可微世界模型，其特点是在状态预测中显式融入共享物理：

- 网络为每个候选支撑连杆预测一个接触力旋量（contact wrench），并预测一个残差广义力；
- 利用上述预测，通过闭式 Lagrangian 前向动力学计算下一状态，而非仅由网络直接回归状态。

这一设计把接触与动力学结构写入模型，使预测受物理约束引导。

### 实验设置

- 运动跟踪基准：60 条完整的 LAFAN1 动作。
- 地形跟踪：两种方法输入相同的局部高度图，与地形条件化的 SuperMimic 对比；评测场景包括 A3 Parkour 与 GRAIL 地形片段。
- 真机验证：在真实 A3 人形机器人上部署所学策略。

### 关键结果

- 在 60 条完整 LAFAN1 动作上，DynaMimic 的平均每关节位置误差（MPJPE）相较 SuperMimic 降低 18.6%。
- 地形跟踪中，相较地形条件化的 SuperMimic，DynaMimic 在 A3 Parkour 上 MPJPE 降低 14.9%（66.15 降至 56.28 mm），在 GRAIL 地形片段上降低 10.8%（141.88 降至 126.57 mm）。
- 在真实 A3 人形机器人上，所学策略能够执行倒地恢复、侧手翻和箱体翻越等多种技能。

### 结论

将共享物理以接触力旋量与残差广义力的形式显式建模，并通过闭式 Lagrangian 前向动力学进行状态预测，可有效缓解支撑切换附近的误差累积，在运动跟踪与地形跟踪任务上均优于隐式建模的 SuperMimic，并成功迁移到真实 A3 人形机器人。

## Overview

Whole-body motion tracking enables humanoid robots to reproduce diverse skills from human demonstrations. Existing model-free reinforcement learning methods either distill motion specialists into a single policy at the cost of performance or train a generalist policy directly using cluster-scale computation. SuperMimic reduces this computational cost through a differentiable world model that implicitly learns the physics shared across motions by predicting the next state from the current state and action. However, this implicit formulation may not fully capture the underlying physical processes. Errors around changes of support can accumulate over imagined rollouts used to train the tracking policy. To address this challenge, we introduce DynaMimic, a differentiable world model that explicitly incorporates shared physics into state prediction. Specifically, its network predicts a contact wrench at each candidate support link and a residual generalized force. DynaMimic then uses these predictions to compute the next state through closed-form Lagrangian forward dynamics. Across 60 full LAFAN1 motions, DynaMimic reduces mean per-joint position error (MPJPE) by 18.6% relative to SuperMimic. For terrain tracking, we give both methods the same local height maps. Relative to terrain-conditioned SuperMimic, DynaMimic reduces MPJPE by 14.9% on A3 Parkour (66.15 to 56.28~mm) and by 10.8% on GRAIL terrain clips (141.88 to 126.57~mm). On a real A3 humanoid, the learned policies can perform diverse skills, such as floor recovery, cartwheel and a box vault.

## 参考
- https://arxiv.org/abs/2611.32944
