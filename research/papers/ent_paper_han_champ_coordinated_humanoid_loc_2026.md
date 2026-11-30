---
$id: ent_paper_han_champ_coordinated_humanoid_loc_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'CHAMP: Coordinated Humanoid Loco-Manipulation with Whole-Body Motion Priors'
  zh: 'CHAMP: Coordinated Humanoid Loco-Manipulation with Whole-Body Motion Priors'
  ko: 'CHAMP: Coordinated Humanoid Loco-Manipulation with Whole-Body Motion Priors'
summary:
  en: Coordinating locomotion and dexterous manipulation is fundamental to humanoid robots operating in human environments.
    A key challenge is learning motion priors from diverse data and using them effectively for coordinated robot control.
    We present CHAMP, a unified framework for humanoid loco-manipulation that combines whole-body motion pretraining with
    adaptive feature extraction. CHAMP pretrains ...
  zh: CHAMP 是一个面向人形机器人移动操作（loco-manipulation）的统一框架，由 Lijun Han、Muyuan Ma 等作者提出，核心是将全身运动预训练与自适应特征提取相结合。该框架在约 2,298 小时的异构人类与机器人数据上预训练视觉语言模型以预测未来身体与手部运动，并引入
    Coordination-oriented Action Expert (CAE) 将运动先验落地到机器人控制中。实验在 Unitree G1 上取得七项仿真任务 84.8%、七项真实任务 91.4% 的总成功率。
  ko: Coordinating locomotion and dexterous manipulation is fundamental to humanoid robots operating in human environments.
    A key challenge is learning motion priors from diverse data and using them effectively for coordinated robot control.
    We present CHAMP, a unified framework for humanoid loco-manipulation that combines whole-body motion pretraining with
    adaptive feature extraction. CHAMP pretrains ...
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
- whole_body_motion_prior
- vision_language_model
- action_expert
- cross_embodiment_learning
- dexterous_manipulation
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-11-30'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-11-30). Bibliographic metadata from arXiv API (2611.30449);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2611.30449 CHAMP: Coordinated Humanoid Loco-Manipulation with Whole-Body Motion Priors'
  url: https://arxiv.org/abs/2611.30449
  date: '2026-11-23'
  accessed_at: '2026-11-30'
---

## 概述

CHAMP 针对人形机器人在人类环境中协调移动与灵巧操作这一核心难题，提出从多样数据中学习运动先验并将其有效用于协调控制的统一框架。方法上，它先用约 2,298 小时的异构人类与机器人数据预训练视觉语言模型，预测未来的身体与手部运动，并通过共享运动表示实现跨具身的统一全身运动学习，兼容仅有身体标注、仅有手部标注或两者兼有的数据集。为使运动先验真正服务于机器人控制，作者设计了 Coordination-oriented Action Expert (CAE)，在使用目标控制器生成的回放数据上训练，通过稀疏路由自适应地选择、变换并融合预训练模型多层特征，联合生成身体与手部动作。实验显示，CHAMP 在七项仿真任务上总成功率达 84.8%，在 Unitree G1 上的七项真实任务达 91.4%，均优于所评估的基线；在长时序的 popcorn-serving 任务上成功率为 70.0%，而表现最好的基线仅为 40.0%。

## 核心内容

### 问题背景
人形机器人要在人类环境中工作，必须协调移动与灵巧操作。其关键挑战在于：如何从多样化的数据中学习运动先验，并将这些先验有效地用于协调的机器人控制。

### 方法
CHAMP 是一个统一的全身移动操作框架，由两部分核心设计构成：

- **全身运动预训练**：以约 2,298 小时的异构人类与机器人数据预训练一个视觉语言模型，任务是预测未来的身体与手部运动。框架采用共享运动表示，使得来自仅有身体标注、仅有手部标注或两者兼有标注的数据集能够进行跨具身的统一全身运动学习。
- **Coordination-oriented Action Expert (CAE)**：为把运动先验落地到机器人控制，作者引入 CAE，并在使用目标控制器生成的回放数据上对其进行训练。CAE 通过稀疏路由自适应地选择、变换并融合预训练模型多个层次的特征，从而联合生成身体动作与手部动作。

### 实验设置
实验覆盖仿真与真实两类场景：仿真侧包含七项任务；真实侧在 Unitree G1 上开展七项任务。评估指标为总成功率，并与所评估的基线进行对比。

### 关键结果
- 七项仿真任务总成功率：84.8%。
- Unitree G1 上七项真实任务总成功率：91.4%。
- 两种设置下均优于所评估的基线。
- 长时序 popcorn-serving 任务成功率为 70.0%，表现最好的基线为 40.0%。

### 结论
CHAMP 通过全身运动预训练与自适应特征提取的结合，验证了从异构人类与机器人数据中学习运动先验并用于协调人形机器人移动操作的可行性，在仿真与真实任务上均取得优于基线的成功率。

## Overview

Coordinating locomotion and dexterous manipulation is fundamental to humanoid robots operating in human environments. A key challenge is learning motion priors from diverse data and using them effectively for coordinated robot control. We present CHAMP, a unified framework for humanoid loco-manipulation that combines whole-body motion pretraining with adaptive feature extraction. CHAMP pretrains a vision-language model to predict future body and hand motion from approximately 2,298 hours of heterogeneous human and robot data. A shared motion representation enables unified whole-body motion learning across embodiments from datasets with body annotations, hand annotations, or both. To ground these motion priors in robot control, we introduce a Coordination-oriented Action Expert (CAE) and train it on replay data generated using the target controller. Through sparse routing, CAE adaptively selects, transforms, and fuses features from multiple layers of the pretrained model to jointly generate body and hand actions. In experiments, CHAMP achieves overall success rates of 84.8% on seven simulated tasks and 91.4% on seven real-world tasks with a Unitree G1, outperforming the evaluated baselines in both settings. In particular, CHAMP achieves 70.0% success on the long-horizon popcorn-serving task, compared with 40.0% for the best-performing baseline.

## 参考
- https://arxiv.org/abs/2611.30449
