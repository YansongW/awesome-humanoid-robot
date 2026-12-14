---
$id: ent_paper_bohlinger_forget_me_not_long_horizon_vis_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'Forget-Me-Not: Long-horizon Visual Memory for Humanoid Control with Large-Scale Reinforcement Learning'
  zh: 'Forget-Me-Not: Long-horizon Visual Memory for Humanoid Control with Large-Scale Reinforcement Learning'
  ko: 'Forget-Me-Not: Long-horizon Visual Memory for Humanoid Control with Large-Scale Reinforcement Learning'
summary:
  en: Reinforcement Learning enables humanoids to learn agile whole-body skills directly from depth images. However, the real
    world is highly partially observable, so policies must be able to remember observations multiple seconds or even minutes
    ago. We propose Forget-Me-Not, an architecture that keeps a long-horizon visual memory for Reinforcement Learning policies
    in three ways. First, we build on ...
  zh: Forget-Me-Not 是一种面向强化学习策略的长时程视觉记忆架构，由 Nico Bohlinger、Jan Peters 与 Carmelo Sferrazza 提出。它基于 Transformer-XL 构建，按注意力分数而非先进先出管理历史观测编码，并结合里程计网络与辅助预测头来塑造记忆表征。该架构使配备前置深度相机的
    Unitree G1 能够完成需要数秒乃至数分钟记忆的行走、搬运与运动跟踪任务。
  ko: Reinforcement Learning enables humanoids to learn agile whole-body skills directly from depth images. However, the real
    world is highly partially observable, so policies must be able to remember observations multiple seconds or even minutes
    ago. We propose Forget-Me-Not, an architecture that keeps a long-horizon visual memory for Reinforcement Learning policies
    in three ways. First, we build on ...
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
- humanoid_control
- visual_memory
- reinforcement_learning
- transformer_xl
- motion_tracking
- loco_manipulation
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-14'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-14). Bibliographic metadata from arXiv API (2612.12774);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.12774 Forget-Me-Not: Long-horizon Visual Memory for Humanoid Control with Large-Scale Reinforcement Learning'
  url: https://arxiv.org/abs/2612.12774
  date: '2026-12-08'
  accessed_at: '2026-12-14'
---

## 概述

现实世界高度部分可观测，人形机器人策略必须记住数秒甚至数分钟前的观测，而现有基于深度图像的强化学习方法难以做到这一点。Forget-Me-Not 从三个层面构建长时程视觉记忆：以 Transformer-XL 为基础，让策略在历史观测编码构成的上下文上做注意力，并按注意力分数而非先进先出方式管理记忆条目；训练里程计网络估计机器人位姿，用于为每条记忆打标签，并在运动跟踪任务中与参考轨迹结合以减小跟踪漂移；通过辅助头预测高度采样及其他相关特权信息，从而塑造记忆表征。作者将该方法应用于需要长时程记忆的行走、行走-操作与运动跟踪任务，验证了其在 Unitree G1 上的有效性。

## 核心内容

### 问题背景
强化学习已能让双足人形机器人直接从深度图像学习敏捷的全身技能，但真实环境具有强烈的部分可观测性：策略需要回忆数秒甚至数分钟之前的观测才能做出正确决策。现有方法在长时程视觉记忆方面存在不足。

### 方法
Forget-Me-Not 通过三个机制为强化学习策略提供长时程视觉记忆：

- **基于注意力分数的记忆管理**：以 Transformer-XL 为基础，策略在历史观测编码构成的上下文上进行注意力计算；记忆条目的淘汰不采用先进先出（FIFO）规则，而是依据其注意力分数决定。
- **里程计网络**：训练一个里程计网络估计机器人位姿，用该位姿为每条记忆条目打标签；在运动跟踪任务中，位姿估计还会与参考轨迹结合，以减小跟踪漂移。
- **辅助预测头**：使用辅助头预测高度采样以及其他相关的特权信息，用以塑造记忆表征。

### 实验设置
作者将 Forget-Me-Not 应用于三类需要长时程记忆的挑战性任务：行走（locomotion）、行走-操作（loco-manipulation）与运动跟踪（motion-tracking）。实验平台为配备前置深度相机的 Unitree G1 人形机器人。

### 关键结果
- 在踏石任务中，G1 能够向前走过踏石、等待指定时间，然后走回那些已不再可见的踏石；也能搬运一个完全遮挡视野的箱子。
- 在杂乱环境中，G1 能够准确跟随运动轨迹，同时避开身前与身后的障碍物。
- 在长达 10 分钟的参考运动链上，该方法显著减小了水平面内的跟踪漂移。

### 结论
Forget-Me-Not 通过注意力驱动的记忆管理、位姿标签化的记忆条目以及辅助预测头塑造的表征，使人形机器人策略具备长时程视觉记忆能力，并在行走、行走-操作与运动跟踪任务中取得良好表现。

## Overview

Reinforcement Learning enables humanoids to learn agile whole-body skills directly from depth images. However, the real world is highly partially observable, so policies must be able to remember observations multiple seconds or even minutes ago. We propose Forget-Me-Not, an architecture that keeps a long-horizon visual memory for Reinforcement Learning policies in three ways. First, we build on Transformer-XL and let our policy attend over a context of past observation encodings, whose entries are managed not according to first-in-first-out but based on their attention scores. Second, we train an odometer network to estimate the robot's pose, which is used to tag each memory entry, and, in motion-tracking tasks, combined with the reference trajectory to reduce tracking drift. Third, we use auxiliary heads to predict height samples and other relevant privileged information to shape the memory representations. We apply Forget-Me-Not to challenging locomotion, loco-manipulation, and motion-tracking tasks that require long-horizon memory. Forget-Me-Not enables the Unitree G1, with a front-facing depth camera, to walk over stepping stones forward, wait for a specified time, and then walk back over the stones that are no longer visible or carry back a box that fully occludes the view. In a cluttered environment, Forget-Me-Not enables the G1 to follow motion trajectories accurately, while avoiding obstacles in front and behind it, and substantially reducing the tracking drift in the horizontal plane on chains of reference motions of up to 10 minutes.

## 参考
- https://arxiv.org/abs/2612.12774
