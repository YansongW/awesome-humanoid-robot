---
$id: ent_paper_ma_ppato_whole_body_trajectory_op_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'PPATO: Whole-Body Trajectory Optimization with a Tracking-Policy Prior for Humanoid-Object Interaction'
  zh: 'PPATO: Whole-Body Trajectory Optimization with a Tracking-Policy Prior for Humanoid-Object Interaction'
  ko: 'PPATO: Whole-Body Trajectory Optimization with a Tracking-Policy Prior for Humanoid-Object Interaction'
summary:
  en: Physics-based retargeting of human motions provides dynamically feasible trajectories as high quality training data
    for general robot control, but retargeting whole-body motions that involve human-object interaction is difficult. Trajectory
    optimization, the main approach to this problem, has so far worked mostly on hand-only manipulation clips or full-body
    motions without objects. We present ...
  zh: PPATO（Policy-Prior-Anchored Trajectory Optimization）由 Wenxuan Ma、Jens Beißwenger、Anna Manasyan、Georg Martius 与 Wieland
    Brendel 提出，用于解决涉及人-物交互的全身运动重定向难题。该方法在轨迹优化循环中引入一个通用的运动跟踪策略作为先验，缩小有效搜索空间，使求解器能专注于处理物体而非维持平衡与调整姿态。在 OMOMO 上重定向成功率达 87.2%，物体跟踪误差降至最强基线的一半，且每轮迭代所需样本数减半、速度提升
    1.4 倍。
  ko: Physics-based retargeting of human motions provides dynamically feasible trajectories as high quality training data
    for general robot control, but retargeting whole-body motions that involve human-object interaction is difficult. Trajectory
    optimization, the main approach to this problem, has so far worked mostly on hand-only manipulation clips or full-body
    motions without objects. We present ...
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
- trajectory_optimization
- humanoid_loco_manipulation
- human_object_interaction
- policy_prior
- whole_body_control
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-28'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-28). Bibliographic metadata from arXiv API (2612.41247);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.41247 PPATO: Whole-Body Trajectory Optimization with a Tracking-Policy Prior for Humanoid-Object Interaction'
  url: https://arxiv.org/abs/2612.41247
  date: '2026-12-24'
  accessed_at: '2026-12-28'
---

## 概述

基于物理的人体运动重定向可为通用机器人控制提供动力学可行的训练数据，但涉及人-物交互的全身运动重定向一直较为困难，现有轨迹优化方法多局限于仅手部操作片段或不含物体的全身运动。作者提出 PPATO，将通用运动跟踪策略引入优化循环，作为全身优化的强先验以收缩有效搜索空间，让求解器把更多精力放在物体处理上，而非平衡维持与身体姿态细化。在 OMOMO 基准上，PPATO 重定向运动取得 87.2% 的成功率，物体跟踪误差为最强基线的一半，同时因每轮迭代仅需一半样本而快 1.4 倍。利用这些更高质量的重定向运动，作者训练了一个多片段搬箱策略，在仿真中达到 89.1% 的成功率，表明 PPATO 可作为物理一致的全身交互数据的可扩展来源。

## 核心内容

### 问题背景
基于物理的人体运动重定向能够生成动力学可行的轨迹，为通用机器人控制提供高质量训练数据。然而，涉及人-物交互的全身运动重定向仍具挑战性：作为该问题主要手段的轨迹优化，此前大多只处理仅手部操作片段，或不含物体的全身运动。

### 方法
作者提出 Policy-Prior-Anchored Trajectory Optimization（PPATO），将通用运动跟踪策略（locomotion-tracking policy）引入优化循环。这一看似简单的补充为全身优化提供了强先验，缩小了有效搜索空间，使求解器能够更多关注物体处理，而非维持平衡与细化身体姿态。

### 实验设置与关键结果
- 在 OMOMO 上，PPATO 重定向运动取得 87.2% 的成功率。
- 物体跟踪误差降至最强基线的一半。
- 由于每轮迭代仅需一半样本，运行速度快 1.4 倍。
- 使用这些更高质量的重定向运动，作者训练了一个多片段搬箱（box-carrying）策略，在仿真中达到 89.1% 的成功率。

### 结论
上述结果表明，PPATO 可作为物理一致的全身交互数据的可扩展来源，是迈向通用人形机器人移动操作（loco-manipulation）策略的关键一步。

## Overview

Physics-based retargeting of human motions provides dynamically feasible trajectories as high quality training data for general robot control, but retargeting whole-body motions that involve human-object interaction is difficult. Trajectory optimization, the main approach to this problem, has so far worked mostly on hand-only manipulation clips or full-body motions without objects. We present Policy-Prior-Anchored Trajectory Optimization (PPATO), which extends this success to whole-body manipulation by introducing a general locomotion-tracking policy into the optimization loop. This surprisingly simple addition provides a strong prior for whole-body optimization that shrinks the effective search space. It allows the solver to concentrate more on handling the objects rather than keeping balance and refining body posture. With PPATO, the retargeted motions achieve an 87.2% success rate on OMOMO and halves the object tracking error of the strongest baseline. It is also 1.4x faster because it needs only half as many samples per iteration. Using these higher-quality retargeted motions, we train a multi-clip box-carrying policy that achieves an 89.1% success rate in simulation. Together, these results establish PPATO as a scalable source of physically consistent whole-body interaction data, a key step towards general-purpose humanoid loco-manipulation policies.

## 参考
- https://arxiv.org/abs/2612.41247
