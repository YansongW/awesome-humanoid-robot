---
$id: ent_paper_zeng_finedex_bridging_fine_grained_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'FineDex: Bridging Fine-Grained Human-Object Interaction Generation to Dexterous Humanoid Manipulation'
  zh: 'FineDex: Bridging Fine-Grained Human-Object Interaction Generation to Dexterous Humanoid Manipulation'
  ko: 'FineDex: Bridging Fine-Grained Human-Object Interaction Generation to Dexterous Humanoid Manipulation'
summary:
  en: 'Dexterity is, at its core, finger-level control, yet existing dexterous manipulation and human-object interaction (HOI)
    generation methods rarely let one specify how an interaction is performed: five-fingered hands are often reduced to grippers,
    or finger usage is copied from individual human demonstrations. We present FineDex, a framework that makes finger-level
    intent both expressible and ...'
  zh: FineDex 是一个让人形机器人实现手指级精细操控的框架，由 Yujia Zeng、Yuxin Chen 等来自 Koushil Sreenath 与 Masayoshi Tomizuka 等团队的研究者提出。它能够根据关于手部选择、具体手指以及与铰接物体接触的细粒度指令，生成协调的人体、手部与物体运动，并将这些生成结果作为可执行先验，在物理数字孪生中通过练习发现可行的接触策略。实验表明其在
    HOI 生成质量与细粒度可控性上达到当前最优，并显著提升灵巧操控成功率，且已成功部署于真实灵巧人形机器人。
  ko: 'Dexterity is, at its core, finger-level control, yet existing dexterous manipulation and human-object interaction (HOI)
    generation methods rarely let one specify how an interaction is performed: five-fingered hands are often reduced to grippers,
    or finger usage is copied from individual human demonstrations. We present FineDex, a framework that makes finger-level
    intent both expressible and ...'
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
- dexterous_manipulation
- human_object_interaction
- humanoid_robot
- fine_grained_control
- digital_twin
- motion_generation
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-11-30'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-11-30). Bibliographic metadata from arXiv API (2611.34884);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2611.34884 FineDex: Bridging Fine-Grained Human-Object Interaction Generation to Dexterous Humanoid Manipulation'
  url: https://arxiv.org/abs/2611.34884
  date: '2026-11-25'
  accessed_at: '2026-11-30'
- id: src_002
  type: website
  title: Project page
  url: https://finedex.github.io/
  accessed_at: '2026-11-30'
---

## 概述

现有灵巧操控与人物交互（HOI）生成方法很少允许用户指定交互的执行方式：五指手常被简化为夹爪，或直接照搬单个人类演示中的手指使用方式。FineDex 针对这一问题，将手指级意图同时做到"可表达"与"可执行"。该框架学习协调的人体、手部与物体运动，并遵循关于手部选择、单根手指以及与铰接物体接触的细粒度指令。为连接生成与执行，FineDex 把生成的交互作为可操作先验，让智能体在基于物理的数字孪生中通过练习发现物理可行的接触策略。该方法在测试时自适应而无需针对每个实例重新训练，从而泛化到不同细粒度指令与物体配置。实验显示其在 HOI 生成质量与细粒度可控性上达到当前最优，灵巧操控成功率大幅提升，并成功部署到真实灵巧人形机器人上。

## 核心内容

### 问题背景

灵巧性的核心在于手指级控制，但现有的灵巧操控方法与人物交互（HOI）生成方法普遍缺乏对"交互如何被执行"的指定能力。常见做法是将五指手简化为夹爪，或从单个人类演示中复制手指使用方式，导致手指级意图既难以表达，也难以执行。

### 方法

FineDex 提出一个同时支持表达与执行的框架，主要包含两个环节：

- **细粒度交互生成**：学习协调的人体、手部与物体运动，遵循关于手部选择、单根手指使用以及与铰接物体接触的细粒度指令。
- **生成到执行的桥接**：将生成的交互作为可操作先验，供智能体在基于物理的数字孪生中通过练习发现物理可行的接触策略。

该方法在测试时进行自适应，无需针对每个实例重新训练，因此能够泛化到不同的细粒度指令与物体配置。

### 实验与结果

- HOI 生成质量与细粒度可控性达到当前最优（state-of-the-art）。
- 灵巧操控成功率取得显著提升。
- 成功部署于真实灵巧人形机器人。

### 结论

FineDex 使手指级意图既可表达又可执行，通过生成先验与物理数字孪生中的练习相结合，实现了跨指令与物体配置的泛化，并验证了从生成到真实人形机器人部署的完整链路。

## Overview

Dexterity is, at its core, finger-level control, yet existing dexterous manipulation and human-object interaction (HOI) generation methods rarely let one specify how an interaction is performed: five-fingered hands are often reduced to grippers, or finger usage is copied from individual human demonstrations. We present FineDex, a framework that makes finger-level intent both expressible and executable. FineDex learns coordinated human body, hand, and object motions that follow fine-grained instructions on hand selection, individual fingers, and contacts with articulated objects. To bridge generation and execution, FineDex leverages generated interactions as actionable priors for an agent that discovers physically feasible contact strategies through practice in a physics-based digital twin. By adapting at test time without per-instance retraining, FineDex generalizes across fine-grained instructions and object configurations. Experiments demonstrate state-of-the-art HOI generation quality and fine-grained controllability, substantial improvements in dexterous manipulation success, and successful deployment on a real dexterous humanoid robot.

## 参考
- https://arxiv.org/abs/2611.34884
- https://finedex.github.io/
