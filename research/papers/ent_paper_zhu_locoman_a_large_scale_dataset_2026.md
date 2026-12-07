---
$id: ent_paper_zhu_locoman_a_large_scale_dataset_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'LocoMan: A Large-Scale Dataset and Benchmark for Whole-Body Humanoid Loco-Manipulation'
  zh: 'LocoMan: A Large-Scale Dataset and Benchmark for Whole-Body Humanoid Loco-Manipulation'
  ko: 'LocoMan: A Large-Scale Dataset and Benchmark for Whole-Body Humanoid Loco-Manipulation'
summary:
  en: Whole-body humanoid loco-manipulation is crucial and challenging for general-purpose embodied intelligence, requiring
    the integration of locomotion, dexterous manipulation, and adaptive posture control. However, existing datasets and benchmarks
    offer limited coverage of these coordinated behaviors or narrow task suites, hindering systematic assessment of humanoid
    capabilities. We introduce ...
  zh: LocoMan 是一个面向全身人形机器人移动操作（loco-manipulation）的大规模数据集与基准，由 Tengjie Zhu、Guanzhu Ren 等人构建。它涵盖六大能力类别下的 121 个任务，通过沉浸式全身遥操作采集了
    14,510 条人类演示轨迹，涉及 301 个物体、总时长 42.37 小时。该工作还设计了四类下游评测任务，并在代表性策略上揭示了全身协调、长时程执行与策略-控制器兼容性方面的持续挑战。
  ko: Whole-body humanoid loco-manipulation is crucial and challenging for general-purpose embodied intelligence, requiring
    the integration of locomotion, dexterous manipulation, and adaptive posture control. However, existing datasets and benchmarks
    offer limited coverage of these coordinated behaviors or narrow task suites, hindering systematic assessment of humanoid
    capabilities. We introduce ...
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
- whole_body_control
- teleoperation_dataset
- sim_to_real_transfer
- benchmark
- gaussian_splatting
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-07'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-07). Bibliographic metadata from arXiv API (2612.01678);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.01678 LocoMan: A Large-Scale Dataset and Benchmark for Whole-Body Humanoid Loco-Manipulation'
  url: https://arxiv.org/abs/2612.01678
  date: '2026-12-01'
  accessed_at: '2026-12-07'
---

## 概述

LocoMan 针对现有数据集与基准在全身协调行为覆盖不足、任务套件狭窄的问题，提出了一个强调下肢主动参与、协调操作与长时程执行的大规模资源。数据通过沉浸式全身遥操作采集，包含 121 个任务、14,510 条演示轨迹、301 个物体与 42.37 小时运动数据，并借助 384 个 3D Gaussian Splatting 场景的混合渲染与域随机化扩充视觉观测多样性。基准部分系统设计了四类下游评测：人形策略能力评估、高低层策略集成、sim-to-real 迁移与未见任务泛化。对代表性策略的广泛评测显示，全身协调、长时程执行与策略-控制器兼容性仍是持续存在的难点；真实世界评测在对应仿真与物理任务上实现了零样本 sim-to-real 迁移，并在涉及新物体与新目标组合的未见任务上取得了一定成功率。

## 核心内容

### 问题背景
全身人形机器人移动操作需要整合移动、灵巧操作与自适应姿态控制，是通用具身智能的关键且困难的能力。现有数据集与基准对这些协调行为覆盖有限，或任务套件过于狭窄，难以系统评估人形机器人能力。

### 数据集构建
- 任务规模：共 121 个任务，分属六大能力类别，强调下肢主动参与、协调操作与长时程执行。
- 数据采集：采用沉浸式全身遥操作，收集 14,510 条人类演示轨迹，涉及 301 个物体，总运动时长 42.37 小时。
- 视觉丰富性：通过跨 384 个 3D Gaussian Splatting 场景的混合渲染与域随机化，扩充多样化视觉观测。

### 基准设计
系统设计并评测四类下游任务：
- 人形策略能力评估
- 高层与低层策略集成
- sim-to-real 迁移
- 未见任务泛化

### 关键结果
- 对代表性策略的广泛评测表明，全身协调、长时程执行以及策略与控制器之间的兼容性仍存在持续挑战。
- 在对应的仿真与物理任务上进行真实世界评测，展示了零样本 sim-to-real 迁移。
- 所评测策略在涉及新物体与新目标组合的未见任务上取得了有限（modest）的成功。

### 结论
LocoMan 为学习全身技能、系统评估人形机器人能力与泛化性提供了统一的数据集与基准资源。

## Overview

Whole-body humanoid loco-manipulation is crucial and challenging for general-purpose embodied intelligence, requiring the integration of locomotion, dexterous manipulation, and adaptive posture control. However, existing datasets and benchmarks offer limited coverage of these coordinated behaviors or narrow task suites, hindering systematic assessment of humanoid capabilities. We introduce LocoMan, a large-scale dataset and benchmark comprising 121 tasks across six capability categories, emphasizing active lower-body engagement, coordinated manipulation, and long-horizon execution. With immersive whole-body teleoperation, we collect 14,510 human demonstration trajectories involving 301 objects and totaling 42.37 hours of motion. LocoMan is further enriched with diverse visual observations through hybrid rendering across 384 3D Gaussian Splatting scenes and domain randomization. We systematically design and benchmark four downstream evaluation tasks: humanoid policy capability assessment, high- and low-level policy integration, sim-to-real transfer, and unseen-task generalization. Extensive evaluation on representative policies reveals persistent challenges for whole-body coordination, long-horizon execution, and policy-controller compatibility. Real-world evaluation on established corresponding simulated and physical tasks demonstrates zero-shot sim-to-real transfer. The evaluated policies also achieve modest success on unseen tasks involving novel objects and goal combinations. Our benchmark and dataset provide a unified resource for learning whole-body skills and systematically assessing humanoid capabilities and generalization.

## 参考
- https://arxiv.org/abs/2612.01678
