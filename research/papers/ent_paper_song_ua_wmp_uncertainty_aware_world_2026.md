---
$id: ent_paper_song_ua_wmp_uncertainty_aware_world_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'UA-WMP: Uncertainty-Aware World Models toward Robust Perceptive Legged Locomotion over Challenging Terrains'
  zh: 'UA-WMP: Uncertainty-Aware World Models toward Robust Perceptive Legged Locomotion over Challenging Terrains'
  ko: 'UA-WMP: Uncertainty-Aware World Models toward Robust Perceptive Legged Locomotion over Challenging Terrains'
summary:
  en: Legged robots require accurate perception of both their internal states and surrounding environments to traverse challenging
    terrains. Recent end-to-end perceptive locomotion approaches leverage world models to encode high-dimensional visual observations
    into compact latent representations. However, these latent representations are incorporated into the policy input without
    an explicit estimate ...
  zh: UA-WMP（Uncertainty-Aware World Model-based Perception）由 Jimin Song、Yongsik Jin 与 Sang Jun Lee 提出，是一种面向足式机器人感知运动的世界模型方法，旨在把感知可靠性显式纳入世界模型表征与时间聚合。该方法将空间深度不确定性表征与后验—先验潜变量分歧注入策略特征，并按置信度加权聚合历史循环状态，同时用估计的不确定性计算风险分数并转化为随速度变化的惩罚项。四足机器人仿真实验显示其在多种地形上性能提升，在
    Tilt 与 Crawl 地形上速度跟踪误差显著降低。
  ko: Legged robots require accurate perception of both their internal states and surrounding environments to traverse challenging
    terrains. Recent end-to-end perceptive locomotion approaches leverage world models to encode high-dimensional visual observations
    into compact latent representations. However, these latent representations are incorporated into the policy input without
    an explicit estimate ...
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
- uncertainty_aware_world_model
- perceptive_locomotion
- legged_robotics
- depth_uncertainty
- temporal_aggregation
- gaussian_splatting
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-07'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-07). Bibliographic metadata from arXiv API (2612.04822);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.04822 UA-WMP: Uncertainty-Aware World Models toward Robust Perceptive Legged Locomotion over Challenging
    Terrains'
  url: https://arxiv.org/abs/2612.04822
  date: '2026-12-03'
  accessed_at: '2026-12-07'
---

## 概述

足式机器人要穿越复杂地形，需要同时准确感知自身状态与周围环境。近年来的端到端感知运动方法借助世界模型把高维视觉观测压缩为紧凑的潜表征，但这些潜表征通常直接进入策略输入，缺少对感知可靠性的显式估计，在深度观测模糊或时间上不一致时可能拖累运动表现。为此，作者提出 UA-WMP，把感知可靠性融入世界模型的表征与时间聚合过程：一方面将空间深度不确定性表征和后验—先验潜变量分歧加入策略特征，另一方面以置信度相关的方式对历史循环状态加权聚合，以削弱不可靠时间信息的影响。作者还利用估计的不确定性计算风险分数，并将其作为随速度变化的惩罚项纳入策略优化。四足机器人仿真实验表明该方法在多种地形上性能提升，在 Tilt 与 Crawl 地形上速度跟踪误差下降尤为明显；在基于 3D Gaussian Splatting 重建的真实场景仿真中，其平均运动性能也优于当前最优基线。

## 核心内容

### 问题背景

足式机器人穿越挑战性地形依赖对内部状态与外部环境的准确感知。近期端到端感知运动方法使用世界模型将高维视觉观测编码为紧凑潜表征，但这些潜表征被直接送入策略输入，没有对感知可靠性做显式估计。当深度观测存在歧义或时间上不一致时，运动性能可能因此下降。

### 方法

作者提出 UA-WMP（Uncertainty-Aware World Model-based Perception），将感知可靠性引入世界模型的表征与时间聚合环节，主要包括三部分：

- **不确定性表征注入策略特征**：将空间深度不确定性表征与后验—先验潜变量分歧（posterior–prior latent disagreement）加入策略特征，使策略能够感知当前感知结果的可靠程度。
- **置信度相关的时间聚合**：对历史循环状态采用依赖置信度的加权方式进行聚合，降低不可靠时间信息的影响。
- **不确定性驱动的风险惩罚**：利用估计的不确定性计算风险分数，并将其作为随速度变化的惩罚项纳入策略优化。

### 实验设置

实验在仿真环境中进行，采用四足机器人，覆盖多种地形。此外，作者使用 3D Gaussian Splatting 从真实场景重建仿真环境，用于进一步评估。

### 关键结果

- 在多种地形上性能均有提升，其中在挑战性的 Tilt 与 Crawl 地形上速度跟踪误差下降尤为明显。
- 在基于 3D Gaussian Splatting 重建的真实场景仿真中，平均运动性能高于当前最优基线。
- 对估计不确定性、深度预测误差与速度跟踪误差之间关系的进一步分析表明，该不确定性估计反映了与运动性能相关的感知可靠性。

### 结论

将感知可靠性显式建模并融入世界模型表征、时间聚合与策略优化，有助于提升足式机器人在挑战性地形上的感知运动鲁棒性；估计的不确定性可作为与运动表现相关的感知可靠性信号。

## Overview

Legged robots require accurate perception of both their internal states and surrounding environments to traverse challenging terrains. Recent end-to-end perceptive locomotion approaches leverage world models to encode high-dimensional visual observations into compact latent representations. However, these latent representations are incorporated into the policy input without an explicit estimate of perceptual reliability, which may degrade locomotion performance under ambiguous or temporally inconsistent depth observations. In this work, we propose Uncertainty-Aware World Model-based Perception (UA-WMP), which incorporates perceptual reliability into world-model representation and temporal aggregation. A spatial depth uncertainty representation and posterior--prior latent disagreement are incorporated into the policy features, while historical recurrent states are aggregated through confidence-dependent weighting to reduce the influence of unreliable temporal information. We further use the estimated uncertainty to compute a risk score, which is incorporated into a speed-dependent penalty during policy optimization. Simulation experiments with a quadrupedal robot show improved performance across diverse terrains, with particularly large reductions in velocity tracking error on the challenging Tilt and Crawl terrains. Evaluation in simulation environments reconstructed from real-world scenes using 3D Gaussian Splatting further shows higher average locomotion performance than the state-of-the-art baseline. Further analysis of the relationships among estimated uncertainty, depth prediction error, and velocity tracking error indicates that the uncertainty estimate reflects perceptual reliability relevant to locomotion performance.

## 参考
- https://arxiv.org/abs/2612.04822
