---
$id: ent_paper_taouil_embody_from_egocentric_human_d_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'EMBODY: From Egocentric Human Demonstrations to Whole-Body Humanoid Loco-Manipulation'
  zh: 'EMBODY: From Egocentric Human Demonstrations to Whole-Body Humanoid Loco-Manipulation'
  ko: 'EMBODY: From Egocentric Human Demonstrations to Whole-Body Humanoid Loco-Manipulation'
summary:
  en: Egocentric videos are a scalable source of everyday loco-manipulation demonstrations that anyone can record during daily
    life. Learning from them, however, requires reconstructing partially observed human-object interactions and adapting human
    motion to the robot's physical constraints. We present EMBODY, to our knowledge the first method to produce physically
    plausible, dexterous whole-body ...
  zh: EMBODY 是首个仅从第一人称视角（egocentric）视频学习、即可让人形机器人对刚性与铰接物体完成物理可行且灵巧的全身移动操作（loco-manipulation）的方法，由 Ilyass Taouil、Jim Yun-Jin
    Li、Tuba Girgin、Angela Schoellig、Angela Dai 与 Majid Khadiv 提出。该方法从单段视频中重建人体运动、物体及其交互，并通过物理参数推断与碰撞几何修复，再以解耦的采样轨迹优化将人类动作适配到人形机器人。在
    Aria Gen 2 眼镜录制的三段视频上，EMBODY 完成全部三项任务，而近期的一条第一人称人到人形机器人流程一项也未完成；在 HUMOTO 数据集的八段片段上，解耦策略将完成次数从 40 次中的 19 次提升到 38 次；在真实
    G1 机器人上，跟踪优化轨迹的 RL 策略完成了推车任务。
  ko: Egocentric videos are a scalable source of everyday loco-manipulation demonstrations that anyone can record during daily
    life. Learning from them, however, requires reconstructing partially observed human-object interactions and adapting human
    motion to the robot's physical constraints. We present EMBODY, to our knowledge the first method to produce physically
    plausible, dexterous whole-body ...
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
- egocentric_video
- trajectory_optimization
- motion_retargeting
- physics_simulation
- reinforcement_learning
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-14'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-14). Bibliographic metadata from arXiv API (2612.10702);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.10702 EMBODY: From Egocentric Human Demonstrations to Whole-Body Humanoid Loco-Manipulation'
  url: https://arxiv.org/abs/2612.10702
  date: '2026-12-07'
  accessed_at: '2026-12-14'
---

## 概述

第一人称视频是日常移动操作演示的可扩展来源，但从中学习需要重建部分可观测的人-物交互，并把人类动作适配到机器人的物理约束上。EMBODY 针对这一难题，从单段视频出发，在统一坐标系下以真实尺度重建人体运动、物体及其交互关系；由于视频中不含力信息，方法引入一个智能体为场景分配最可能的物理参数，并修复会阻挡或推动关节的碰撞几何，反复修正直到仿真测试表明机器人能在力矩限制内沿记录轨迹移动每个物体。随后，解耦的采样轨迹优化分三步将人类动作适配到人形机器人：先优化与物体交互的浮动双手，再让全身与手部动作达成一致，最后联合精修整条轨迹。实验显示，该方法在 Aria Gen 2 眼镜录制的三段视频上全部完成任务，在 HUMOTO 数据集八段片段上把完成次数从 19/40 提升至 38/40，并在真实 G1 上通过 RL 策略跟踪优化轨迹完成了推车任务。

## 核心内容

### 问题背景
第一人称视角视频可以由任何人在日常生活中录制，是获取移动操作演示的可扩展来源。然而，仅凭这类视频学习人形机器人的全身移动操作面临两个核心困难：一是视频只提供部分可观测的人-物交互，需要重建人体运动、物体及其交互关系；二是人类动作必须适配到机器人的物理约束（如关节力矩限制）之下。现有方法难以同时处理刚性与铰接物体，也难以保证生成的动作在物理上可行。

### 方法
EMBODY 的流程分为场景重建与物理修复、以及动作适配两个阶段。

- **场景重建**：从单段视频中重建人体运动、物体及其交互，并在统一坐标系下以真实尺度表示。
- **物理参数与碰撞几何修复**：由于录制视频不包含力信息，方法引入一个智能体为场景分配最可能的物理参数，并修复会阻挡或推动关节的碰撞几何；该过程反复修正，直到仿真测试表明机器人能在自身力矩限制内沿记录轨迹移动每个物体。
- **解耦的采样轨迹优化**：在精修后的场景中，将人类动作适配到人形机器人，分三步进行——先优化与物体交互的浮动双手，再让全身与手部动作达成一致，最后联合精修整条轨迹。

### 实验设置与关键结果
- **Aria Gen 2 眼镜录制的三段视频**：EMBODY 完成全部三项任务；作为对比，近期的一条第一人称人到人形机器人流程即使使用本文重建的参考轨迹，也一项未完成。
- **HUMOTO 数据集八段片段**：解耦策略将完成次数从 40 次中的 19 次提升到 38 次。
- **真实 G1 机器人**：一个跟踪优化轨迹的 RL 策略完成了推车任务。

### 结论
EMBODY 表明，仅依靠第一人称视频即可生成物理可行、灵巧的全身移动操作动作，并同时覆盖刚性与铰接物体；解耦的轨迹优化显著提升了任务完成率，且优化轨迹可迁移到真实人形机器人上执行。

## Overview

Egocentric videos are a scalable source of everyday loco-manipulation demonstrations that anyone can record during daily life. Learning from them, however, requires reconstructing partially observed human-object interactions and adapting human motion to the robot's physical constraints. We present EMBODY, to our knowledge the first method to produce physically plausible, dexterous whole-body loco-manipulation of both rigid and articulated objects for a humanoid, learned from egocentric videos alone. From a single video, EMBODY reconstructs the person's motion, the objects, and their interactions at real-world scale in a common coordinate frame. Since a recording reveals no forces, an agent then assigns the most plausible physical parameters and repairs collision geometry that blocks or pushes joints, revising them until simulated tests show that the robot can move each object along its recorded trajectory within its torque limits. In the refined scene, a decoupled sampling-based trajectory optimization adapts the human motion to the humanoid: it first optimizes floating hands interacting with the objects, then brings the whole body into consensus with the hand motion, and finally refines the full trajectory jointly. On three videos recorded with Aria Gen 2 glasses, EMBODY completes all three tasks, while a recent egocentric human-to-humanoid pipeline completes none, even with our reconstructed references. On eight clips from the HUMOTO dataset, decoupling increases completed runs from 19 to 38 out of 40. On a real G1, an RL policy tracking the optimized trajectory completes the cart task.

## 参考
- https://arxiv.org/abs/2612.10702
