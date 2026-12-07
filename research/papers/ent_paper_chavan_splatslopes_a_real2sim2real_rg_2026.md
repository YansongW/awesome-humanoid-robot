---
$id: ent_paper_chavan_splatslopes_a_real2sim2real_rg_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'SplatSlopes: A Real2Sim2Real RGB-D Test-Time Training Framework for Humanoid Locomotion on Challenging Terrain'
  zh: 'SplatSlopes: A Real2Sim2Real RGB-D Test-Time Training Framework for Humanoid Locomotion on Challenging Terrain'
  ko: 'SplatSlopes: A Real2Sim2Real RGB-D Test-Time Training Framework for Humanoid Locomotion on Challenging Terrain'
summary:
  en: We aim to enable humanoid robot locomotion policies trained in simulation to generalize to unseen, real-world environments
    by overcoming domain shift, also known as closing the sim2real gap. A growing area of research focuses on doing so through
    test-time training via Real2Sim2Real environment generation. This paradigm is relatively unexplored for photorealistic
    RGB-based test-time training of RL ...
  zh: 该论文提出 SplatSlopes，一个基于 3D Gaussian Splatting 的 Real2Sim2Real 测试时训练框架，用于让仿真中训练的人形机器人行走策略泛化到未见过的真实环境。作者为 Aneesh Chavan、Claudia
    Castagna 与 Rohan Chandra。核心贡献在于利用 3D Gaussian Splatting 生成新视角以支持基于 RGB 的测试时训练并推断地形属性，微调后策略在多种策略、本体与环境上平均成功率提升 23 个百分点，并可泛化到最高
    \(2.0\,\mathrm{m\,s^{-1}}\) 的分布外速度。
  ko: We aim to enable humanoid robot locomotion policies trained in simulation to generalize to unseen, real-world environments
    by overcoming domain shift, also known as closing the sim2real gap. A growing area of research focuses on doing so through
    test-time training via Real2Sim2Real environment generation. This paradigm is relatively unexplored for photorealistic
    RGB-based test-time training of RL ...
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
- humanoid_locomotion
- sim2real
- test_time_training
- 3d_gaussian_splatting
- rgb_based_learning
- terrain_adaptation
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-07'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-07). Bibliographic metadata from arXiv API (2612.03074);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.03074 SplatSlopes: A Real2Sim2Real RGB-D Test-Time Training Framework for Humanoid Locomotion on Challenging
    Terrain'
  url: https://arxiv.org/abs/2612.03074
  date: '2026-12-02'
  accessed_at: '2026-12-07'
- id: src_002
  type: website
  title: Project page
  url: https://aneeshc12.github.io/SplatSlopes/
  accessed_at: '2026-12-07'
---

## 概述

该工作聚焦于缩小人形机器人行走策略的 sim2real 差距，探索通过 Real2Sim2Real 环境生成进行测试时训练这一范式，并指出该方向在基于真实感 RGB 的强化学习行走策略测试时训练中仍较少被研究。现有面向人形机器人行走的 Real2Sim2Real 框架多局限于深度与本体感知信息，或未能充分利用 RGB 信息。作者提出 SplatSlopes，利用 3D Gaussian Splatting 有效生成新视角以支撑 RGB 测试时训练，并可由其推断地形属性。为检验框架极限，作者在几何与地形类型各异的挑战性户外地形上微调并评估当前先进的人形机器人行走策略。结果表明微调带来更稳健的行走能力、对特定场景的适应且不发生灾难性遗忘，并提升了对分布外速度的泛化能力，微调后的策略还在人形机器人平台上完成了验证与部署。

## 核心内容

### 问题背景

在仿真中训练的人形机器人行走策略面临域偏移问题，即 sim2real 差距，难以泛化到未见过的真实环境。通过 Real2Sim2Real 环境生成进行测试时训练是缩小该差距的一条路径，但这一范式在基于真实感 RGB 的强化学习行走策略测试时训练中尚属探索不足。现有人形机器人行走的 Real2Sim2Real 框架大多仅使用深度与本体感知信息，或未充分发挥 RGB 信息的作用。

### 方法

作者提出 SplatSlopes 框架，核心是利用 3D Gaussian Splatting 生成新视角，从而支持基于 RGB 的测试时训练，并可由其推断地形属性。该框架属于 Real2Sim2Real 流程，用于在测试阶段对已有行走策略进行微调。

### 实验设置

为测试框架的能力边界，作者在具有不同几何形状与地形类型的挑战性户外地形上，对当前先进的人形机器人行走策略进行微调与评估。评估覆盖多种策略、多种机器人本体与多种环境。

### 关键结果

- 在 SplatSlopes 生成的环境中微调后，行走更稳健；
- 策略能够适应特定场景，且不发生灾难性遗忘；
- 对分布外速度的泛化能力提升，速度最高达 \(2.0\,\mathrm{m\,s^{-1}}\)；
- 在多种策略、本体与环境上，成功率平均提升 23 个百分点；
- 微调后的策略在人形机器人平台上完成验证与部署。

### 结论

结果表明 3D Gaussian Splatting 可有效用于生成新视角以支撑 RGB 测试时训练并推断地形属性，SplatSlopes 能够提升人形机器人行走策略在挑战性户外地形上的鲁棒性与泛化能力，并具备向真实人形平台迁移的可行性。

## Overview

We aim to enable humanoid robot locomotion policies trained in simulation to generalize to unseen, real-world environments by overcoming domain shift, also known as closing the sim2real gap. A growing area of research focuses on doing so through test-time training via Real2Sim2Real environment generation. This paradigm is relatively unexplored for photorealistic RGB-based test-time training of RL locomotion policies. Most state-of-the-art Real2Sim2Real frameworks for humanoid locomotion are either limited to depth and proprioception or do not use RGB information to its full potential. In this paper, we demonstrate that 3D Gaussian Splatting can be utilized effectively to generate novel views for RGB-based test-time training and can inform terrain properties. To test the limits of our framework, we finetune and evaluate state-of-the-art humanoid locomotion policies in challenging outdoor terrain with varying geometry and terrain type. Finetuning in our environments leads to more robust locomotion, adaptation to specific scenes without catastrophic forgetting, higher generalization to out of distribution velocities up to $2.0\,\mathrm{m\,s^{-1}}$ and a 23 percentage point increase in success rate on average across a variety of policies, embodiments and environments. Finetuned policies are validated and deployed on a humanoid platform.

## 参考
- https://arxiv.org/abs/2612.03074
- https://aneeshc12.github.io/SplatSlopes/
