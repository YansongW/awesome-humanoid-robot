---
$id: ent_paper_wang_egotrack_learning_humanoid_loc_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'EgoTrack: Learning Humanoid Loco-Manipulation from Human Egocentric Demonstrations'
  zh: 'EgoTrack: Learning Humanoid Loco-Manipulation from Human Egocentric Demonstrations'
  ko: 'EgoTrack: Learning Humanoid Loco-Manipulation from Human Egocentric Demonstrations'
summary:
  en: We present EgoTrack, a two-stage framework for learning humanoid loco-manipulation from egocentric human demonstrations
    with limited teleoperation. A shared whole-body action space connects public videos, task demonstrations recorded without
    a robot, and teleoperated episodes. In public videos, we preserve the recorded viewpoint and replace the demonstrator's
    arms with robot arms that follow the ...
  zh: EgoTrack 是一个两阶段框架，用于从人类第一人称视角演示中学习人形机器人的移动操作（loco-manipulation），并减少对遥操作数据的依赖。该工作由 Bin Wang、Zenghao Tang 等人完成，核心是构建共享的全身动作空间，将公开视频、无机器人录制的任务演示与遥操作片段统一起来。作者用
    308K 条渲染片段预训练了一个 6B 参数的世界动作模型，联合预测未来视频与运动，并在 Unitree G1 上于三个真实任务中取得 63.2% 的平均过程成功率，而仅用遥操作时为 32.9%。
  ko: We present EgoTrack, a two-stage framework for learning humanoid loco-manipulation from egocentric human demonstrations
    with limited teleoperation. A shared whole-body action space connects public videos, task demonstrations recorded without
    a robot, and teleoperated episodes. In public videos, we preserve the recorded viewpoint and replace the demonstrator's
    arms with robot arms that follow the ...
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
- egocentric_demonstrations
- world_action_model
- iterative_learning_control
- imitation_learning
- unitree_g1
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-21'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-21). Bibliographic metadata from arXiv API (2612.25410);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.25410 EgoTrack: Learning Humanoid Loco-Manipulation from Human Egocentric Demonstrations'
  url: https://arxiv.org/abs/2612.25410
  date: '2026-12-15'
  accessed_at: '2026-12-21'
---

## 概述

EgoTrack 面向人形机器人移动操作技能学习，提出以人类第一人称演示为主要数据来源的两阶段方案。第一阶段通过共享的全身动作空间，把公开视频、无机器人录制的任务演示和遥操作片段连接起来；在公开视频中保留原始视角，并将演示者的手臂替换为跟随重定向运动的机器人手臂，由此生成 308K 条渲染片段，用于预训练一个 6B 参数的世界动作模型，该模型同时预测未来视频与运动。第二阶段针对部署时的跟踪误差问题，在仿真中通过部署控制器回放重定向运动，并用迭代学习控制修正手腕与骨盆指令，再将修正后的指令与仿真身体状态、由同一 rollout 头部相机位姿重建的图像配对，结合少量遥操作演示对模型进行适配。EgoInfra 以统一的片段格式贯通采集、对齐、训练与闭环部署。在 Unitree G1 上的三个真实任务评测中，相同遥操作预算下 EgoTrack 的平均过程成功率为 63.2%，仅遥操作为 32.9%。

## 核心内容

### 问题背景
人形机器人的移动操作（loco-manipulation）学习通常依赖大量遥操作数据，成本高且难以扩展。EgoTrack 的目标是从人类第一人称视角（egocentric）演示中学习此类技能，同时只需有限的遥操作数据。

### 方法
- **共享全身动作空间**：用一个共享的全身动作空间连接三类数据源——公开视频、在没有机器人的情况下录制的任务演示，以及遥操作片段。
- **公开视频处理**：在公开视频中保留录制时的视角，并将演示者的手臂替换为机器人手臂，使其跟随重定向后的运动。
- **预训练**：利用由此得到的 308K 条渲染片段，预训练一个 6B 参数的世界动作模型（world action model），该模型联合预测未来视频与运动。
- **任务适配**：当人形机器人跟随演示时，跟踪误差会同时偏移其手部与视角。为此，在仿真中通过部署控制器回放重定向运动，并用迭代学习控制（iterative learning control）修正手腕与骨盆指令；将修正后的指令与仿真身体状态、以及由同一次 rollout 的头部相机位姿重建的图像配对，再结合少量遥操作演示对模型进行适配。
- **系统集成**：EgoInfra 通过统一的片段格式贯通采集、对齐、训练与闭环部署。

### 实验设置
在 Unitree G1 上评测三个真实世界任务，并对完成中间阶段给予部分得分。

### 关键结果
在相同的遥操作预算下，EgoTrack 的平均过程成功率达到 63.2%，而仅使用遥操作时为 32.9%。

### 结论
EgoTrack 表明，借助共享全身动作空间、渲染视频预训练与仿真中的迭代学习控制修正，可以在有限遥操作条件下有效提升人形机器人移动操作的过程成功率。代码与演示即将发布。

## Overview

We present EgoTrack, a two-stage framework for learning humanoid loco-manipulation from egocentric human demonstrations with limited teleoperation. A shared whole-body action space connects public videos, task demonstrations recorded without a robot, and teleoperated episodes. In public videos, we preserve the recorded viewpoint and replace the demonstrator's arms with robot arms that follow the retargeted motion. We use the resulting 308K rendered episodes to pretrain a 6B-parameter world action model that jointly predicts future video and motion. When a humanoid follows a demonstration, tracking errors can shift both its hands and its viewpoint. For task adaptation, we replay the retargeted motion through the deployment controller in simulation and correct wrist and pelvis commands with iterative learning control. We pair the corrected commands with simulated body states and images reconstructed from the head-camera poses of the same rollout. We adapt the model on these examples and a few teleoperated demonstrations. EgoInfra connects capture, alignment, training, and closed-loop deployment through a common episode format. We evaluate a Unitree G1 on three real-world tasks, giving partial credit for completing intermediate stages. With the same teleoperation budget, EgoTrack achieves a mean process success rate of 63.2%, compared with 32.9% for teleoperation alone. Our code and demo are coming soon.

## 参考
- https://arxiv.org/abs/2612.25410
