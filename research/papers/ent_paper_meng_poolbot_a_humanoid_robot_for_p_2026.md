---
$id: ent_paper_meng_poolbot_a_humanoid_robot_for_p_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'PoolBot: A Humanoid Robot for Playing Complete Racks of Pool'
  zh: 'PoolBot: A Humanoid Robot for Playing Complete Racks of Pool'
  ko: 'PoolBot: A Humanoid Robot for Playing Complete Racks of Pool'
summary:
  en: 'Humanoid robots have made rapid progress in locomotion and whole-body control, but still struggle with tasks that combine
    moving around a scene with precise tool use. Pool is one such task: a small error in the cue ball''s launch direction
    makes the object ball miss the pocket, and before each shot the robot must walk to a spot from which it can strike without
    the cue touching the table or other ...'
  zh: PoolBot 是一个面向人形机器人打完整台球局面的分层框架，由 Haotian Meng、Ting Huang、Mingju Gao、Hao Tang 提出。该系统将具备执行感知的击球规划器与用于行走和击球的强化学习策略相结合，在仿真
    Unitree G1 上实现击球方向中位误差 0.10 度、速度中位误差 5 mm/s，并在 512 个留出随机布局中以 79.1% 的成功率清空全部八颗目标球。
  ko: 'Humanoid robots have made rapid progress in locomotion and whole-body control, but still struggle with tasks that combine
    moving around a scene with precise tool use. Pool is one such task: a small error in the cue ball''s launch direction
    makes the object ball miss the pocket, and before each shot the robot must walk to a spot from which it can strike without
    the cue touching the table or other ...'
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
- humanoid_robot
- billiards
- hierarchical_planning
- reinforcement_learning
- tool_use
- monte_carlo_simulation
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-07'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-07). Bibliographic metadata from arXiv API (2612.01696);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.01696 PoolBot: A Humanoid Robot for Playing Complete Racks of Pool'
  url: https://arxiv.org/abs/2612.01696
  date: '2026-12-01'
  accessed_at: '2026-12-07'
---

## 概述

人形机器人在运动与全身控制方面进展迅速，但在需要一边在场景中移动、一边精确使用工具的任务上仍显不足，台球正是这类任务的代表：母球出发方向上的微小误差就会导致目标球偏出袋口，而且每次击球前机器人都必须走到一个合适位置，使球杆既不碰到台面也不碰到其他球。为此，作者提出 PoolBot 分层框架，把执行感知的击球规划器与强化学习行走、击球策略整合起来。规划器负责决定下一杆的母球出发方向与速度，以及机器人击球时的基座位姿，只保留通过运动学可行性检查的候选，并用蒙特卡洛仿真在大于击球策略实际误差的扰动下对候选排序。目标条件行走策略将机器人移动到规划基座位姿，击球策略则以脚本化击球动作为基础、通过强化学习残差进行训练，用安装在前臂上的球杆执行指令击球。在仿真 Unitree G1 上，该系统在 512 个留出随机布局中有 79.1% 能清空全部八颗目标球，据作者所知这是首个能在击球之间行走、完成完整台球局的人形机器人系统。

## 核心内容

### 问题背景
人形机器人在 locomotion 与 whole-body control 上进步明显，但把“在场景中移动”和“精确使用工具”结合起来的任务仍然困难。台球是典型例子：母球出发方向的微小偏差就会让目标球错失袋口；同时每次击球前，机器人必须走到一个既能完成击球、又不会让球杆碰到台面或其他球的位置。这两点分别对应高精度工具操作与基座位姿选择的耦合难题。

### 方法
作者提出 PoolBot，一个分层框架，由三部分组成：

- **执行感知击球规划器**：决定下一杆的母球出发方向与速度，同时给出机器人击球时所处的基座位姿。规划器只保留通过运动学可行性检查的击球方案，并用蒙特卡洛仿真对候选排序，仿真中所用的出发误差大于击球策略自身的误差水平，从而使规划对执行误差具备鲁棒性。
- **目标条件行走策略**：将机器人移动到规划器给出的基座位姿。
- **击球策略**：以脚本化击球动作为基础，通过强化学习残差进行训练，用安装在前臂上的球杆执行指令的出发方向与速度。

### 实验设置
实验在仿真 Unitree G1 上进行。评估使用 512 个留出的随机球局布局，衡量指标包括击球策略的出发方向误差、速度误差，以及完整系统清空全部八颗目标球的比例。

### 关键结果
- 击球策略的出发方向误差中位数为 0.10 度，速度误差中位数为 5 mm/s。
- 完整系统在 512 个留出随机布局中，有 79.1% 能清空全部八颗目标球。
- 据作者所知，这是首个由人形机器人在击球之间行走、完成完整台球局的系统。

### 结论
PoolBot 表明，将执行感知的规划与强化学习行走、击球策略分层组合，可以让人形机器人在仿真中完成需要移动与精确工具操作相结合的完整台球任务。代码已公开于 https://github.com/Alice-in-oven/PoolBot。

## Overview

Humanoid robots have made rapid progress in locomotion and whole-body control, but still struggle with tasks that combine moving around a scene with precise tool use. Pool is one such task: a small error in the cue ball's launch direction makes the object ball miss the pocket, and before each shot the robot must walk to a spot from which it can strike without the cue touching the table or other balls. To address these challenges, we present PoolBot, a hierarchical framework that integrates an execution-aware shot planner with reinforcement learning (RL) policies for walking and striking. The planner determines the next shot, specified by the launch direction and speed of the cue ball, together with the base pose from which the robot plays it. It keeps only shots that pass a kinematic feasibility check and ranks them by Monte Carlo simulation under launch errors larger than those of the striking policy. A goal-conditioned walking policy moves the robot to the planned base pose, and a striking policy, trained as an RL residual on a scripted stroke, executes the commanded launch with a forearm-mounted cue. On a simulated Unitree G1, the striking policy achieves median launch errors of 0.10 degrees in direction and 5 mm/s in speed, and the full system clears all eight object balls in 79.1% of 512 held-out random layouts. To our knowledge, this is the first system in which a humanoid robot plays complete games of pool, walking between shots. Code: https://github.com/Alice-in-oven/PoolBot

## 参考
- https://arxiv.org/abs/2612.01696
