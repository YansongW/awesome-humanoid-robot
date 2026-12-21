---
$id: ent_paper_guan_0_from_human_interaction_and_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: '$Σ_0$: From Human Interaction and Motion to Humanoid Loco-Manipulation'
  zh: '$Σ_0$: From Human Interaction and Motion to Humanoid Loco-Manipulation'
  ko: '$Σ_0$: From Human Interaction and Motion to Humanoid Loco-Manipulation'
summary:
  en: 'Humanoid loco-manipulation requires a robot to preserve a hand-object interaction while adapting its whole-body motion
    across varying initial states. Collecting synchronized whole-body teleoperation demonstrations is costly, yet egocentric
    videos offer scalable supervision at different action granularities: fine-grained wrist and fingertip trajectories capture
    object interaction, whereas sparse ...'
  zh: $Σ_0$ 是一个面向人形机器人全身移动操作（loco-manipulation）的视觉-语言-动作框架，由 Zerong Guan、Xuhua Song、Duo Liu、Erxin Guo、Jiaxu Kang、Feifan Wen、Shuo
    Yang、Weili Guan 提出。它利用第一人称视频中不同粒度的监督信号，分别学习手部交互先验与全身协调先验，并在机器人监督后训练阶段通过本体感知条件化的串行交叉注意力将两者耦合，直接预测机器人原生身体与手部动作。在六个 SIMPLE
    任务上，$Σ_0$ 达到 92.8% 成功率，比最强基线高 8.1 个百分点。
  ko: 'Humanoid loco-manipulation requires a robot to preserve a hand-object interaction while adapting its whole-body motion
    across varying initial states. Collecting synchronized whole-body teleoperation demonstrations is costly, yet egocentric
    videos offer scalable supervision at different action granularities: fine-grained wrist and fingertip trajectories capture
    object interaction, whereas sparse ...'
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
- vision_language_action
- human_prior_pretraining
- cross_attention
- data_efficient_control
- egocentric_video
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-21'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-21). Bibliographic metadata from arXiv API (2612.23701);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.23701 $Σ_0$: From Human Interaction and Motion to Humanoid Loco-Manipulation'
  url: https://arxiv.org/abs/2612.23701
  date: '2026-12-15'
  accessed_at: '2026-12-21'
---

## 概述

人形机器人执行移动操作时，需要在不同初始状态下保持手-物交互并调整全身运动，而同步的全身遥操作示范采集成本高昂。第一人称视频提供了可扩展的监督来源，但存在监督与执行的不对称性：细粒度的手腕与指尖轨迹刻画物体交互，稀疏的骨骼运动描述全身协调。$Σ_0$ 据此将两类先验分开学习——通过手部动作预测获得交互先验，通过联合重建观测骨骼运动并预测其未来演化获得协调先验。在机器人监督后训练中，策略以本体感知为条件，通过串行交叉注意力整合两类先验，直接输出机器人原生身体与手部动作，无需对预训练的人类轨迹做重定向。实验显示，在六个 SIMPLE 任务上成功率为 92.8%，领先最强基线 8.1 个百分点；在匹配的 UnifoLM 机器人后训练下，每任务仅用 10 条示范即达 83.3%，而未使用人类先验预训练的变体用 100 条示范为 75.0%。

## 核心内容

### 问题背景
人形机器人移动操作要求机器人在保持手-物交互的同时，随不同初始状态调整全身运动。采集同步的全身遥操作示范代价高昂，而第一人称视频能以不同动作粒度提供可扩展监督：细粒度的手腕与指尖轨迹反映物体交互，稀疏骨骼运动则描述全身协调。这种监督与执行之间的不对称性，促使将两类先验分开学习，并在机器人控制阶段加以耦合。

### 方法
- **交互先验**：通过手部动作预测学习。
- **协调先验**：通过联合重建观测到的骨骼运动并预测其未来演化学习。
- **机器人监督后训练**：策略以本体感知为条件，通过串行交叉注意力（serial cross-attention）整合两类先验，直接预测机器人原生的身体与手部动作，无需对预训练的人类轨迹进行重定向。

### 实验设置与关键结果
- 在六个 SIMPLE 任务上，$Σ_0$ 取得 92.8% 成功率，比最强基线高出 8.1 个百分点。
- 在匹配的 UnifoLM 机器人后训练条件下，$Σ_0$ 每任务使用 10 条任务特定示范即达到 83.3% 成功率；未使用人类先验预训练的变体使用 100 条示范时为 75.0%。

### 结论
结果表明，来自互补人类先验的监督可支持数据高效的人形机器人控制。

## Overview

Humanoid loco-manipulation requires a robot to preserve a hand-object interaction while adapting its whole-body motion across varying initial states. Collecting synchronized whole-body teleoperation demonstrations is costly, yet egocentric videos offer scalable supervision at different action granularities: fine-grained wrist and fingertip trajectories capture object interaction, whereas sparse skeletal motion describes whole-body coordination. This supervision-execution asymmetry motivates learning the two priors separately and coupling them during robot control. We present $Σ_0$, a vision-language-action framework that learns an interaction prior through hand-action prediction and a coordination prior by jointly reconstructing observed skeletal motion and forecasting its future evolution. During robot-supervised post-training, the policy integrates both priors through proprioception-conditioned serial cross-attention, directly predicting robot-native body and hand actions without retargeting human pretraining trajectories. Across six SIMPLE tasks, $Σ_0$ achieves 92.8% success, surpassing the strongest baseline by 8.1 percentage points. With matched UnifoLM robot post-training, $Σ_0$ achieves 83.3% success using 10 task-specific demonstrations per task, versus 75.0% for the variant without human-prior pretraining using 100. These results support data-efficient humanoid control from complementary human priors.

## 参考
- https://arxiv.org/abs/2612.23701
