---
$id: ent_paper_zhou_virgo_a_visuomotor_generalist_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'VIRGO: A Visuomotor Generalist for Whole-Body Humanoid Interaction'
  zh: 'VIRGO: A Visuomotor Generalist for Whole-Body Humanoid Interaction'
  ko: 'VIRGO: A Visuomotor Generalist for Whole-Body Humanoid Interaction'
summary:
  en: A key open challenge in humanoid robotics is learning a single policy that autonomously performs diverse whole-body
    interactions using onboard perception. Existing motion trackers often lack visual feedback, whereas perceptive policies
    typically specialize in individual task families. Contact-rich robot data remains costly to collect. We introduce VIRGO,
    a visual sim-to-real framework that learns ...
  zh: VIRGO 是一个面向人形机器人全身交互的视觉仿真到现实（sim-to-real）框架，由 Jinxian Zhou、Lin Wu、Xiangyu Huang、Yifan Sun、Siyuan Li、Peiqi Yu、Ziyu Xu、Changliu
    Liu 提出。该方法无需遥操作机器人训练数据，而是先在重定向的 MoCap 轨迹上训练基于状态的强化学习（RL）专家，再通过混合行为克隆（BC）与在线 DAgger 蒸馏为单一参考条件视觉运动扩散策略。策略可跟随 MoCap 或视频提取的参考，并以第一视角视觉反馈闭环维持交互，在留出的物体交互参考上平均轨迹完成比为
    0.828，且同一冻结策略可零样本迁移至 Unitree G1。
  ko: A key open challenge in humanoid robotics is learning a single policy that autonomously performs diverse whole-body
    interactions using onboard perception. Existing motion trackers often lack visual feedback, whereas perceptive policies
    typically specialize in individual task families. Contact-rich robot data remains costly to collect. We introduce VIRGO,
    a visual sim-to-real framework that learns ...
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
- humanoid_robotics
- visuomotor_policy
- sim_to_real
- behavior_cloning
- dagger
- whole_body_interaction
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-11-30'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-11-30). Bibliographic metadata from arXiv API (2611.35328);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2611.35328 VIRGO: A Visuomotor Generalist for Whole-Body Humanoid Interaction'
  url: https://arxiv.org/abs/2611.35328
  date: '2026-11-25'
  accessed_at: '2026-11-30'
---

## 概述

人形机器人领域的一个关键开放难题是：如何用单一策略、仅依靠机载感知自主完成多样化的全身交互。现有运动跟踪器往往缺少视觉反馈，而具备感知能力的策略通常只专精于单一任务族，同时接触丰富的机器人数据采集成本高昂。VIRGO 针对这一矛盾提出视觉 sim-to-real 框架，从人类演示中学习多样交互，完全不需要遥操作机器人训练数据。其做法是先在重定向的 MoCap 轨迹上训练基于状态的 RL 专家，再通过混合 BC 与在线 DAgger 将这些专家蒸馏为一个参考条件视觉运动扩散策略。所得策略能够跟随 MoCap 或视频提取的参考，并利用第一视角视觉反馈在闭环中维持预期交互。实验覆盖移动物体交互、攀爬与坐下三类任务，在留出的物体交互参考上取得 0.828 的平均轨迹完成比，优于所评估的可部署基线；同一冻结策略在不同人类参考与场景变化下零样本迁移至 Unitree G1，无需任务特定微调。

## 核心内容

### 问题背景

人形机器人要自主完成多样化的全身交互，仍面临一个核心挑战：用单一策略、仅依赖机载感知来应对不同任务。现有方法存在明显割裂——运动跟踪类方法通常不使用视觉反馈，而具备感知能力的策略往往只针对某一类任务专门设计。此外，接触丰富的机器人数据采集代价高昂，限制了以机器人数据为中心的训练路线。

### 方法

VIRGO 是一个视觉 sim-to-real 框架，其核心思路是从人类演示中学习多样交互，而不依赖遥操作的机器人训练数据。流程分为两个阶段：

- **基于状态的 RL 专家训练**：在重定向后的 motion-capture（MoCap）轨迹上训练基于状态的强化学习专家。
- **蒸馏为单一视觉运动策略**：通过混合 Behavior Cloning（BC）与在线 DAgger，将上述专家蒸馏为一个参考条件（reference-conditioned）的视觉运动扩散策略。

最终策略能够跟随 MoCap 或由视频提取的参考，并利用第一视角（egocentric）视觉反馈，在闭环中维持预期交互。

### 实验设置

实验覆盖三类全身交互场景：移动物体交互、攀爬与坐下。评估对象包括留出的物体交互参考，并与可部署基线进行比较。迁移实验在 Unitree G1 上进行，考察策略在不同人类参考与场景变化下的零样本表现。

### 关键结果

- 在留出的物体交互参考上，平均轨迹完成比达到 **0.828**，优于所评估的可部署基线。
- 同一冻结策略在不同人类参考与场景变化下**零样本迁移**至 Unitree G1，无需任务特定的微调。

### 结论

VIRGO 表明，结合重定向 MoCap 轨迹上的状态型 RL 专家与混合 BC/在线 DAgger 蒸馏，可以在不采集遥操作机器人数据的前提下，获得一个由视觉闭环驱动、可跟随多种参考的通用全身交互策略，并具备跨场景与跨平台的零样本迁移能力。

## Overview

A key open challenge in humanoid robotics is learning a single policy that autonomously performs diverse whole-body interactions using onboard perception. Existing motion trackers often lack visual feedback, whereas perceptive policies typically specialize in individual task families. Contact-rich robot data remains costly to collect. We introduce VIRGO, a visual sim-to-real framework that learns diverse interactions from human demonstrations without teleoperated robot training data. Our approach trains state-based Reinforcement Learning (RL) experts on retargeted motion-capture (MoCap) trajectories and distills them into one reference-conditioned visuomotor diffusion policy through mixed Behavior Cloning (BC) and online DAgger. The resulting policy follows MoCap or video-derived references, using egocentric visual feedback to maintain the intended interaction in a closed loop. Experiments span moving-object interaction, climbing, and sitting, with a mean trajectory completion ratio of 0.828 on held-out object-interaction references, outperforming the evaluated deployable baselines. The same frozen policy transfers zero-shot to a Unitree G1 across human references and scene variations, without task-specific fine-tuning. Project website: https://virgo-humanoid.github.io/.

## 参考
- https://arxiv.org/abs/2611.35328
