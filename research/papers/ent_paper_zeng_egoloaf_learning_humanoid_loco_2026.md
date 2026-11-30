---
$id: ent_paper_zeng_egoloaf_learning_humanoid_loco_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'EgoLoAF: Learning Humanoid Loco-Manipulation from Egocentric Demonstrations with Hand-Object Affordances'
  zh: 'EgoLoAF: Learning Humanoid Loco-Manipulation from Egocentric Demonstrations with Hand-Object Affordances'
  ko: 'EgoLoAF: Learning Humanoid Loco-Manipulation from Egocentric Demonstrations with Hand-Object Affordances'
summary:
  en: Training humanoid vision-language-action (VLA) models relies heavily on costly real-robot teleoperation. Recent efforts
    convert egocentric human demonstrations into humanoid training data. However, most methods still require wearable motion
    trackers and leave important hand-object interaction cues implicit. Many also mix in real-robot teleoperation data for
    VLA post-training. These dependencies ...
  zh: EgoLoAF 是一种从第一人称人类演示中直接学习人形机器人移动操作（loco-manipulation）的范式，由 Yiming Zeng、Jiangyuxuan Dai 等人提出。该方法无需可穿戴运动追踪器，也无需真实机器人遥操作数据，而是从相机位姿估计躯干运动、从视频重建双手轨迹，并以手相对物体的位姿作为显式手-物体可供性（hand-object
    affordance）注入动作专家。作者同时发布了 128,400 条第一人称演示片段（1,000 小时、1,284 个任务）及转换后的人形动作轨迹与渲染的机器人视角观测；在四项真实任务上平均任务进度得分为 73.1（遥操作为 74.4），数据采集效率平均提升
    4.03 倍。
  ko: Training humanoid vision-language-action (VLA) models relies heavily on costly real-robot teleoperation. Recent efforts
    convert egocentric human demonstrations into humanoid training data. However, most methods still require wearable motion
    trackers and leave important hand-object interaction cues implicit. Many also mix in real-robot teleoperation data for
    VLA post-training. These dependencies ...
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
- vision_language_action
- hand_object_affordance
- cross_attention
- data_collection_efficiency
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-11-30'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-11-30). Bibliographic metadata from arXiv API (2611.32260);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2611.32260 EgoLoAF: Learning Humanoid Loco-Manipulation from Egocentric Demonstrations with Hand-Object Affordances'
  url: https://arxiv.org/abs/2611.32260
  date: '2026-11-24'
  accessed_at: '2026-11-30'
---

## 概述

人形视觉-语言-动作（VLA）模型的训练长期依赖昂贵的真实机器人遥操作，近期工作尝试将第一人称人类演示转换为人形训练数据，但多数仍需可穿戴运动追踪器，且手-物体交互线索保持隐式，部分方法还混入真实机器人遥操作数据用于 VLA 后训练，限制了数据采集的可扩展性与接触学习的精度。EgoLoAF 提出首个完全从第一人称演示导出人形移动操作全部训练数据的范式：从记录的相机位姿估计躯干运动、从视频重建双手轨迹以获得人形动作目标，并用每只手相对物体的当前位姿表示手-物体可供性。在后训练阶段，该方法仅使用转换数据、不使用真实机器人遥操作演示，通过交叉注意力将可供性注入动作专家，同时保持视觉-语言主干冻结。作者还发布了 128,400 条第一人称演示片段，覆盖 1,000 小时与 1,284 个任务，并附带转换后的人形动作轨迹与渲染的机器人视角观测。在四项真实世界任务上，EgoLoAF 的平均任务进度得分接近遥操作水平（73.1 对 74.4），数据采集效率平均提升 4.03 倍。

## 核心内容

### 问题背景
人形 VLA 模型的训练高度依赖成本高昂的真实机器人遥操作。已有工作尝试把第一人称人类演示转换为可用于人形训练的数据，但存在三方面限制：多数方法仍需要可穿戴运动追踪器；手-物体交互线索被留作隐式信息，使精确接触难以学习；不少方法还会混入真实机器人遥操作数据用于 VLA 后训练。这些依赖削弱了数据采集的可扩展性。

### 方法
EgoLoAF 的目标是让人形移动操作的全部训练数据都直接来自第一人称演示，且不使用可穿戴运动追踪器。

- **动作目标获取**：从记录的相机位姿估计躯干运动，并从视频中重建双手轨迹，从而得到人形动作目标。
- **手-物体可供性**：从同一段记录中，用每只手相对物体的当前位姿表示手-物体可供性，使交互线索显式化。
- **后训练策略**：VLA 仅使用转换后的数据进行后训练，不使用真实机器人遥操作演示；在后训练中通过交叉注意力把可供性注入动作专家，同时保持视觉-语言主干冻结，以显式交互线索引导动作生成。

### 数据发布
作者发布了 128,400 条第一人称演示片段，覆盖 1,000 小时与 1,284 个任务，并同时提供转换后的人形动作轨迹与渲染的机器人视角观测。

### 实验与关键结果
在四项真实世界任务上进行评估：

- 平均任务进度得分（Task Progress Score）为 73.1，接近遥操作的 74.4。
- 数据采集效率平均提升 4.03 倍。

### 结论
EgoLoAF 表明，仅凭第一人称人类演示即可构建人形移动操作的完整训练数据流程，无需可穿戴追踪器与真实机器人遥操作数据；显式手-物体可供性有助于动作生成，并在真实任务上取得接近遥操作的性能，同时显著提升数据采集效率。

## Overview

Training humanoid vision-language-action (VLA) models relies heavily on costly real-robot teleoperation. Recent efforts convert egocentric human demonstrations into humanoid training data. However, most methods still require wearable motion trackers and leave important hand-object interaction cues implicit. Many also mix in real-robot teleoperation data for VLA post-training. These dependencies limit scalable data collection, while implicit interaction cues make precise contact harder to learn. To overcome these limitations, we propose EgoLoAF, the first paradigm to derive all training data for humanoid loco-manipulation directly from egocentric demonstrations without wearable motion trackers. We post-train the VLA on the converted data alone, without real-robot teleoperation demonstrations, and use explicit hand-object interaction cues to guide action generation. Specifically, to obtain humanoid action targets, we estimate torso motion from recorded camera poses and reconstruct both hand trajectories from video. From the same recording, we use each hand's current pose relative to the object to represent hand-object affordances. During post-training, we inject these affordances into the action expert through cross-attention while keeping the vision-language backbone frozen. Additionally, we release 128,400 egocentric demonstration episodes spanning 1,000 hours and 1,284 tasks, together with converted humanoid action trajectories and rendered robot-view observations. Across four real-world tasks, EgoLoAF nearly achieves teleoperation performance (73.1 vs. 74.4 in mean Task Progress Score), while achieving a mean 4.03 times improvement in data-collection efficiency.

## 参考
- https://arxiv.org/abs/2611.32260
