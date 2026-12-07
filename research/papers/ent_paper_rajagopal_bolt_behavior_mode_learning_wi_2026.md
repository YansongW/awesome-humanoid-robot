---
$id: ent_paper_rajagopal_bolt_behavior_mode_learning_wi_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'BOLT: Behavior Mode Learning Without Retraining Controllers for Heterogeneous Robots in Highly Unstructured Environments'
  zh: 'BOLT: Behavior Mode Learning Without Retraining Controllers for Heterogeneous Robots in Highly Unstructured Environments'
  ko: 'BOLT: Behavior Mode Learning Without Retraining Controllers for Heterogeneous Robots in Highly Unstructured Environments'
summary:
  en: A typical approach to robot locomotion in highly unstructured environments is to retrain (or finetune) them for every
    scenario. Retraining, however, is not always possible or even successful. This is because even though retraining manages
    to bridge the sim2real gap which helps address robustness and perception-related issues, it does not enable a robot to
    execute entire behavior modes that it did ...
  zh: BOLT 是一种无需重新训练原始控制器、即可让异构机器人学习多种行为模式的方法，由 Vignesh Rajagopal 与 Rohan Chandra 提出。其核心思路是将环境信息（RGB-D 与关节数据）和机器人自身物理能力编码为
    context tokens，并通过 transformer 的 cross-attention 机制与 behavior mode tokens 匹配。该方法的创新点在于 behavior mode tokens 还编码了各行为模式未来的
    rollout 效果，包括机器人运动时的步态与轨迹。
  ko: A typical approach to robot locomotion in highly unstructured environments is to retrain (or finetune) them for every
    scenario. Retraining, however, is not always possible or even successful. This is because even though retraining manages
    to bridge the sim2real gap which helps address robustness and perception-related issues, it does not enable a robot to
    execute entire behavior modes that it did ...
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
- behavior_mode_learning
- heterogeneous_robots
- cross_attention
- humanoid_locomotion
- quadruped_robots
- unstructured_environments
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-07'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-07). Bibliographic metadata from arXiv API (2612.03153);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.03153 BOLT: Behavior Mode Learning Without Retraining Controllers for Heterogeneous Robots in Highly
    Unstructured Environments'
  url: https://arxiv.org/abs/2612.03153
  date: '2026-12-02'
  accessed_at: '2026-12-07'
---

## 概述

在高度非结构化环境中，常见做法是针对每个场景重新训练或微调机器人运动策略，但重训练并不总能实现或成功，且无法让机器人执行训练中未见过的完整行为模式。BOLT 的目标是让异构机器人无需重训练原始控制器即可学习多样化的行为模式分布。方法上，它将机器人环境（通过 RGB-D 与关节数据）及其物理能力编码为 context tokens，再借助 transformer 的 cross-attention 与 behavior mode tokens 进行匹配；behavior mode tokens 不仅做编码，还刻画每种行为模式未来的 rollout 效果，包括机器人移动过程中的步态与轨迹。作者在具有挑战性的障碍赛道上与现有导航与运动基线对比，发现这些基线除非搭载其行为分布模型，否则即使经过微调也无法通过该赛道。该方法与具体本体无关，在四足与 humanoid 机器人上均有效。

## 核心内容

### 问题背景
在高度非结构化环境中，机器人运动的典型做法是针对每个场景重新训练或微调策略。然而重训练并非总是可行或成功：它虽能缩小 sim2real 差距、改善鲁棒性与感知相关问题，却无法让机器人执行重训练期间未见过的完整行为模式。例如，一个 walking humanoid 机器人只会在 walking 策略的广泛分布上被重训练，而不会针对 crouching、crawling、sidestepping 进行重训练，因此即便高度重训练的 walking humanoid 策略仍无法越过类似 overhang 的障碍。

### 方法
- 将机器人环境信息（通过 RGB-D 与关节数据）以及其物理能力编码为 context tokens。
- 将 context tokens 与可用的行为模式（以 behavior mode tokens 表示）通过 transformer 的 cross-attention 机制进行匹配。
- 算法的新颖之处在于：behavior mode tokens 编码了每种行为模式未来的 rollout 效果，即除编码外还考虑机器人移动时的步态与轨迹。

### 实验设置
作者在具有挑战性的障碍赛道上，将本方法与当前先进的导航与运动基线进行对比。

### 关键结果
- 所有基线在该赛道上均无法成功，除非搭载其行为分布模型部署，即使这些基线经过微调也是如此。
- 该方法与具体本体无关（embodiment-agnostic），在四足机器人与 humanoid 机器人上均有效。

### 结论
BOLT 使异构机器人无需重训练原始控制器即可学习多样化的行为模式分布，并在四足与 humanoid 平台上验证了有效性。项目页面与代码见 https://autonavbot.github.io/BOLT/。

## Overview

A typical approach to robot locomotion in highly unstructured environments is to retrain (or finetune) them for every scenario. Retraining, however, is not always possible or even successful. This is because even though retraining manages to bridge the sim2real gap which helps address robustness and perception-related issues, it does not enable a robot to execute entire behavior modes that it did not see during retraining. For example, a walking humanoid robot would only be retrained across a vast distribution of the walking policy it would not be retrained on crouching, crawling, and sidestepping. Therefore, a highly retrained walking humanoid policy would still fail to clear, say, an overhang. Our goal in this paper is to enable heterogeneous robots to learn a diverse distribution of behavior modes without having to retrain the original controller. The key technical idea in our approach is to encode tokens for the robot's environment (via RGB-D and joint data) as well as its physical capabilities, which we call context tokens, and then match these tokens against the available behavior modes (as behavior mode tokens) using a transformer's cross-attention mechanism. The novelty of our algorithm is that the behavior mode tokens encode the future rollout effects of each behavior mode that is, in addition to encoding, it also takes into account the gait and trajectory of the robot as it moves. We compared our approach to state-of-the-art navigation and locomotion baselines in a challenging obstacle course to show that none of the baselines are able to succeed in that course unless they are deployed with our behavior distribution model, even when those baselines are fine-tuned. Furthermore, our approach is embodiment-agnostic: we show that our approach works with quadruped as well as humanoid robots. Project page and code are available at https://autonavbot.github.io/BOLT/

## 参考
- https://arxiv.org/abs/2612.03153
