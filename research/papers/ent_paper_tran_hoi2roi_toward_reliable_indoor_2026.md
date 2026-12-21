---
$id: ent_paper_tran_hoi2roi_toward_reliable_indoor_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'HOI2ROI: Toward Reliable Indoor Humanoid Loco-Manipulation from Generated Human-Object Interaction'
  zh: 'HOI2ROI: Toward Reliable Indoor Humanoid Loco-Manipulation from Generated Human-Object Interaction'
  ko: 'HOI2ROI: Toward Reliable Indoor Humanoid Loco-Manipulation from Generated Human-Object Interaction'
summary:
  en: 'Teaching humanoids human-like whole-body interactions in everyday rooms is bottlenecked by data: robot teleoperation
    is costly to scale, and motion capture covers few objects and scenes. Two recent advances could lift this bottleneck.
    Generative human-object interaction (HOI) models synthesize diverse rearrangement motions in 3D scenes, and foundation
    trackers such as SONIC imitate unseen human ...'
  zh: HOI2ROI 由 Tuan Anh Tran 等人提出，旨在让现成的生成式人-物交互（HOI）模型直接驱动机器人执行，无需为每个机器人重新训练生成器。该方法在 SONIC 基础上加入在线潜变量引导与缺陷感知增强两个组件，并构建了包含
    346 个任务的 HOI2ROI-Bench 基准。仅在 OMOMO 抓取放置数据上训练，即可将单房间抓取成功率从 0% 提升至 88.7%，并在真实 Unitree G1 上达到 88.3%。
  ko: 'Teaching humanoids human-like whole-body interactions in everyday rooms is bottlenecked by data: robot teleoperation
    is costly to scale, and motion capture covers few objects and scenes. Two recent advances could lift this bottleneck.
    Generative human-object interaction (HOI) models synthesize diverse rearrangement motions in 3D scenes, and foundation
    trackers such as SONIC imitate unseen human ...'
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
- human_object_interaction
- motion_tracking
- zero_shot_skill_planning
- benchmark
- sim_to_real
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-21'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-21). Bibliographic metadata from arXiv API (2612.26246);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.26246 HOI2ROI: Toward Reliable Indoor Humanoid Loco-Manipulation from Generated Human-Object Interaction'
  url: https://arxiv.org/abs/2612.26246
  date: '2026-12-16'
  accessed_at: '2026-12-21'
---

## 概述

人形机器人学习类人全身交互的主要瓶颈在于数据：遥操作难以规模化，动作捕捉覆盖的物体与场景有限。生成式 HOI 模型可合成多样的三维重排动作，而 SONIC 等基础跟踪器能在真实人形机器人上模仿未见过的动作，二者结合本可构成零样本技能规划器，但直接串联会失败——生成动作存在穿透与物体悬浮，跟踪器在节奏和位置上漂移，导致机器人抓空或撞到家具。HOI2ROI 保持生成器冻结，转而提升执行鲁棒性：在线潜变量引导沿校准基调整 SONIC 的 token 以跟上计划并避障，缺陷感知增强则用按生成器失败方式损坏的参考动作微调 SONIC，使其恢复预期交互而非复制缺陷，并通过门控在交互时使用微调版、行走时使用原版。作者同时提出 HOI2ROI-Bench，含来自三个 HOI 生成器、基于真实扫描重建房间的 346 个任务。

## 核心内容

### 问题背景
- 教人形机器人在日常房间中完成类人全身交互受限于数据：机器人遥操作成本高、难以扩展，动作捕捉覆盖的物体和场景很少。
- 生成式 HOI 模型能在三维场景中合成多样的重排动作；SONIC 等基础跟踪器可在真实人形机器人上模仿未见过的动作。理论上二者串联即可把任意 HOI 生成器变成零样本技能规划器。
- 但直接串联会失败：生成动作含穿透和悬浮物体，跟踪器在节奏与位置上漂移，机器人会在箱子旁边合手、撞上家具。

### 方法
- 不针对每个机器人重新训练生成器，而是保持生成器冻结，使执行环节更鲁棒。
- HOI2ROI 基于 SONIC，包含两个简单组件：
  - **在线潜变量引导**：沿一条校准基移动 SONIC 的 token，使其跟上计划节奏并避开障碍，无需任何训练。
  - **缺陷感知增强**：不设计奖励函数，而是用按生成器失败方式损坏的参考动作微调 SONIC，使其恢复预期交互而非照抄缺陷；并用门控在交互时启用微调版 SONIC、行走时使用原版。

### 实验设置
- 提出 HOI2ROI-Bench：包含来自三个 HOI 生成器的 346 个任务，场景为基于真实扫描重建的房间。
- 仅在 OMOMO 抓取放置数据上训练。

### 关键结果
- 单房间抓取成功率从 0% 提升至 88.7%。
- 多房间住宅中达到 87.1%。
- 可泛化到未见过的生成器与房间。
- 在真实 Unitree G1 上达到 88.3%。

### 结论
据作者所知，这是首个提出、解决并基准化"直接执行现成生成式 HOI"这一问题的工作，并在真实室内场景的真实人形机器人上完成验证。

## Overview

Teaching humanoids human-like whole-body interactions in everyday rooms is bottlenecked by data: robot teleoperation is costly to scale, and motion capture covers few objects and scenes. Two recent advances could lift this bottleneck. Generative human-object interaction (HOI) models synthesize diverse rearrangement motions in 3D scenes, and foundation trackers such as SONIC imitate unseen human motions on real humanoids. Together, they would turn any HOI generator into a zero-shot skill planner. Yet chaining them fails: generated motions contain penetrations and floating objects, and the tracker drifts in pace and position, so the robot closes its hands next to the box and bumps into furniture. Rather than retraining the generator for each robot, we keep it frozen and make the execution robust. Our method, HOI2ROI, builds on SONIC with two simple components. Online latent steering shifts SONIC's tokens along a calibrated basis to keep pace with the plan and avoid obstacles, without any training. Instead of engineering rewards, flaw-aware augmentation fine-tunes SONIC on references corrupted the way generators fail, so it recovers the intended interaction rather than copying the flaws; a gate uses this fine-tuned SONIC for interaction and the original one for walking. To evaluate this setting, we introduce HOI2ROI-Bench, 346 tasks from three HOI generators in rooms reconstructed from real scans. Trained only on OMOMO pick-and-place, HOI2ROI raises the pickup success rate from 0% to 88.7% in single rooms and 87.1% in multi-room houses, generalizes to unseen generators and rooms, and reaches 88.3% on a real Unitree G1. To our knowledge, this is the first work to pose, solve, and benchmark the direct execution of off-the-shelf generated HOI, on a real humanoid in real indoor scenes.

## 参考
- https://arxiv.org/abs/2612.26246
