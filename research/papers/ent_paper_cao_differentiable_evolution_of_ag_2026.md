---
$id: ent_paper_cao_differentiable_evolution_of_ag_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: Differentiable evolution of agile agents
  zh: Differentiable evolution of agile agents
  ko: Differentiable evolution of agile agents
summary:
  en: It is usually much easier to compute meaningful policy gradients than meaningful design gradients, especially in jointed
    rigid bodies that move quickly and gracefully on land. Whereas soft bodies without bones and joints naturally lend themselves
    to continuous modeling, they are generally slower, weaker, and less interesting in terrestrial environments. Here we demonstrate
    end-to-end ...
  zh: 该论文由 Yuchen Cao 与 Sam Kriegman 完成，提出了一种面向关节式刚体智能体的端到端可微进化方法，使具备敏捷足式运动能力的机器人设计能够通过梯度优化被发现。方法从原始胶囊体出发，让关节连杆在进化过程中生长、移动、收缩与消失，并借助共享通用策略与设计分布的同时更新实现样本高效的优化。
  ko: It is usually much easier to compute meaningful policy gradients than meaningful design gradients, especially in jointed
    rigid bodies that move quickly and gracefully on land. Whereas soft bodies without bones and joints naturally lend themselves
    to continuous modeling, they are generally slower, weaker, and less interesting in terrestrial environments. Here we demonstrate
    end-to-end ...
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
- differentiable_evolution
- legged_locomotion
- articulated_agents
- design_optimization
- universal_policy
- morphology_evolution
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-28'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-28). Bibliographic metadata from arXiv API (2612.39717);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: arXiv:2612.39717 Differentiable evolution of agile agents
  url: https://arxiv.org/abs/2612.39717
  date: '2026-12-23'
  accessed_at: '2026-12-28'
---

## 概述

在陆地上快速而优雅运动的关节式刚体中，计算有意义的设计梯度通常比计算策略梯度困难得多；而无骨骼关节的软体虽天然适合连续建模，却往往更慢、更弱、在陆地环境中趣味性不足。本文展示了关节式智能体的端到端可微进化，能够产生敏捷的足式运动行为。研究从原始胶囊体起步，依据适应度对设计变量的导数，让关节连杆在进化时间中生长、沿身体移动，同时其他连杆收缩并消失。设计变量从分布中采样以生成设计种群，并由一个共享的通用策略控制；梯度在种群个体之间以及每次前向仿真内部的截断学习窗口上取平均，从而同时更新设计分布与通用控制器。这一机制实现了对具有出色运动行为的新型机器人的样本高效发现与基于梯度的优化。

## 核心内容

### 问题背景
在陆地上快速、优雅运动的关节式刚体中，计算有意义的设计梯度通常远比计算有意义的策略梯度困难。无骨骼与关节的软体虽然天然适合连续建模，但一般更慢、更弱，在陆地环境中也不那么有趣。作者希望解决关节式智能体的设计优化难题，实现端到端可微的进化。

### 方法
- 起点为原始胶囊体（primordial capsule），关节连杆在进化时间中依据适应度对设计变量的导数而出现、生长并沿身体移动，同时其他连杆收缩并消失。
- 设计变量从分布中采样，生成一个设计种群，这些设计由一个共享的通用策略（universal policy）控制。
- 梯度在种群中的个体之间取平均，并在每次前向仿真内部的截断学习窗口上取平均，用于同时更新设计分布与通用控制器。

### 关键结果与结论
该方法实现了对具有出色运动行为的新型机器人的样本高效发现与基于梯度的优化，展示了关节式智能体敏捷足式运动的端到端可微进化能力。

## Overview

It is usually much easier to compute meaningful policy gradients than meaningful design gradients, especially in jointed rigid bodies that move quickly and gracefully on land. Whereas soft bodies without bones and joints naturally lend themselves to continuous modeling, they are generally slower, weaker, and less interesting in terrestrial environments. Here we demonstrate end-to-end differentiable evolution of articulated agents capable of agile legged locomotion. Starting from a primordial capsule, jointed links emerge and grow and move along the body as others shrink and disappear, across evolutionary time, depending on derivatives of fitness with respect to design variables. These variables were sampled from a distribution to produce a population of designs, which were controlled by a shared universal policy. Gradients were averaged across individuals in the population and across truncated learning windows inside each forward simulation to update the design distribution and universal controller concurrently. This enables the sample-efficient discovery and gradient-based optimization of novel robots with exciting athletic behaviors.

## 参考
- https://arxiv.org/abs/2612.39717
