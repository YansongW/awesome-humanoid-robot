---
$id: ent_paper_lee_pine_learning_humanoid_state_e_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'PINE: Learning Humanoid State Estimation from Collocation Points under Physical Constraints'
  zh: 'PINE: Learning Humanoid State Estimation from Collocation Points under Physical Constraints'
  ko: 'PINE: Learning Humanoid State Estimation from Collocation Points under Physical Constraints'
summary:
  en: Estimating a humanoid robot's orientation, velocity, and position from proprioceptive measurements remains challenging
    due to accumulated inertial errors and changing contact conditions. Existing learning-based estimators generally require
    recorded motion data for training, even without ground-truth state supervision. To eliminate this dependency, we propose
    PINE (Physics-Informed Neural ...
  zh: PINE（Physics-Informed Neural Estimation）是由 Seokju Lee、Jeongtae Lee、Jeonghyeok Lim、Dongil Park 与 Kyung-Soo Kim 提出的人形机器人状态估计框架，其核心特点是不依赖任何录制的运动轨迹数据，仅通过物理约束进行训练。该方法从机器人模型生成独立的配点（collocation
    points），并借助 IMU 运动学一致性与物理接触约束学习状态修正量，在推理阶段将解析 IMU 传播与学习到的修正量结合，递归估计机器人的姿态、速度与位置。在 26 段真实 Unitree G1 记录上，PINE 取得 1.09 m
    的平均绝对轨迹误差与 3.6° 的旋转误差，轨迹误差较此前最佳方法降低 49%。
  ko: Estimating a humanoid robot's orientation, velocity, and position from proprioceptive measurements remains challenging
    due to accumulated inertial errors and changing contact conditions. Existing learning-based estimators generally require
    recorded motion data for training, even without ground-truth state supervision. To eliminate this dependency, we propose
    PINE (Physics-Informed Neural ...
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
- humanoid_state_estimation
- physics_informed_learning
- proprioceptive_sensing
- imu_kinematics
- contact_constraints
- unitree_g1
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-14'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-14). Bibliographic metadata from arXiv API (2612.18951);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.18951 PINE: Learning Humanoid State Estimation from Collocation Points under Physical Constraints'
  url: https://arxiv.org/abs/2612.18951
  date: '2026-12-11'
  accessed_at: '2026-12-14'
---

## 概述

从本体感知测量中估计人形机器人的姿态、速度与位置，长期受惯性误差累积与接触条件变化困扰。现有基于学习的状态估计器通常需要录制运动数据用于训练，即便没有真值状态监督也是如此。PINE 通过从机器人模型生成独立配点、并施加 IMU 运动学一致性与物理接触约束来学习状态修正，从而摆脱了对运动轨迹的依赖。推理时，PINE 将解析 IMU 传播与学习到的修正量结合，仅使用 IMU 与关节传感器测量即可递归输出姿态、速度与位置。在 26 段真实 Unitree G1 记录上，其平均绝对轨迹误差为 1.09 m、旋转误差为 3.6°，轨迹误差相比此前最佳方法降低 49%；在三个未见过的仿真任务上，平均位置误差与速度误差分别为 0.083 m 和 0.056 m/s，两项指标均优于所评估的基线方法。

## 核心内容

### 问题背景
人形机器人仅依靠本体感知测量来估计自身姿态、速度与位置仍然困难，主要原因是惯性误差会随时间累积，且接触条件不断变化。已有的基于学习的状态估计器一般需要录制运动数据用于训练，即使在没有真值状态监督的情况下也依然如此，这构成了对运动轨迹数据的依赖。

### 方法
PINE（Physics-Informed Neural Estimation）是一个从物理约束出发训练的人形状态估计框架，训练过程不需要运动轨迹。其做法包括：
- 从机器人模型生成独立的配点（collocation points）；
- 通过强制满足 IMU 运动学一致性与物理接触约束来学习状态修正量；
- 推理阶段将解析 IMU 传播与学习到的修正量相结合，仅使用 IMU 与关节传感器测量，递归估计机器人的姿态、速度与位置。

### 实验设置与关键结果
- 真实数据：在 26 段真实 Unitree G1 记录上评估，PINE 的平均绝对轨迹误差为 1.09 m，旋转误差为 3.6°，轨迹误差相比表现最佳的此前方法降低 49%。
- 仿真任务：在三个未见过的仿真任务上，PINE 的平均位置误差为 0.083 m，平均速度误差为 0.056 m/s，两项指标均优于所评估的基线方法。

### 结论
结果表明，物理信息驱动的学习能够在没有录制运动轨迹的情况下，跨多种运动实现准确的人形机器人状态估计。

## Overview

Estimating a humanoid robot's orientation, velocity, and position from proprioceptive measurements remains challenging due to accumulated inertial errors and changing contact conditions. Existing learning-based estimators generally require recorded motion data for training, even without ground-truth state supervision. To eliminate this dependency, we propose PINE (Physics-Informed Neural Estimation), a humanoid state estimation framework trained from physical constraints without motion trajectories. PINE generates independent collocation points from a robot model and learns state corrections by enforcing IMU kinematic consistency and physical contact constraints. During inference, PINE combines analytical IMU propagation with learned corrections to recursively estimate the robot's orientation, velocity, and position using only IMU and joint sensor measurements. On 26 real-world Unitree G1 recordings, PINE achieves a mean absolute trajectory error of 1.09 m and a rotation error of 3.6$^\circ$, reducing trajectory error by 49\% compared with the best-performing prior method. On three unseen simulation tasks, PINE achieves mean position and velocity errors of 0.083 m and 0.056 m/s, respectively, outperforming the evaluated baselines on both metrics. These results show that physics-informed learning can achieve accurate humanoid state estimation across diverse motions without recorded motion trajectories.

## 参考
- https://arxiv.org/abs/2612.18951
