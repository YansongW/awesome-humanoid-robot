---
$id: ent_paper_teng_supersafe_safe_humanoid_whole_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'SuperSafe: Safe Humanoid Whole-Body Control via Constrained Reinforcement Learning'
  zh: 'SuperSafe: Safe Humanoid Whole-Body Control via Constrained Reinforcement Learning'
  ko: 'SuperSafe: Safe Humanoid Whole-Body Control via Constrained Reinforcement Learning'
summary:
  en: General and expressive humanoid whole-body control requires tracking diverse human motions while maintaining safety
    in the physical world. In this work, we present SuperSafe, a whole-body humanoid control framework that jointly synthesizes
    a safe tracking policy and its candidate forward invariant set as the safety certificate. SuperSafe formulates humanoid
    motion tracking as a safety-constrained ...
  zh: SuperSafe 是一个面向人形机器人全身控制的框架，由 Sangli Teng、Huixuan Cheng、Andy Yat Ho Liu、Qiayuan Liao 与 Koushil Sreenath 提出，可同时合成安全跟踪策略及其候选前向不变集作为安全证书。该方法将人形运动跟踪建模为安全约束最优控制问题，并通过双层优化求解其
    epigraph 形式：内层借助可微世界模型学习预算条件化跟踪策略，外层搜索最优预算。实验表明，单一策略即可在实体人形机器人上跟踪高敏捷人体动作，并在动态环境中保持安全。
  ko: General and expressive humanoid whole-body control requires tracking diverse human motions while maintaining safety
    in the physical world. In this work, we present SuperSafe, a whole-body humanoid control framework that jointly synthesizes
    a safe tracking policy and its candidate forward invariant set as the safety certificate. SuperSafe formulates humanoid
    motion tracking as a safety-constrained ...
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
- constrained_reinforcement_learning
- safety_certificate
- bilevel_optimization
- motion_tracking
- forward_invariant_set
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-21'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-21). Bibliographic metadata from arXiv API (2612.22962);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.22962 SuperSafe: Safe Humanoid Whole-Body Control via Constrained Reinforcement Learning'
  url: https://arxiv.org/abs/2612.22962
  date: '2026-12-14'
  accessed_at: '2026-12-21'
---

## 概述

人形机器人要实现通用且富有表现力的全身控制，需要在物理世界中跟踪多样的人体动作，同时保证安全。SuperSafe 将这一需求形式化为安全约束最优控制问题，并采用双层优化求解其 epigraph 形式，从而联合得到安全跟踪策略与作为安全证书的候选前向不变集。内层问题通过可微世界模型学习一个预算条件化策略，其中预算刻画了为保障安全可牺牲多少跟踪性能；外层问题则搜索最优预算。实验显示，该框架使单一策略能够在实体人形机器人上跟踪高敏捷人体动作，并在动态环境中维持安全。

## 核心内容

### 问题背景
通用且富有表现力的人形全身控制，要求在物理世界中跟踪多样的人体动作，同时保持安全。SuperSafe 针对这一需求，提出一个联合合成安全跟踪策略与其安全证书的全身控制框架。

### 方法
- 将人形运动跟踪表述为安全约束最优控制问题，并求解其 epigraph 形式。
- 采用双层优化结构：
  - 内层问题：通过可微世界模型学习预算条件化跟踪策略；预算表示为确保安全可牺牲的跟踪性能额度。
  - 外层问题：搜索最优预算。
- 框架同时输出候选前向不变集，作为安全证书。

### 实验与结果
实验表明，所提方法使单一策略能够在实体人形机器人上跟踪高敏捷人体动作，并在动态环境中保持安全。演示见 https://supersafe-humanoid.github.io/ 。

### 结论
SuperSafe 通过双层优化联合获得安全跟踪策略与安全证书，实现了在实体人形机器人上兼顾高敏捷动作跟踪与动态环境安全性的全身控制。

## Overview

General and expressive humanoid whole-body control requires tracking diverse human motions while maintaining safety in the physical world. In this work, we present SuperSafe, a whole-body humanoid control framework that jointly synthesizes a safe tracking policy and its candidate forward invariant set as the safety certificate. SuperSafe formulates humanoid motion tracking as a safety-constrained optimal control problem and solves its epigraph form via bilevel optimization. In the inner problem, we learn a budget-conditioned tracking policy through a differentiable world model. The budget specifies how much tracking performance may be sacrificed to ensure safety. In the outer problem, we search for the optimal budget. Our experiments show that the proposed method enables a single policy to track highly agile human motions on a physical humanoid robot while maintaining safety in dynamic environments. The demos are at https://supersafe-humanoid.github.io/

## 参考
- https://arxiv.org/abs/2612.22962
