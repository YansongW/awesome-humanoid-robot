---
$id: ent_paper_zhang_steerwbc_precise_and_steerable_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'SteerWBC: Precise and Steerable Whole-Body Control for Humanoids'
  zh: 'SteerWBC: Precise and Steerable Whole-Body Control for Humanoids'
  ko: 'SteerWBC: Precise and Steerable Whole-Body Control for Humanoids'
summary:
  en: Humanoid manipulation data remains scarce, while demonstrations from human hands, hand-held grippers, and other robots
    are far more abundant. Reusing these sources for humanoids requires a whole-body controller that executes sparse 6D keypoint
    trajectories with millimeter-level precision and coordinated body support. Existing imitation-based whole-body trackers,
    often lacking global position ...
  zh: SteerWBC 是一种面向人形机器人的全身控制器，由 Jingze Zhang、Ziyu Meng、Dianyi Yang、Min Yang、Haoyu Shao、Xianhao Wang、Zimeng Yuan、Song-Chun
    Zhu 等人提出，用于以毫米级精度、可引导地执行稀疏 6D 关键点轨迹。其核心做法是用 RL 直接训练单个 masked Transformer，在经物理验证的 loco-manipulation 语料上跟踪骨盆、头部、手腕与脚踝六个关键点的任意八种子集，并显式输入航向坐标系下的位姿误差以抑制全局漂移。在
    1,383 条未见过的测试动作（9.8 h）上，手腕误差为 7.0–7.2 mm，约为 Anchor 1 的 1/3、ScaleBFM 的 1/7。
  ko: Humanoid manipulation data remains scarce, while demonstrations from human hands, hand-held grippers, and other robots
    are far more abundant. Reusing these sources for humanoids requires a whole-body controller that executes sparse 6D keypoint
    trajectories with millimeter-level precision and coordinated body support. Existing imitation-based whole-body trackers,
    often lacking global position ...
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
- whole_body_control
- humanoid_manipulation
- keypoint_tracking
- reinforcement_learning
- transformer
- loco_manipulation
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-28'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-28). Bibliographic metadata from arXiv API (2612.40660);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.40660 SteerWBC: Precise and Steerable Whole-Body Control for Humanoids'
  url: https://arxiv.org/abs/2612.40660
  date: '2026-12-24'
  accessed_at: '2026-12-28'
---

## 概述

人形机器人操作数据稀缺，而人手、手持夹爪及其他机器人的示教数据相对丰富，要把这些来源复用到人形机器人上，需要一个能高精度执行稀疏 6D 关键点轨迹并协调身体支撑的全身控制器。现有基于模仿的全身跟踪器往往缺少全局位置反馈，会产生数厘米漂移；解耦式控制器虽能恢复末端精度，却牺牲了全身协调性。SteerWBC 针对这一问题，采用单个 masked Transformer 通过 RL 直接训练，在经物理验证的 loco-manipulation 语料上学习跟踪骨盆、头部、手腕和脚踝六个关键点的任意八种子集。它不模仿完整身体参考动作，而是用依赖指令的监督把精度集中在被指令的关键点上，让支撑身体自行协调、未被指令的手臂保持平衡，同时输入显式的航向坐标系位姿误差来抑制全局漂移。在 1,383 条未见过的 loco-manipulation 测试动作（9.8 h）上，手腕误差为 7.0–7.2 mm，在夹爪与人形机器人轨迹上也保持毫米级误差；仿真与真实 Unitree G1 实验表明它可直接重放其他本体的示教，并作为闭环视觉运动策略的执行层。

## 核心内容

### 问题背景
人形机器人操作数据仍然稀缺，而来自人手、手持夹爪以及其他机器人的示教数据要丰富得多。要把这些数据复用到人形机器人上，需要一个全身控制器，能够以毫米级精度执行稀疏的 6D 关键点轨迹，并协调身体支撑。现有基于模仿的全身跟踪器通常缺少全局位置反馈，会产生数厘米的漂移；而解耦式控制器虽然能恢复末端执行器精度，却以牺牲全身协调性为代价。

### 方法
- SteerWBC 是一个为可引导、精确执行稀疏关键点轨迹而构建的全身控制器。
- 训练方式：使用单个 masked Transformer，在经筛选且经物理验证的 loco-manipulation 语料上直接用 RL 训练。
- 跟踪目标：骨盆、头部、手腕和脚踝共六个关键点，可跟踪其中任意八种子集。
- 监督设计：不模仿完整身体参考动作，而是采用依赖指令的监督，把精度集中在被指令的关键点上，同时让支撑身体自行协调、未被指令的手臂保持平衡。
- 漂移抑制：向控制器输入显式的航向坐标系位姿误差，以抑制全局漂移。

### 实验设置与关键结果
- 测试集：1,383 条未见过的 loco-manipulation 测试动作，总时长 9.8 h。
- 手腕误差：7.0–7.2 mm，约为 Anchor 1 的 1/3，约为 ScaleBFM 的 1/7。
- 在夹爪与人形机器人轨迹上同样保持毫米级误差。
- 仿真与真实 Unitree G1 实验表明，SteerWBC 能够直接重放来自其他本体的示教，并可作为闭环视觉运动策略的执行层。

### 结论
SteerWBC 通过指令依赖的监督与显式航向坐标系位姿误差反馈，在保持全身协调的同时实现了毫米级关键点跟踪精度，并可直接复用其他本体的示教数据、充当闭环视觉运动策略的执行层。

## Overview

Humanoid manipulation data remains scarce, while demonstrations from human hands, hand-held grippers, and other robots are far more abundant. Reusing these sources for humanoids requires a whole-body controller that executes sparse 6D keypoint trajectories with millimeter-level precision and coordinated body support. Existing imitation-based whole-body trackers, often lacking global position feedback, drift by several centimeters, whereas decoupled controllers recover end-effector precision at the cost of whole-body coordination. We present SteerWBC, a whole-body controller built to execute sparse keypoint trajectories steerably and precisely. We train a single masked Transformer directly with RL on a curated, physics-verified loco-manipulation corpus to track any of eight subsets of six keypoints spanning the pelvis, head, wrists, and ankles. Rather than imitating full-body reference motions, SteerWBC uses command-dependent supervision to focus precision on commanded keypoints while letting the supporting body coordinate and uncommanded arms balance, and feeds explicit heading-frame pose errors to suppress global drift. Across 1,383 unseen loco-manipulation test motions (9.8 h), SteerWBC achieves 7.0-7.2 mm wrist error (nearly $3\times$ lower than Anchor 1 and $7\times$ lower than ScaleBFM) and holds millimeter-level error on gripper and humanoid trajectories. Experiments in simulation and on a real Unitree G1 show that SteerWBC can directly replay demonstrations from other embodiments and serve as the execution layer for closed-loop visuomotor policies.

## 参考
- https://arxiv.org/abs/2612.40660
