---
$id: ent_paper_zhang_curry_a_vision_conditioned_res_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'CURRY: A Vision-Conditioned Residual Learning Framework for Agile Whole-Body Loco-Manipulation'
  zh: 'CURRY: A Vision-Conditioned Residual Learning Framework for Agile Whole-Body Loco-Manipulation'
  ko: 'CURRY: A Vision-Conditioned Residual Learning Framework for Agile Whole-Body Loco-Manipulation'
summary:
  en: Agile whole-body loco-manipulation requires a humanoid robot to use egocentric perception to time contact with objects
    while maintaining balance. Existing approaches often learn complete pixel-to-action policies through computationally expensive
    visual reinforcement learning or policy distillation, or compress visual feedback into low-frequency motion commands that
    may respond slowly during ...
  zh: CURRY 是一个面向人形机器人敏捷全身移动操作（loco-manipulation）的视觉条件残差学习框架，由 Zhixing Zhang、Yinhuai Wang、Zixuan Zhuang、Yansong Zhang、Qihan
    Zhao、Jiayang He、Koukou Luo、Ping Tan 提出。其核心思路是保留稳定的本体感知基础策略，仅学习依赖视觉的动作修正量，从而避免昂贵的像素到动作端到端视觉强化学习或低频运动指令压缩。框架在仿真中评估了 pick-and-place、catch-and-throw
    与 single-hand dribbling 三类任务，并将前两者部署到真实 Unitree G1 人形机器人上，以 224x224 深度观测实现 50 Hz 控制频率。
  ko: Agile whole-body loco-manipulation requires a humanoid robot to use egocentric perception to time contact with objects
    while maintaining balance. Existing approaches often learn complete pixel-to-action policies through computationally expensive
    visual reinforcement learning or policy distillation, or compress visual feedback into low-frequency motion commands that
    may respond slowly during ...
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
- residual_learning
- vision_conditioned_policy
- behavior_cloning
- depth_observation
- unitree_g1
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-07'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-07). Bibliographic metadata from arXiv API (2612.06923);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.06923 CURRY: A Vision-Conditioned Residual Learning Framework for Agile Whole-Body Loco-Manipulation'
  url: https://arxiv.org/abs/2612.06923
  date: '2026-12-04'
  accessed_at: '2026-12-07'
---

## 概述

CURRY 针对的是人形机器人敏捷全身移动操作中的核心矛盾：机器人需要借助第一视角感知把握与物体接触的时机，同时维持身体平衡。现有方法要么通过计算代价高昂的视觉强化学习或策略蒸馏直接学习完整的像素到动作策略，要么把视觉反馈压缩为低频运动指令，后者在动态交互中响应偏慢。CURRY 的做法是保留一个稳定的本体感知基础策略，只额外学习交互所需的、依赖视觉的动作修正。整个框架分三阶段训练：先训练无物体的基础策略以跟踪参考全身运动，再用特权物体状态训练具备物体感知的教师策略，最后在教师访问过的匹配状态下比较两个策略的动作差异，以行为克隆方式监督残差策略。残差策略从本体感知与第一视角深度观测预测动作修正，在仿真中的三类任务上验证，并将 pick-and-place 与 catch-and-throw 部署到真实 Unitree G1 上。

## 核心内容

### 问题背景

敏捷全身移动操作要求人形机器人利用第一视角（egocentric）感知把握与物体接触的时机，同时保持平衡。现有方法存在两类局限：一是通过计算代价高昂的视觉强化学习或策略蒸馏，直接学习完整的像素到动作策略；二是将视觉反馈压缩为低频运动指令，这类指令在动态交互过程中可能响应迟缓。CURRY 旨在绕开这两类做法的代价。

### 方法

CURRY 全称为 vision-Conditioned residUal leaRning fRamework，其核心设计是保留一个稳定的本体感知基础策略，仅学习交互所需的、依赖视觉的动作修正。训练分为三个阶段：

- **第一阶段**：训练一个无物体的基础策略，用于跟踪参考全身运动。
- **第二阶段**：训练一个具备物体感知的教师策略，借助特权物体状态学习交互技能。
- **第三阶段**：在教师访问过的匹配状态下分别查询两个策略，以二者的动作差异作为监督信号，通过行为克隆训练残差策略。

最终得到的残差策略从本体感知与第一视角深度观测中预测动作修正量。

### 实验设置

评估覆盖三类任务：pick-and-place、catch-and-throw 与 single-hand dribbling。三类任务均在仿真中评估；其中 pick-and-place 与 catch-and-throw 被成功部署到真实的 Unitree G1 人形机器人上。

### 关键结果

- 框架使用 224x224 的深度观测，实现 50 Hz 的控制频率，能够处理多样且高度动态的任务。
- 相较强基线方法，取得更高的任务成功率与更高的训练效率。

### 结论

通过将视觉相关学习限制为对稳定本体感知基础策略的残差修正，CURRY 在保持高频控制的同时获得了处理动态交互任务的能力，并在仿真与真实 Unitree G1 上验证了其有效性。

## Overview

Agile whole-body loco-manipulation requires a humanoid robot to use egocentric perception to time contact with objects while maintaining balance. Existing approaches often learn complete pixel-to-action policies through computationally expensive visual reinforcement learning or policy distillation, or compress visual feedback into low-frequency motion commands that may respond slowly during dynamic interactions. To address these limitations, we present CURRY: a vision-Conditioned residUal leaRning fRamework for agile whole-bodY loco-manipulation. It preserves a stable proprioceptive base policy and learns only the vision-dependent action corrections required for interaction. Our framework follows three stages. First, an object-free base policy is trained to track reference whole-body motions. Second, an object-aware teacher policy learns interaction skills using privileged object states. Third, the two policies are queried at matched teacher-visited states, and their action discrepancy is used to supervise a residual policy through behavior-cloning. The residual policy predicts action corrections from proprioception and egocentric depth observations. The proposed framework is evaluated on pick-and-place, catch-and-throw, and single-hand dribbling tasks. We evaluate all three tasks in simulation and successfully deploy pick-and-place and catch-and-throw on a real Unitree G1 humanoid. Experimental results demonstrate that our framework enables a control frequency at 50 Hz using 224x224 depth observations, allowing it to handle diverse and highly dynamic tasks. It further outperforms strong baselines, achieving higher task success rates and greater training efficiency.

## 参考
- https://arxiv.org/abs/2612.06923
