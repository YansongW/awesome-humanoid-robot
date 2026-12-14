---
$id: ent_paper_team_thinker_rsi_a_self_improving_a_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'Thinker-RSI: A Self-Improving Agentic Harness for Humanoid Robot'
  zh: 'Thinker-RSI: A Self-Improving Agentic Harness for Humanoid Robot'
  ko: 'Thinker-RSI: A Self-Improving Agentic Harness for Humanoid Robot'
summary:
  en: Building autonomous humanoid robots requires not only diverse motor skills but also the ability to reason, coordinate,
    and improve through experience. We introduce Thinker-RSI, a self-improving agentic robot harness that unifies high-level
    reasoning, skill orchestration, and real-time control for tabletop manipulation and whole-body loco-manipulation. {Thinker-RSI
    adopts a three-system ...
  zh: Thinker-RSI 是 Thinker Team 提出的自改进智能体式人形机器人框架，面向桌面操作与全身移动操作任务。它采用推理智能体（S2）、异构技能库（S1）与实时控制系统（S0）的三系统架构，并引入 Harness RSI
    与 Policy RSI 构成的双环递归自改进机制。作者在 RoboDojo、RoboColiseum、DexJoCo 等仿真基准及 UBTECH 人形机器人实机上进行了评估。
  ko: Building autonomous humanoid robots requires not only diverse motor skills but also the ability to reason, coordinate,
    and improve through experience. We introduce Thinker-RSI, a self-improving agentic robot harness that unifies high-level
    reasoning, skill orchestration, and real-time control for tabletop manipulation and whole-body loco-manipulation. {Thinker-RSI
    adopts a three-system ...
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
- humanoid_robot
- self_improvement
- agentic_framework
- skill_orchestration
- loco_manipulation
- vision_language_action
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-14'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-14). Bibliographic metadata from arXiv API (2612.18668);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.18668 Thinker-RSI: A Self-Improving Agentic Harness for Humanoid Robot'
  url: https://arxiv.org/abs/2612.18668
  date: '2026-12-11'
  accessed_at: '2026-12-14'
---

## 概述

构建自主人形机器人不仅需要多样的运动技能，还需要推理、协调以及从经验中改进的能力。Thinker-RSI 将高层推理、技能编排与实时控制统一在一个自改进的智能体式机器人框架中，覆盖桌面操作和全身移动操作两类任务。其核心是三系统架构：S2 推理智能体负责高层决策，S1 异构技能库提供可调度的技能，S0 实时控制系统负责闭环执行；框架结合了视觉-语言-动作模型、世界-动作模型、几何条件运动生成与直接逆运动学，从而实现预测性动作审查、基于几何的运动规划与闭环执行。在此基础上，双环递归自改进机制让 Harness RSI 通过积累的经验优化任务策略、技能编排与恢复行为，Policy RSI 则从执行反馈中学习以改进底层模型。实验覆盖多个仿真基准与 UBTECH 人形机器人实机任务，验证了该框架在技能编排、自适应执行与经验驱动改进方面的有效性。

## 核心内容

### 问题背景
自主人形机器人需要同时具备多样化的运动技能，以及在推理、协调和从经验中持续改进方面的能力。现有方案往往将高层推理、技能调度与底层实时控制割裂处理，难以形成经验驱动的闭环改进。

### 方法
Thinker-RSI 采用三系统架构：

- **S2 推理智能体**：承担高层推理与任务决策。
- **S1 异构技能库**：提供可被编排调度的异构技能集合。
- **S0 实时控制系统**：负责实时闭环执行。

框架整合了视觉-语言-动作模型、世界-动作模型、几何条件运动生成以及直接逆运动学，由此支持预测性动作审查、基于几何的运动规划与闭环执行。

其核心是双环递归自改进机制：

- **Harness RSI**：通过积累的经验改进任务策略、技能编排与恢复行为。
- **Policy RSI**：从执行反馈中学习，改进底层模型。

### 实验设置
评估覆盖多个仿真基准，包括 RoboDojo、RoboColiseum 与 DexJoCo，并在 UBTECH 人形机器人上开展真实世界任务测试。任务类型包括桌面操作与全身移动操作。

### 关键结果与结论
实验表明该框架在技能编排、自适应执行与经验驱动改进方面具有有效性，为具备持续自改进能力的通用人形机器人提供了路径。

## Overview

Building autonomous humanoid robots requires not only diverse motor skills but also the ability to reason, coordinate, and improve through experience. We introduce Thinker-RSI, a self-improving agentic robot harness that unifies high-level reasoning, skill orchestration, and real-time control for tabletop manipulation and whole-body loco-manipulation. {Thinker-RSI adopts a three-system architecture, integrating a reasoning agent (S2), a heterogeneous skill library (S1), and a real-time control system (S0). By combining vision-language-action models, world-action models, geometry-conditioned motion generation, and direct inverse kinematics, Thinker-RSI enables predictive action review, geometry-grounded motion planning, and closed-loop execution. At its core is a dual-loop recursive self-improvement mechanism: Harness RSI refines task strategies, skill orchestration, and recovery behaviors through accumulated experience, while Policy RSI improves the underlying models through learning from execution feedback. We evaluate Thinker-RSI across multiple simulation benchmarks, including RoboDojo, RoboColiseum, and DexJoCo, as well as real-world tasks on the UBTECH humanoid robot. Our experiments demonstrate the effectiveness of the framework in skill orchestration, adaptive execution, and experience-driven improvement, paving the way toward general-purpose humanoid robots capable of continuous self-improvement.

## 参考
- https://arxiv.org/abs/2612.18668
