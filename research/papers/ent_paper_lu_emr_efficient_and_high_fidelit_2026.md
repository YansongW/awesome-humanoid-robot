---
$id: ent_paper_lu_emr_efficient_and_high_fidelit_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'EMR: Efficient and High-Fidelity Motion Retargeting for Humanoids and Dexterous Hands'
  zh: 'EMR: Efficient and High-Fidelity Motion Retargeting for Humanoids and Dexterous Hands'
  ko: 'EMR: Efficient and High-Fidelity Motion Retargeting for Humanoids and Dexterous Hands'
summary:
  en: 'Large-scale human motion datasets offer a scalable path toward general-purpose humanoid robots, but transferring human
    demonstrations to robot embodiments requires kinematic retargeting for locomotion, dexterous manipulation, and whole-body
    human-object interaction (HOI). Most existing methods address a single domain and face a trade-off between speed and physical
    fidelity: fast retargeters ...'
  zh: EMR 是一个统一的运动学重定向框架，由 Zuxing Lu、Jinyi Sun、Han Zhou、Changyin Sun、Xingxing Zuo 提出，可在 CPU 上高效处理运动、灵巧操作与全身人-物交互三类任务。它通过预计算轻量几何代理并构建紧凑线性化约束、再对约束进行剪枝以维持固定计算预算，从而避免昂贵的在线网格碰撞查询。在六个数据集、两种人形机器人与两种灵巧手上，EMR
    相比接触感知基线在单 CPU 线程上快 8-600 倍，将足部穿透帧降低 2.5-9.5 个百分点至零，并将灵巧操作的穿透门控接触率提升 18-30 个百分点。
  ko: 'Large-scale human motion datasets offer a scalable path toward general-purpose humanoid robots, but transferring human
    demonstrations to robot embodiments requires kinematic retargeting for locomotion, dexterous manipulation, and whole-body
    human-object interaction (HOI). Most existing methods address a single domain and face a trade-off between speed and physical
    fidelity: fast retargeters ...'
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
- motion_retargeting
- humanoid_robotics
- dexterous_manipulation
- human_object_interaction
- kinematic_constraints
- contact_awareness
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-07'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-07). Bibliographic metadata from arXiv API (2612.03948);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.03948 EMR: Efficient and High-Fidelity Motion Retargeting for Humanoids and Dexterous Hands'
  url: https://arxiv.org/abs/2612.03948
  date: '2026-12-02'
  accessed_at: '2026-12-07'
---

## 概述

大规模人体运动数据集为通用人形机器人提供了可扩展的数据来源，但要把人类演示迁移到机器人本体，需要针对运动、灵巧操作和全身人-物交互分别做运动学重定向。现有方法大多只覆盖单一领域，并在速度与物理保真度之间取舍：快速重定向器忽略接触与碰撞几何，而接触感知优化器每秒只能处理几帧。EMR 提出一个统一的运动学重定向框架，在 CPU 上高效求解上述三类任务。为避免昂贵的在线网格碰撞查询，EMR 预计算轻量几何代理以构建紧凑的线性化约束，并通过剪枝维持固定的计算预算。在六个数据集、两种人形机器人和两种灵巧手上的实验表明，EMR 在单 CPU 线程上比接触感知基线快 8-600 倍，将足部穿透帧降低 2.5-9.5 个百分点至零，并在灵巧操作中将穿透门控接触率相比最佳非接触感知基线提升 18-30 个百分点，为机器人策略学习提供更高质量的参考。

## 核心内容

### 问题背景
大规模人体运动数据集是通向通用人形机器人的可扩展路径，但将人类演示迁移到机器人本体需要运动学重定向，且需覆盖运动、灵巧操作与全身人-物交互（HOI）三类任务。现有方法多只针对单一领域，并在速度与物理保真度之间存在取舍：快速重定向器忽略接触与碰撞几何，接触感知优化器则仅以每秒几帧的速度运行。

### 方法
EMR 是一个统一的运动学重定向框架，可在 CPU 上高效求解上述三类任务。其核心思路是避免昂贵的在线网格碰撞查询：预计算轻量几何代理，据此构建紧凑的线性化约束，并对约束进行剪枝以维持固定的计算预算。

### 实验设置
评估覆盖六个数据集、两种人形机器人与两种灵巧手，基线包含接触感知方法与非接触感知方法，运行环境为单 CPU 线程。

### 关键结果
- 相比接触感知基线，EMR 在单 CPU 线程上快 8-600 倍。
- 足部穿透帧降低 2.5-9.5 个百分点，降至零。
- 在灵巧操作中，相比最佳非接触感知基线，穿透门控接触率提升 18-30 个百分点。

### 结论
EMR 以统一框架在 CPU 上高效完成三类重定向任务，在速度与物理保真度上同时优于现有基线，为机器人策略学习提供更高质量的参考。项目页面：https://rcl-robotics.github.io/emr-project/

## Overview

Large-scale human motion datasets offer a scalable path toward general-purpose humanoid robots, but transferring human demonstrations to robot embodiments requires kinematic retargeting for locomotion, dexterous manipulation, and whole-body human-object interaction (HOI). Most existing methods address a single domain and face a trade-off between speed and physical fidelity: fast retargeters ignore contact and collision geometry, whereas contact-aware optimizers run at a few frames per second. We present Efficient and High-Fidelity Motion Retargeting (EMR), a unified kinematic retargeting framework that efficiently solves all three tasks on a CPU. To avoid costly online mesh collision queries, EMR precomputes lightweight geometric proxies to construct compact linearized constraints and prunes them to maintain a fixed computational budget. Across six datasets, two humanoids, and two dexterous hands, EMR runs 8-600x faster than contact-aware baselines on a single CPU thread, cuts foot-penetration frames by 2.5-9.5 percentage points to zero, and, for dexterous manipulation, improves penetration-gated contact rates by 18-30 percentage points over the best contact-agnostic baseline, providing substantially higher-quality references for robot policy learning. Project page: https://rcl-robotics.github.io/emr-project/

## 参考
- https://arxiv.org/abs/2612.03948
