---
$id: ent_paper_zheng_counterfactual_residual_learni_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: Counterfactual Residual Learning for Arm-Induced Dynamic Coupling in Wheeled Bipedal Robots
  zh: Counterfactual Residual Learning for Arm-Induced Dynamic Coupling in Wheeled Bipedal Robots
  ko: Counterfactual Residual Learning for Arm-Induced Dynamic Coupling in Wheeled Bipedal Robots
summary:
  en: Wheeled bipedal robots enable more agile and efficient loco-manipulation than purely legged robots. However, due to
    their inherently unstable dynamics, arm-induced dynamic coupling readily degrades both locomotion tracking accuracy and
    body stability. We propose counterfactual residual learning (CRL), a hierarchical whole-body control framework that augments
    existing nominal locomotion and ...
  zh: 本文提出反事实残差学习（CRL）框架，用于解决轮式双足机器人因手臂运动引发的动态耦合问题。该方法由 Runze Zheng、Wei Zhu 和 Mitsuhiro Hayashibe 提出，采用分层全身控制思路，在既有名义运动与操作控制器之上学习残差策略，仅通过轮扭矩修正进行补偿，而不改变预设的手臂与腿部关节指令。在
    Genesis 中训练并零样本迁移至 MuJoCo 后，该策略相对名义模型预测控制器将质心速度 RMSE 降低 85.3%、世界坐标系末端执行器 RMSE 降低 58.9%。
  ko: Wheeled bipedal robots enable more agile and efficient loco-manipulation than purely legged robots. However, due to
    their inherently unstable dynamics, arm-induced dynamic coupling readily degrades both locomotion tracking accuracy and
    body stability. We propose counterfactual residual learning (CRL), a hierarchical whole-body control framework that augments
    existing nominal locomotion and ...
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
- wheeled_bipedal_robot
- whole_body_control
- residual_learning
- counterfactual_learning
- loco_manipulation
- sim_to_sim_transfer
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-28'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-28). Bibliographic metadata from arXiv API (2612.34182);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: arXiv:2612.34182 Counterfactual Residual Learning for Arm-Induced Dynamic Coupling in Wheeled Bipedal Robots
  url: https://arxiv.org/abs/2612.34182
  date: '2026-12-21'
  accessed_at: '2026-12-28'
---

## 概述

轮式双足机器人兼具轮式移动的高效性与双足结构的灵活性，但其动力学本身不稳定，手臂运动带来的动态耦合会同时损害运动跟踪精度与机体稳定性。作者没有端到端训练完整控制栈，而是提出反事实残差学习（CRL），在现有名义运动与操作控制器之上叠加一个学习到的残差策略，该策略只输出轮扭矩修正，保持手臂和腿部关节指令不变。与依赖整体任务跟踪误差的传统残差强化学习不同，CRL 的反事实训练让策略去对齐“手臂活动机器人”与“手臂静止参考副本”在相同指令和名义控制器下的闭环响应，从而把手臂引发的耦合从名义跟踪误差中分离出来，并降低对特定名义控制器的依赖。策略在 Genesis 仿真器中训练，零样本迁移到独立的 MuJoCo 仿真器，在 36 个测试用例上相对名义模型预测控制器将质心速度 RMSE 降低 85.3%、世界坐标系末端执行器 RMSE 降低 58.9%，并可复用于六个未见过的名义控制器。

## 核心内容

### 问题背景
轮式双足机器人相比纯腿式机器人能够实现更敏捷、更高效的运动-操作一体化，但其动力学天然不稳定。手臂运动引起的动态耦合会显著降低运动跟踪精度并影响机体稳定性，因此需要在控制层面加以补偿。

### 方法：反事实残差学习（CRL）
- **分层全身控制框架**：不端到端训练完整控制栈，而是在已有的名义运动控制器与操作控制器之上增加一个学习到的残差策略。
- **仅修正轮扭矩**：残差策略只通过轮扭矩修正来补偿手臂引发的动态耦合，预设的手臂与腿部关节指令保持不变。
- **反事实训练信号**：不同于由整体任务跟踪误差驱动的传统残差强化学习，CRL 奖励策略使“手臂活动机器人”的闭环响应与“手臂静止的匹配参考副本”在相同指令和相同名义控制器下保持一致。
- **设计动机**：该对齐目标将手臂引发的耦合与名义跟踪误差分离开来，并减少策略对某一特定名义控制器的依赖。

### 实验设置
- 训练环境：Genesis 仿真器。
- 迁移测试：零样本迁移至独立的 MuJoCo 仿真器。
- 评估规模：36 个测试用例。
- 对比基线：名义模型预测控制器（MPC）。
- 复用性测试：与六个未见过的名义控制器配合使用。

### 关键结果
- 相对名义模型预测控制器，质心（CoM）速度 RMSE 降低 85.3%。
- 世界坐标系末端执行器 RMSE 降低 58.9%。
- 策略可复用于六个未见过的名义控制器。

### 结论
CRL 通过反事实对齐的方式学习轮扭矩残差，在不改动手臂与腿部关节指令的前提下有效抑制手臂引发的动态耦合，并在跨仿真器零样本迁移与多种名义控制器复用场景下表现出良好的泛化性。

## Overview

Wheeled bipedal robots enable more agile and efficient loco-manipulation than purely legged robots. However, due to their inherently unstable dynamics, arm-induced dynamic coupling readily degrades both locomotion tracking accuracy and body stability. We propose counterfactual residual learning (CRL), a hierarchical whole-body control framework that augments existing nominal locomotion and manipulation controllers instead of training a full control stack end to end. The learned residual policy compensates for arm-induced dynamic coupling solely through wheel-torque corrections, leaving prescribed arm and leg joint commands unchanged. Unlike conventional residual reinforcement learning driven by overall task-tracking errors, counterfactual training rewards the policy for aligning the closed-loop response of the arm-active robot with that of a matched arm-static reference replica under the same commands and nominal controller. This isolates arm-induced coupling from nominal tracking errors and reduces dependence on a specific nominal controller. Trained in the Genesis simulator and transferred zero-shot to an independent MuJoCo simulator, the policy reduces center-of-mass (CoM) velocity root-mean-square error (RMSE) by 85.3% and world-frame end-effector RMSE by 58.9% relative to a nominal model predictive controller across 36 test cases. Reused with six unseen nominal controllers

## 参考
- https://arxiv.org/abs/2612.34182
