---
$id: ent_paper_chen_predicting_body_part_engagemen_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: Predicting Body-Part Engagement for Humanoid Loco-Manipulation
  zh: Predicting Body-Part Engagement for Humanoid Loco-Manipulation
  ko: Predicting Body-Part Engagement for Humanoid Loco-Manipulation
summary:
  en: Humanoid loco-manipulation requires the torso, arms, wrists, hands and base to coordinate their motions throughout a
    task, with each part serving a distinct role and following its own timing. The prevailing approaches use vision-language-action
    models (VLAs) or world action models (WAMs) to generate high-dimensional whole-body actions directly from their intermediate
    representations. However, ...
  zh: IMPEL 是一种面向人形机器人移动操作（loco-manipulation）的方法，由 Xinzhe Chen、Liangming Zhao 等研究者提出。该方法在生成全身动作之前，先显式预测动作时域内各身体部位的参与程度（body-part
    engagement），并将其潜在表示作为动作头的先验条件。在八个仿真任务上平均成功率达 74.3%，比最强基线 $Ψ_0$ 高 5.0 个百分点；在 Unitree G1 真实机器人八个任务上成功率为 69.4%，比所评估基线中最佳者高
    14.4 个百分点。
  ko: Humanoid loco-manipulation requires the torso, arms, wrists, hands and base to coordinate their motions throughout a
    task, with each part serving a distinct role and following its own timing. The prevailing approaches use vision-language-action
    models (VLAs) or world action models (WAMs) to generate high-dimensional whole-body actions directly from their intermediate
    representations. However, ...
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
- body_part_engagement
- vision_language_action_models
- whole_body_control
- teleoperation
- unitree_g1
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-11-30'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-11-30). Bibliographic metadata from arXiv API (2611.37025);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: arXiv:2611.37025 Predicting Body-Part Engagement for Humanoid Loco-Manipulation
  url: https://arxiv.org/abs/2611.37025
  date: '2026-11-27'
  accessed_at: '2026-11-30'
- id: src_002
  type: website
  title: Project page
  url: https://impel-humanoid.github.io/
  accessed_at: '2026-11-30'
---

## 概述

人形机器人执行移动操作任务时，躯干、手臂、腕、手与基座需要在整个任务过程中协同运动，各部位角色不同、时序各异。现有方法多采用视觉-语言-动作模型（VLAs）或世界动作模型（WAMs），直接从中间表示生成高维全身动作，这使得动作头只能隐式推断各身体部位何时参与、参与强度多大，可能限制模型对移动操作的学习效果。为此，作者提出 IMPEL，在生成全身动作前显式预测动作时域上的身体部位参与情况，其中包含各部位的目标导向参与程度以及双手的接触状态。训练所需标签可从遥操作演示中自动恢复，无需人工标注或外部模型，做法是将部位目标锚定到后续事件。参与预测器从视觉-语言特征与本体感知中预测该参与情况，其潜在表示作为先验对动作头进行条件化。实验在八个仿真移动操作任务上与 GR00T N1.7、$Ψ_0$、$π_{0.5}$ 和 DreamZero 对比，并在 Unitree G1 真实机器人上验证了八个涵盖移动操作与站立操作的任务。

## 核心内容

### 问题背景

人形机器人的移动操作任务要求躯干、手臂、腕、手和基座在整个任务过程中协调运动，每个部位承担不同角色并遵循各自的时序。当前主流做法是使用视觉-语言-动作模型（VLAs）或世界动作模型（WAMs），从其内部中间表示直接生成高维全身动作。这种范式把“每个身体部位应在何时、以多大强度参与”的推断留给动作头隐式完成，可能制约 VLAs 与 WAMs 对移动操作的学习能力。

### 方法

- **显式参与预测**：提出 IMPEL，在生成全身动作之前，先对动作时域上的身体部位参与情况进行显式预测。
- **参与的定义**：身体部位参与描述每个部位的目标导向参与程度，以及双手的接触状态。
- **训练信号获取**：从遥操作演示中恢复参与标签，无需人工标注，也不依赖外部模型，具体方式是将部位目标锚定到后续事件。
- **预测与条件化**：参与预测器从视觉-语言特征与本体感知中预测参与情况，其潜在表示作为先验对动作头进行条件化。

### 实验设置

- **仿真**：在八个仿真移动操作任务上进行验证，对比基线为 GR00T N1.7、$Ψ_0$、$π_{0.5}$ 与 DreamZero。
- **真实机器人**：在 Unitree G1 上验证八个真实世界任务，涵盖移动操作与站立操作。

### 关键结果

- 仿真中平均成功率达到 74.3%，比最强基线 $Ψ_0$ 高 5.0 个百分点。
- 真实机器人上成功率为 69.4%，比所评估基线中的最佳者高 14.4 个百分点。

### 结论

显式预测身体部位参与并将其作为动作头的先验，能够改善人形机器人移动操作的学习效果，在仿真与真实机器人任务上均优于所对比的 VLAs 与 WAMs 基线。项目页面为 https://impel-humanoid.github.io/。

## Overview

Humanoid loco-manipulation requires the torso, arms, wrists, hands and base to coordinate their motions throughout a task, with each part serving a distinct role and following its own timing. The prevailing approaches use vision-language-action models (VLAs) or world action models (WAMs) to generate high-dimensional whole-body actions directly from their intermediate representations. However, this paradigm leaves the action head to implicitly infer when and how strongly each body part should engage, which can limit how well VLAs and WAMs learn loco-manipulation. We propose IMPEL to explicitly predict body-part engagement over the action horizon before generating whole-body actions. Body-part engagement describes each part's target-directed participation and the hands' contact state. For training, we recover it from teleoperation demonstrations without annotation or external models by anchoring part targets to later events. An engagement forecaster predicts it from vision-language features and proprioception, and its latent representation conditions the action head as a prior. We validate IMPEL across eight simulated loco-manipulation tasks against GR00T N1.7, $Ψ_0$, $π_{0.5}$ and DreamZero, and eight real-world Unitree G1 tasks spanning loco-manipulation and standing manipulation. IMPEL reaches 74.3% average success in simulation, 5.0 points above the strongest baseline $Ψ_0$, and 69.4% on the real robot, 14.4 points above the best of the evaluated baselines. Our project page is available at https://impel-humanoid.github.io/.

## 参考
- https://arxiv.org/abs/2611.37025
- https://impel-humanoid.github.io/
