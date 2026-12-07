---
$id: ent_paper_qian_qlimb_end_to_end_whole_body_co_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'QLIMB: End-to-End Whole-Body Control for Quadruped Loco-Manipulation and Balance on Complex Terrains'
  zh: 'QLIMB: End-to-End Whole-Body Control for Quadruped Loco-Manipulation and Balance on Complex Terrains'
  ko: 'QLIMB: End-to-End Whole-Body Control for Quadruped Loco-Manipulation and Balance on Complex Terrains'
summary:
  en: 'Equipping quadruped robots with manipulators significantly expands their operational workspace. However, for small-scale
    systems constrained by limited joint torques, achieving robust whole-body control on unstructured terrains remains a substantial
    challenge. Existing learning-based methods often face an inherent trade-off between locomotion stability and manipulation
    dexterity: traversing ...'
  zh: QLIMB 是一个面向小型四足机械臂的端到端全身控制框架，由 Quancheng Qian、Peng Zhai 等人提出。其核心是潜在信念混合机制，可自适应融合不同模式的状态表示，在单一策略内解耦敏捷运动与稳定操作的状态估计，并涌现出腿臂协调与自平衡能力。真实世界实验表明，该系统能在复杂地形上实现稳健运动与稳定操作。
  ko: 'Equipping quadruped robots with manipulators significantly expands their operational workspace. However, for small-scale
    systems constrained by limited joint torques, achieving robust whole-body control on unstructured terrains remains a substantial
    challenge. Existing learning-based methods often face an inherent trade-off between locomotion stability and manipulation
    dexterity: traversing ...'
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
- quadruped_loco_manipulation
- whole_body_control
- latent_belief_mixing
- complex_terrain
- end_to_end_learning
- leg_arm_coordination
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-07'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-07). Bibliographic metadata from arXiv API (2612.04860);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.04860 QLIMB: End-to-End Whole-Body Control for Quadruped Loco-Manipulation and Balance on Complex Terrains'
  url: https://arxiv.org/abs/2612.04860
  date: '2026-12-03'
  accessed_at: '2026-12-07'
---

## 概述

小型四足机器人加装机械臂可显著扩展作业空间，但受关节力矩限制，在非结构化地形上实现稳健全身控制仍很困难。现有学习方法面临运动稳定性与操作灵巧性之间的权衡：穿越地形带来的持续基座扰动会干扰状态观测，破坏精细操作学习；而仅在平地训练又无法获得适应非结构化环境的运动技能。为此，作者提出 QLIMB 端到端全身控制框架，引入潜在信念混合机制，自适应融合模式特定的状态表示，在统一策略中解耦敏捷运动与稳定操作的状态估计，使移动与交互模式之间能够平滑切换。该策略还涌现出腿臂协调能力，在操作过程中实现平滑的姿态调整与内在自平衡。大量真实世界实验显示，QLIMB 能让小型四足机械臂在挑战性地形上兼顾稳健运动与稳定操作。

## 核心内容

### 问题背景

为四足机器人配备机械臂能够显著扩展其可操作空间，但小型系统受关节力矩限制，在非结构化地形上实现稳健的全身控制仍是难题。现有基于学习的方法存在固有矛盾：一方面，穿越地形会引入持续的基座扰动，不断干扰状态观测，严重破坏精细操作的学习；另一方面，仅在平地上训练又无法得到适用于非结构化环境的稳健运动技能。运动稳定性与操作灵巧性因此难以兼得。

### 方法

作者提出 QLIMB，一个面向小型四足机械臂的端到端全身控制框架，主要包含以下设计：

- **潜在信念混合机制**：自适应地融合模式特定的状态表示，在统一策略内将敏捷运动与稳定操作的状态估计解耦，使机器能够在移动模式与交互模式之间无缝切换。
- **统一的全身控制策略**：以端到端方式学习运动与操作的联合控制，而非将两者分离处理。
- **涌现的腿臂协调**：策略在训练中自发形成腿与臂的协同行为，在操作时保证平滑的姿态适应与内在自平衡。

### 实验设置

论文通过大量真实世界实验进行验证，测试对象为小型四足机械臂系统，测试场景为具有挑战性的复杂地形。摘要未披露具体的实验平台型号、地形类型细节与对比基线。

### 关键结果

真实世界实验表明，QLIMB 使小型四足机械臂能够在挑战性地形上同时实现稳健的运动与稳定的操作，并支持移动与交互模式之间的平滑转换，在操作过程中表现出姿态自适应与自平衡能力。

### 结论

QLIMB 通过潜在信念混合机制缓解了运动稳定性与操作灵巧性之间的权衡，为受力矩约束的小型四足机械臂在非结构化地形上的全身移动操作提供了一种端到端学习方案。

## Overview

Equipping quadruped robots with manipulators significantly expands their operational workspace. However, for small-scale systems constrained by limited joint torques, achieving robust whole-body control on unstructured terrains remains a substantial challenge. Existing learning-based methods often face an inherent trade-off between locomotion stability and manipulation dexterity: traversing terrains introduces continuous base perturbations that constantly disturb state observations, significantly disrupting precise manipulation learning, whereas training exclusively on flat ground fails to yield robust locomotion skills for unstructured environments. To address these challenges, we propose QLIMB, a novel end-to-end whole-body control framework tailored for small-scale quadruped manipulators. We introduce a latent belief mixing mechanism that adaptively fuses mode-specific state representations to decouple state estimation for agile locomotion and stable manipulation within a unified policy, enabling seamless transitions between mobility and interaction modes. Furthermore, the policy exhibits emergent leg-arm coordination, ensuring smooth postural adaptations and intrinsic self-balancing during manipulation. Extensive real-world experiments demonstrate that QLIMB enables small-scale quadruped manipulators to achieve robust locomotion and stable manipulation on challenging terrains.

## 参考
- https://arxiv.org/abs/2612.04860
