---
$id: ent_paper_du_xretarget_cross_robot_humanoid_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'XRetarget: Cross-Robot Humanoid Motion Retargeting via Transfer of Link Orientations and Foot-Contact Timing'
  zh: 'XRetarget: Cross-Robot Humanoid Motion Retargeting via Transfer of Link Orientations and Foot-Contact Timing'
  ko: 'XRetarget: Cross-Robot Humanoid Motion Retargeting via Transfer of Link Orientations and Foot-Contact Timing'
summary:
  en: Robot-to-robot motion retargeting adapts existing humanoid motions to robots with different body proportions and kinematic
    structures. Existing methods typically scale source keypoint positions by the relative robot sizes and fit the target
    pose to them through inverse kinematics. However, these positions depend on the source robot's link lengths and proportions,
    so fitting them can conflict with ...
  zh: XRetarget 是一种面向不同体型与运动学结构人形机器人的机器人间动作重定向方法，由 Yu Du、Huaijin Pi、Peng Zhang、Renjiao Yi、Ruizhen Hu、Shanshan Li 与 Kai Xu
    提出。其核心思路是迁移连杆朝向与足部接触时序，而非直接缩放源机器人关键点位置，再通过带硬约束的轨迹优化在目标机器人上实现这些参考。在六种人形机器人之间的 1020 次迁移中，该方法在几何有效性上优于五个基线，减少了足部滑移，并在相对 Unitree
    参考动作的根相对身体位置误差上取得最低值。
  ko: Robot-to-robot motion retargeting adapts existing humanoid motions to robots with different body proportions and kinematic
    structures. Existing methods typically scale source keypoint positions by the relative robot sizes and fit the target
    pose to them through inverse kinematics. However, these positions depend on the source robot's link lengths and proportions,
    so fitting them can conflict with ...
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
- motion_retargeting
- humanoid_robotics
- trajectory_optimization
- foot_contact
- inverse_kinematics
- cross_robot_transfer
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-21'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-21). Bibliographic metadata from arXiv API (2612.23821);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.23821 XRetarget: Cross-Robot Humanoid Motion Retargeting via Transfer of Link Orientations and Foot-Contact
    Timing'
  url: https://arxiv.org/abs/2612.23821
  date: '2026-12-15'
  accessed_at: '2026-12-21'
---

## 概述

机器人间动作重定向需要把已有的人形动作适配到体型比例和运动学结构不同的机器人上。现有方法通常按机器人尺寸比例缩放源关键点位置，再用逆运动学拟合目标姿态，但这些位置受源机器人连杆长度与比例影响，拟合时可能与目标机器人的几何约束冲突，导致穿地和自碰撞。XRetarget 的关键洞察是：连杆朝向提供姿态参考，而几何约束决定这些参考如何在目标机器人上实现。该方法迁移连杆朝向与足部接触时序以保留源姿态和支撑模式，并在硬性离地间隙、自碰撞与关节限位约束下通过轨迹优化拟合这些参考，使连杆位置与落脚点自适应目标机器人。作者在六种人形机器人之间进行了 1020 次迁移实验，并进一步训练跟踪策略、部署到实体 Unitree G1 上验证方法的通用性与有效性。

## 核心内容

### 问题背景
机器人间动作重定向旨在将现有人形动作适配到体型比例与运动学结构不同的机器人。现有方法多按相对机器人尺寸缩放源关键点位置，再通过逆运动学拟合目标姿态。然而这些位置依赖源机器人的连杆长度与比例，拟合过程可能与目标机器人的几何约束相冲突，进而引发穿地与自碰撞问题。

### 方法
XRetarget 的核心洞察是：连杆朝向提供姿态参考，几何约束则指导这些参考如何在目标机器人上实现。基于此，方法迁移两类信息：
- 连杆朝向：用于保留源动作的姿态；
- 足部接触时序：用于保留源动作的支撑模式。

这些参考在轨迹优化框架下被拟合，优化中施加硬性的离地间隙、自碰撞与关节限位约束，从而使连杆位置与落脚点能够自适应目标机器人，而非直接沿用缩放后的源位置。

### 实验设置与关键结果
- 在六种人形机器人之间共进行 1020 次迁移实验。
- 与五个基线相比，XRetarget 提升了几何有效性。
- 减少了足部滑移。
- 在相对 Unitree 整理参考动作的根相对身体位置误差上取得最低值。
- 进一步对来自不同机器人的重定向动作训练跟踪策略，并部署到实体 Unitree G1 上，验证了方法的通用性与有效性。

### 结论
以连杆朝向与足部接触时序作为迁移参考、并以几何约束引导轨迹优化的思路，能够在保持源姿态与支撑模式的同时，使目标机器人的连杆位置与落脚点自适应其自身几何条件，在几何有效性、足部滑移与身体位置误差等指标上均表现良好，并具备向实体机器人部署的可行性。

## Overview

Robot-to-robot motion retargeting adapts existing humanoid motions to robots with different body proportions and kinematic structures. Existing methods typically scale source keypoint positions by the relative robot sizes and fit the target pose to them through inverse kinematics. However, these positions depend on the source robot's link lengths and proportions, so fitting them can conflict with the target's geometric constraints, causing ground penetration and self-collision. Our key insight is that link orientations provide posture references, while geometric constraints guide how these references are realized on the target robot. Based on this insight, we introduce XRetarget, an orientation-based method for robot-to-robot motion retargeting. Specifically, we transfer link orientations and foot-contact timing to preserve the source posture and support pattern. These references are fitted by trajectory optimization under hard ground-clearance, self-collision, and joint-limit constraints, allowing link positions and footholds to adapt to the target robot. Across 1020 transfers among six humanoid robots, XRetarget improves geometric validity over five baselines, reduces foot skating, and achieves the lowest root-relative body-position error against Unitree's curated references. We further evaluate motions retargeted from different robots by training tracking policies and deploying them on a physical Unitree G1, demonstrating the generality and effectiveness of our method.

## 参考
- https://arxiv.org/abs/2612.23821
