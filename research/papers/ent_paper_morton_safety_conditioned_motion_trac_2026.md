---
$id: ent_paper_morton_safety_conditioned_motion_trac_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: Safety-Conditioned Motion Tracking for Humanoid Robots
  zh: Safety-Conditioned Motion Tracking for Humanoid Robots
  ko: Safety-Conditioned Motion Tracking for Humanoid Robots
summary:
  en: Reinforcement learning has recently enabled humanoid robots to track agile reference motions, but blindly tracking these
    motions (with no knowledge of the external environment) can quickly lead to damage or injury to the robot, its surroundings,
    and any people in close proximity. Purely model-based safety layers provide an initial approach to addressing these problems,
    but these typically require ...
  zh: 该论文提出一种安全条件化的人形机器人全身运动跟踪策略训练方法，由 Daniel Morton、Marco Pavone、Carmelo Sferrazza、Koushil Sreenath 完成。核心思路是让机器人在远离障碍物时正常跟踪参考运动，在障碍物靠近时以最小行为调整保持安全，从而避免纯模型安全层对动力学与接触的强假设。在高度受限场景实验中，该方法将期望约束违反幅度降低
    97%，并成功迁移到硬件上实现无碰撞运动跟踪。
  ko: Reinforcement learning has recently enabled humanoid robots to track agile reference motions, but blindly tracking these
    motions (with no knowledge of the external environment) can quickly lead to damage or injury to the robot, its surroundings,
    and any people in close proximity. Purely model-based safety layers provide an initial approach to addressing these problems,
    but these typically require ...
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
- humanoid_robotics
- motion_tracking
- safety_conditioned_control
- reinforcement_learning
- whole_body_control
- collision_avoidance
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-07'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-07). Bibliographic metadata from arXiv API (2612.03087);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: arXiv:2612.03087 Safety-Conditioned Motion Tracking for Humanoid Robots
  url: https://arxiv.org/abs/2612.03087
  date: '2026-12-02'
  accessed_at: '2026-12-07'
---

## 概述

人形机器人借助强化学习已能跟踪敏捷参考运动，但缺乏环境感知的盲目跟踪容易对机器人自身、周围环境和附近人员造成损害。纯基于模型的安全层虽能部分缓解该问题，却通常依赖对动力学模型和接触的强假设。为此，作者提出以安全条件化方式训练全身跟踪策略的流程，使机器人在远离障碍物时保持跟踪能力，在障碍物接近时仅做最小调整以维持安全。在高度受限场景的实验中，该方法在一组参考运动上把期望约束违反幅度降低 97%，并成功迁移到硬件实现无碰撞跟踪；结果还覆盖训练中未见的碰撞几何与运行时调整的保守参数。

## 核心内容

### 问题背景
强化学习使人形机器人能够跟踪敏捷的参考运动，但若在跟踪时不感知外部环境，机器人可能迅速对自身、周围物体及附近人员造成损坏或伤害。纯基于模型的安全层是初步的解决思路，但其可靠运行通常需要对动力学模型与接触做出较强假设。为减少这类假设、弥补人形机器人安全方面的缺口，作者提出安全条件化的全身跟踪策略训练流程。

### 方法
- 以安全条件化的方式训练全身运动跟踪策略：机器人在远离障碍物时能够正常跟踪参考运动，在障碍物靠近时对行为做最小调整以保持安全。
- 该方法旨在将安全作为运动跟踪的自然延伸来学习，而非依赖强假设的独立模型安全层。

### 实验设置
- 在高度受限的场景中进行实验。
- 评估覆盖一组参考运动。
- 额外评估了训练中未出现的碰撞几何，以及运行时调整的保守参数。

### 关键结果
- 在一组参考运动上，期望约束违反幅度降低 97%。
- 成功迁移到硬件，实现无碰撞的运动跟踪。

### 结论
结果表明，安全可以作为运动跟踪的自然延伸被学习得到；方法在未见碰撞几何与运行时调整保守参数的条件下依然有效。代码与补充媒体见 https://amazon-far.github.io/safe_motion_tracking 。

## Overview

Reinforcement learning has recently enabled humanoid robots to track agile reference motions, but blindly tracking these motions (with no knowledge of the external environment) can quickly lead to damage or injury to the robot, its surroundings, and any people in close proximity. Purely model-based safety layers provide an initial approach to addressing these problems, but these typically require strong assumptions about the dynamics model and contacts to work reliably. To reduce assumptions and address this gap in humanoid safety, we present a procedure for training whole-body tracking policies in a safety-conditioned manner, allowing the robot to capably track a reference motion when far from obstacles, and minimally adjust its behavior to remain safe when obstacles are near. In experiments on highly-constrained scenes, we demonstrate a reduction in expected constraint violation magnitude of 97% across a suite of reference motions, and show successful transfer to collision-free motion tracking on hardware. Our findings extend to cases where we evaluate on collision geometry unseen in training, and with runtime-adjusted conservatism parameters. Broadly, results suggest that safety can be learned as a natural extension of motion tracking. Code and additional media are available at: https://amazon-far.github.io/safe_motion_tracking

## 参考
- https://arxiv.org/abs/2612.03087
