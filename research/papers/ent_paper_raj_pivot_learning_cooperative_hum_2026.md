---
$id: ent_paper_raj_pivot_learning_cooperative_hum_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'PIVOT: Learning Cooperative Humanoid Loco-Manipulation in Confined Spaces'
  zh: 'PIVOT: Learning Cooperative Humanoid Loco-Manipulation in Confined Spaces'
  ko: 'PIVOT: Learning Cooperative Humanoid Loco-Manipulation in Confined Spaces'
summary:
  en: While humanoid robots can walk, carry, and manipulate on their own, many everyday objects, from ladders to dining tables,
    can be too large for one robot to transport alone and require two to work as a team. In this paper, we develop a learning
    framework for vision-based cooperative transport, allowing two humanoid robots to carry long and large objects through
    confined passages. Our approach ...
  zh: 该论文提出 PIVOT，一个面向双人形机器人协同搬运的学习框架，使两台人形机器人能够协作将长而大的物体运送通过狭窄通道。作者为 Amir Hossain Raj、Dibyendu Das、Harsh Rangwala 与 Xuesu
    Xiao。核心思路是将两个机器人连同共享负载视为单一系统：在附着于负载的坐标系中融合双方视角，由单一策略同时规划两个搬运者的运动，并通过仿真、人类演示与真实机器人数据联合训练一个集中式策略，再用强化学习精调。
  ko: While humanoid robots can walk, carry, and manipulate on their own, many everyday objects, from ladders to dining tables,
    can be too large for one robot to transport alone and require two to work as a team. In this paper, we develop a learning
    framework for vision-based cooperative transport, allowing two humanoid robots to carry long and large objects through
    confined passages. Our approach ...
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
- cooperative_transport
- multi_robot_coordination
- vision_based_control
- reinforcement_learning
- confined_space_navigation
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-11-30'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-11-30). Bibliographic metadata from arXiv API (2611.36906);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2611.36906 PIVOT: Learning Cooperative Humanoid Loco-Manipulation in Confined Spaces'
  url: https://arxiv.org/abs/2611.36906
  date: '2026-11-27'
  accessed_at: '2026-11-30'
---

## 概述

论文关注的是单台人形机器人难以独立搬运的大型物体（如梯子、餐桌）需要双机协作的现实场景，目标是让两台人形机器人共同搬运长而大的物体穿越受限通道。作者将两个机器人及其共享负载建模为一个整体系统，把双方的视觉观测统一融合到负载坐标系下，从而由一个策略同时输出两台机器人的运动。训练上采用统一流程，将仿真数据、人类演示和真实机器人数据结合起来监督一个集中式策略，并进一步用强化学习进行优化。最终策略部署在两台人形机器人上，能够搬运多种物体通过带转弯、收窄段和低矮天花板的走廊，并对训练中未见的布局与物体表现出泛化能力。

## 核心内容

### 问题背景

人形机器人已能独立行走、携带与操作物体，但梯子、餐桌等日常物体往往体积过大，单台机器人无法独自搬运，需要两台机器人协同完成。论文聚焦于视觉驱动的协同搬运问题：两台人形机器人需共同搬运长而大的物体，并穿越狭窄通道。

### 方法

- **系统建模**：将两台机器人连同其共享负载视为一个单一系统，而非两个独立智能体。
- **视角融合**：将两台机器人的视觉观测融合到附着于负载的坐标系中，使策略在负载中心视角下理解整体状态。
- **集中式策略**：由单一策略同时规划两台搬运者的运动，实现协同。
- **统一训练流程**：结合仿真、人类演示与真实机器人数据，对集中式策略进行监督训练，随后使用强化学习进一步精调。

### 实验设置

策略部署在两台人形机器人上，测试场景为包含转弯、通道收窄与低矮天花板的走廊，搬运对象为多种不同物体。

### 关键结果

- 所得策略能够将多种物体搬运通过带转弯、收窄段和低天花板的走廊。
- 策略对训练中未见的布局与物体展现出泛化能力。

### 结论

将双机器人及其共享负载统一为一个系统、在负载坐标系中融合视角并进行集中式规划，是實現受限空间内人形机器人协同搬运的有效途径；多源数据监督加强化学习精调的训练流程支撑了真实机器人上的部署与泛化。

## Overview

While humanoid robots can walk, carry, and manipulate on their own, many everyday objects, from ladders to dining tables, can be too large for one robot to transport alone and require two to work as a team. In this paper, we develop a learning framework for vision-based cooperative transport, allowing two humanoid robots to carry long and large objects through confined passages. Our approach treats the two robots as a single system built around the load they share: their views are fused in a frame attached to the load, and one policy plans its motion together with both carriers. A unified training pipeline combines simulation, human demonstrations, and real-robot data to supervise one centralized policy, which is then refined with reinforcement learning. Deployed on two humanoid robots, the resulting policy transports diverse objects through corridors with turns, narrowings, and low ceilings, and generalizes to layouts and objects not seen in training.

## 参考
- https://arxiv.org/abs/2611.36906
