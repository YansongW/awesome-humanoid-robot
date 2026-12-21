---
$id: ent_paper_bae_motif_a_language_annotated_mot_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'MOTIF: A Language-Annotated Motion Capture Dataset with Integrated Fingers'
  zh: 'MOTIF: A Language-Annotated Motion Capture Dataset with Integrated Fingers'
  ko: 'MOTIF: A Language-Annotated Motion Capture Dataset with Integrated Fingers'
summary:
  en: Human motion capture datasets, long used in computer graphics and animation, are now essential resources for humanoid
    robot learning. By retargeting human motions to robots and training them to track these motions, humanoid robots can perform
    diverse, natural human-like movements, including locomotion, sports, and object interaction. Motion capture datasets have
    recently also been released to ...
  zh: MOTIF 是一个带语言标注、并整合手指动作的人体动作捕捉数据集，由 Jooyoung Bae、Kyung-Rok Rho、Chaeyoung Lee 与 Seong-Woo Kim 发布。数据集包含 7,620 段动作片段（共 65.7
    小时），同时提供 BVH、SMPL-X 与 Unitree G1 三种格式，以兼顾计算机动画与人形机器人学习。作者还提出旋转修复与 T-pose 延续两种转换方案，并验证了数据集在动画与人形动作跟踪上的实用性。
  ko: Human motion capture datasets, long used in computer graphics and animation, are now essential resources for humanoid
    robot learning. By retargeting human motions to robots and training them to track these motions, humanoid robots can perform
    diverse, natural human-like movements, including locomotion, sports, and object interaction. Motion capture datasets have
    recently also been released to ...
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
- motion_capture_dataset
- humanoid_robot_learning
- motion_retargeting
- finger_motion
- language_annotation
- motion_tracking
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-21'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-21). Bibliographic metadata from arXiv API (2612.28923);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.28923 MOTIF: A Language-Annotated Motion Capture Dataset with Integrated Fingers'
  url: https://arxiv.org/abs/2612.28923
  date: '2026-12-17'
  accessed_at: '2026-12-21'
- id: src_002
  type: website
  title: Project page
  url: https://motifdataset.github.io/
  accessed_at: '2026-12-21'
---

## 概述

人体动作捕捉数据集长期服务于计算机图形学与动画，如今也成为人形机器人学习的重要资源：将人体动作重定向到机器人并训练其跟踪，可使人形机器人完成行走、运动与物体交互等多样而自然的动作。现有的人体动作数据集多聚焦全身动作，动作类别覆盖有限，且缺少手指信息。MOTIF 针对这一空白，提供带语言标注并整合手指动作的动作捕捉数据，共 7,620 段片段、65.7 小时，并以 BVH、SMPL-X 和 Unitree G1 三种格式发布。作者说明了格式转换中的难点，给出 BVH 到 SMPL-X 的旋转修复与面向机器人重定向的 T-pose 延续两种解决方案，并为每段动作提供三条面向不同用途的语言描述。实验显示其全身与手指动作质量可与现有先进基线相当，且仅用 MOTIF 训练的动作跟踪器在未见过的 BONES-SEED 片段上完成了 98.2% 的 rollout。

## 核心内容

### 问题背景
人体动作捕捉数据集在计算机图形学与动画领域已有长期应用，如今对人形机器人学习同样不可或缺。通过将人体动作重定向到机器人并训练其跟踪这些动作，人形机器人能够执行行走、运动、物体交互等多样且自然的类人动作。近期已有面向人形机器人学习发布的动作捕捉数据集，但现有人体动作数据集主要关注全身动作，动作类别覆盖范围有限，且未整合手指动作。

### 数据集构成
MOTIF 是一个带语言标注、整合手指动作的动作捕捉数据集，包含 7,620 段动作片段，总时长 65.7 小时，其中包含手指数据。为同时支持计算机动画与人形机器人学习，作者以三种格式发布动作数据：BVH、SMPL-X 与 Unitree G1。每段动作配有三条语言描述，分别面向不同的使用场景。

### 格式转换方案
作者描述了在上述格式之间转换时遇到的挑战，并提出两种解决方案：
- **旋转修复（rotation repair）**：用于 BVH 到 SMPL-X 的转换，将错误的关节跳变从每 100,000 步 7.65 次降至 2.71 次。
- **T-pose 延续（T-pose continuation）**：用于机器人重定向，与基线相比将平均手腕朝向误差从 8.6 度降至 1.7 度。

### 质量评估与应用验证
在全身动作与手指动作两方面，MOTIF 的动作质量均达到与现有先进基线相当的水平。作者进一步展示了该数据集在计算机动画与人形动作跟踪中的实用性：仅使用 MOTIF 训练的动作跟踪器，在未见过的 BONES-SEED 片段上完成了 98.2% 的 rollout。

### 结论
MOTIF 通过整合手指动作、提供多格式发布与语言标注，弥补了现有人体动作数据集在动作类别覆盖与手指信息上的不足，并以旋转修复和 T-pose 延续解决了跨格式转换与机器人重定向中的关键问题，可作为计算机动画与人形机器人动作跟踪的通用资源。

## Overview

Human motion capture datasets, long used in computer graphics and animation, are now essential resources for humanoid robot learning. By retargeting human motions to robots and training them to track these motions, humanoid robots can perform diverse, natural human-like movements, including locomotion, sports, and object interaction. Motion capture datasets have recently also been released to support humanoid robot learning. However, existing human motion datasets primarily focus on whole-body motion and cover only a limited range of motion categories. We present MOTIF, a language-annotated motion capture dataset with integrated finger motion. MOTIF contains 7,620 motion clips (65.7 hours), including finger data. To support both computer animation and humanoid robot learning, we release the motions in BVH, SMPL-X, and Unitree G1 formats. We describe challenges in converting between these formats and present two solutions: rotation repair for BVH-to-SMPL-X conversion and T-pose continuation for robot retargeting. Each motion is annotated with three language captions designed for different use cases. MOTIF achieves motion quality comparable to state-of-the-art baselines for both whole-body and finger motion. Rotation repair reduces incorrect joint jumps from 7.65 to 2.71 per 100,000 steps, while T-pose continuation reduces mean wrist orientation error from 8.6 degrees to 1.7 degrees compared with the baseline. Finally, we demonstrate the dataset's utility for computer animation and humanoid motion tracking. A motion tracker trained only on MOTIF completes 98.2 percent of rollouts on unseen BONES-SEED clips.

## 参考
- https://arxiv.org/abs/2612.28923
- https://motifdataset.github.io/
