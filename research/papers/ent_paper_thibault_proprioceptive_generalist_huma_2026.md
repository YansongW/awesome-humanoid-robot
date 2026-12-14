---
$id: ent_paper_thibault_proprioceptive_generalist_huma_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: Proprioceptive Generalist Humanoid Skateboarding Trick Lines Distilled from Reference-Free Specialist RL Trick Policies
  zh: Proprioceptive Generalist Humanoid Skateboarding Trick Lines Distilled from Reference-Free Specialist RL Trick Policies
  ko: Proprioceptive Generalist Humanoid Skateboarding Trick Lines Distilled from Reference-Free Specialist RL Trick Policies
summary:
  en: Whole-body loco-manipulation for humanoid robots is becoming more complex with the advancement of the technical skills
    that can be produced. Performing skateboard tricks is one case where the robot must manipulate a skateboard, which is
    articulated and unactuated, with the feet through a series of unilateral contacts while maintaining balance. However,
    complex trick like those performed by human ...
  zh: 本文由 William Thibault、William Melek 和 Katja Mombaur 提出一套用于人形机器人完成滑板技巧序列（trick lines）的流程。该流程先用无参考（reference-free）的强化学习方法，借助状态机与接触阶段奖励训练出
    ollie、kickflip、pop shove-it 和 manual 等专项策略，再通过行为克隆与 DAgger 的 Teacher-Student 蒸馏，将其整合为仅依赖本体感知的通用策略。作者在 MuJoCo 高保真仿真中于 Unitree
    G1 机器人上演示了单项技巧与连续技巧序列，并将因果 Transformer 通用策略与不同历史窗口的 history-MLP 及顺序执行的专项策略参考进行了对比。
  ko: Whole-body loco-manipulation for humanoid robots is becoming more complex with the advancement of the technical skills
    that can be produced. Performing skateboard tricks is one case where the robot must manipulate a skateboard, which is
    articulated and unactuated, with the feet through a series of unilateral contacts while maintaining balance. However,
    complex trick like those performed by human ...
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
- skateboarding
- reinforcement_learning
- teacher_student_distillation
- loco_manipulation
- mujoco_simulation
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-14'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-14). Bibliographic metadata from arXiv API (2612.13867);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: arXiv:2612.13867 Proprioceptive Generalist Humanoid Skateboarding Trick Lines Distilled from Reference-Free Specialist
    RL Trick Policies
  url: https://arxiv.org/abs/2612.13867
  date: '2026-12-08'
  accessed_at: '2026-12-14'
---

## 概述

人形机器人全身运动-操作能力正随技能复杂度提升而不断扩展，而滑板技巧要求机器人用双脚通过一系列单边接触操控一块有铰接、无驱动的滑板并保持平衡，连续串联的技巧序列仍是活跃的研究课题。本文构建了一条完整流水线：先以无参考方式、结合状态机与接触阶段奖励训练出 ollie、kickflip、pop shove-it 和 manual 的专项强化学习策略，再经行为克隆与 DAgger 的 Teacher-Student 蒸馏，得到可支撑技巧序列骑行的本体感知通用策略。作者提出的因果 Transformer 通用策略与多种历史窗口的 history-MLP 以及顺序执行的专项策略参考进行了比较，并在高保真 MuJoCo 仿真中于 Unitree G1 机器人上展示了单项技巧与技巧序列。

## 核心内容

### 问题背景
人形机器人的全身运动-操作（loco-manipulation）技能日益复杂。滑板技巧是一个典型难点：机器人需用双脚通过一系列单边接触操控一块有铰接、无驱动的滑板，同时维持自身平衡。相比人类滑板者，在机器人上实现复杂技巧——尤其是连续串联的技巧序列（trick lines）——仍是尚未解决的问题。

### 方法
本文提出一条两阶段流水线：

- **专项策略训练（无参考）**：采用无参考（reference-free）的强化学习方法，结合状态机与接触阶段奖励（contact stage rewards），分别训练 ollie、kickflip、pop shove-it 和 manual 四类专项策略，涵盖空中与地面技巧。
- **Teacher-Student 蒸馏**：在专项策略基础上，使用行为克隆与 DAgger 进行蒸馏，将各项技巧整合为一个仅依赖本体感知（proprioceptive）的通用策略，使其能够骑行并串联技巧序列。
- **通用策略架构**：提出因果 Transformer（causal transformer）通用策略，并与 history-MLP（多层感知机）在不同历史窗口长度下进行对比，同时以顺序执行的专项策略作为参考基线。

### 实验设置
实验基于详细建模与高保真 MuJoCo 仿真，在 Unitree G1 人形机器人上开展，演示了单项技巧以及连续技巧序列。

### 关键结果与结论
仿真中成功演示了 ollie、kickflip、pop shove-it、manual 等技巧及其串联形成的技巧序列。因果 Transformer 通用策略与不同历史窗口的 history-MLP 及顺序专项策略参考进行了对比评估。该工作表明，无参考专项 RL 训练加 Teacher-Student 蒸馏的流水线可用于构建本体感知的滑板技巧通用策略，并支撑连续技巧序列的执行。

## Overview

Whole-body loco-manipulation for humanoid robots is becoming more complex with the advancement of the technical skills that can be produced. Performing skateboard tricks is one case where the robot must manipulate a skateboard, which is articulated and unactuated, with the feet through a series of unilateral contacts while maintaining balance. However, complex trick like those performed by human skateboarders on humanoid robots remains an active area of study, particularly for continuous, chained trick sequences. This work develops a pipeline for performing airborne and ground-based skateboard trick sequences, otherwise known as trick lines. The pipeline consists of a reference-free approach to teaching specialist reinforcement learning (RL) policies for ollies, kickflips, pop shove-its and manuals using a state machine and contact stage rewards approach, followed by a Teacher-Student distillation stage with behaviour cloning and DAgger to distill the tricks into a proprioceptive generalist policy that facilitates riding the trick lines. The proposed causal transformer generalist is compared with a history-multilayer perceptron (history-MLP) for a variety of history windows as well as a sequenced specialist reference. Using detailed modelling and high-fidelity MuJoCo simulations, both the tricks and trick lines are demonstrated on the Unitree G1 robot.

## 参考
- https://arxiv.org/abs/2612.13867
