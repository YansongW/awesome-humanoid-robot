---
$id: ent_paper_zhong_gram_geometric_relational_acti_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'GRAM: Geometric Relational Action Model for Robotic Manipulation'
  zh: 'GRAM: Geometric Relational Action Model for Robotic Manipulation'
  ko: 'GRAM: Geometric Relational Action Model for Robotic Manipulation'
summary:
  en: Recent Vision-Language-Action models have achieved strong robotic manipulation performance by predicting future visual
    goals to guide action generation through inverse dynamics. However, we find that policies learn shortcuts from visual-goal
    conditioning that limit spatial generalization, and these shortcuts continue to dominate even when additional geometric
    information is provided. To address ...
  zh: GRAM（Geometric Relational Action Model）是 Yingji Zhong 等人提出的统一模型，将几何感知、关系建模与动作提议生成整合在一起，用于机器人操作。作者发现现有 Vision-Language-Action
    模型会从视觉目标条件中学习捷径，从而限制空间泛化能力，即使额外提供几何信息也无法消除。GRAM 通过显式解耦交互实体的任务相关几何建模并构建实体间关系，再将其解码为动作提议，从而缓解捷径学习。作者还提出 RoboCasa-Geom 基准，用于系统评估空间泛化能力。
  ko: Recent Vision-Language-Action models have achieved strong robotic manipulation performance by predicting future visual
    goals to guide action generation through inverse dynamics. However, we find that policies learn shortcuts from visual-goal
    conditioning that limit spatial generalization, and these shortcuts continue to dominate even when additional geometric
    information is provided. To address ...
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
- robotic_manipulation
- vision_language_action
- spatial_generalization
- geometric_reasoning
- relational_modeling
- humanoid_robot
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-28'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-28). Bibliographic metadata from arXiv API (2612.40603);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.40603 GRAM: Geometric Relational Action Model for Robotic Manipulation'
  url: https://arxiv.org/abs/2612.40603
  date: '2026-12-24'
  accessed_at: '2026-12-28'
- id: src_002
  type: website
  title: Project page
  url: https://xpeng-robotics.github.io/gram/
  accessed_at: '2026-12-28'
---

## 概述

近期 Vision-Language-Action 模型通过预测未来视觉目标并借助逆动力学引导动作生成，在机器人操作任务上表现优异，但作者指出这类策略会从视觉目标条件中习得捷径，损害空间泛化，且该问题在补充几何信息后依然存在。为此，论文提出 Geometric Relational Action Model（GRAM），把几何感知、关系建模和动作提议生成统一到单一模型中：在几何特征基础上，显式解耦交互实体的任务相关几何建模，并构建实体之间的关系表示，再将这些关系表示解码为动作提议以指导动作生成。该设计有效缓解了捷径学习，使策略能够自适应地同时利用视觉世界建模与几何推理。为系统评估空间泛化，作者进一步构建 RoboCasa-Geom，涵盖插值与外推、组合与关系泛化，并对横向位置、深度和高度进行受控变化。GRAM 在 RoboCasa GR1 Tabletop 基准、其分布外变体以及 RoboCasa-Geom 上均取得领先表现，并在真实 IRON 人形机器人上的实验进一步验证了其空间推理能力。

## 核心内容

### 问题背景

近期 Vision-Language-Action 模型通过预测未来视觉目标，并借助逆动力学将目标转化为动作，在机器人操作上取得了较强性能。但作者发现，这类策略会从视觉目标条件中学习到捷径，从而限制空间泛化能力；更关键的是，即使额外提供几何信息，这些捷径依然占据主导地位。

### 方法

论文提出 Geometric Relational Action Model（GRAM），一个将几何感知、关系建模与动作提议生成整合在一起的统一模型：

- 在几何特征的基础上，显式解耦交互实体的任务相关几何建模；
- 构建实体之间的关系表示；
- 将关系表示解码为动作提议，用以指导动作生成。

该设计旨在缓解捷径学习，使策略能够自适应地同时利用视觉世界建模与几何推理。

### 评估基准

作者提出 RoboCasa-Geom，用于系统评估空间泛化，覆盖：

- 插值与外推；
- 组合泛化与关系泛化；
- 对横向位置、深度和高度进行受控变化。

### 实验结果

GRAM 在 RoboCasa GR1 Tabletop 基准、其分布外变体以及 RoboCasa-Geom 上均取得领先性能。在真实 IRON 人形机器人上的实验进一步表明其在空间推理方面的有效性。

### 结论

GRAM 通过显式的关系几何建模与动作提议生成，缓解了视觉目标条件带来的捷径学习问题，并在仿真基准与真实人形机器人上验证了空间泛化与空间推理能力。

## Overview

Recent Vision-Language-Action models have achieved strong robotic manipulation performance by predicting future visual goals to guide action generation through inverse dynamics. However, we find that policies learn shortcuts from visual-goal conditioning that limit spatial generalization, and these shortcuts continue to dominate even when additional geometric information is provided. To address this limitation, we propose a Geometric Relational Action Model (GRAM), a unified model that integrates geometric perception, relational modeling, and action proposal generation. Building on geometric features, GRAM explicitly decouples the modeling of task-relevant geometry for interacting entities and constructs relations between them. These relational representations are then decoded into action proposals to guide action generation. This design effectively mitigates shortcut learning, enabling the policy to adaptively exploit both visual world modeling and geometric reasoning. We further introduce RoboCasa-Geom to systematically evaluate spatial generalization, including interpolation and extrapolation as well as combinatorial and relational generalization, with controlled variations in lateral position, depth, and height. GRAM achieves leading performance on the RoboCasa GR1 Tabletop benchmark, its out-of-distribution variants, and RoboCasa-Geom. Experiments on a real-world IRON humanoid robot further demonstrate its effectiveness in spatial reasoning.

## 参考
- https://arxiv.org/abs/2612.40603
- https://xpeng-robotics.github.io/gram/
