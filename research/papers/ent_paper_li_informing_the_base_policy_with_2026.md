---
$id: ent_paper_li_informing_the_base_policy_with_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: Informing the Base Policy with Manipulator State for Coordinated Quadrupedal Loco-Manipulation
  zh: Informing the Base Policy with Manipulator State for Coordinated Quadrupedal Loco-Manipulation
  ko: Informing the Base Policy with Manipulator State for Coordinated Quadrupedal Loco-Manipulation
summary:
  en: 'Loco-manipulation policy learning for quadrupedal manipulators is an important yet challenging problem that requires
    whole-body coordination. A common learning-based paradigm is hierarchical: a base policy is trained for locomotion and
    paired with an arm controller, on top of which a higher-level policy generates base and manipulator commands. Such a base
    policy tracks only its own motion command ...'
  zh: 针对四足机械臂的全身协调运动-操作（loco-manipulation）问题，作者提出在分层学习框架中向基础运动策略注入机械臂状态信息。具体包括一个紧凑的五维“臂到基座”消息（剩余末端执行器位移、其幅值以及机械臂可操作度）和一项分级可操作度奖励。在命令跟踪实验中，该方法实现了更准确的末端执行器跟踪与更好的基座命令跟踪；在动态物体抓取基准上，仅替换
    DQ-Net 的基础策略即可使基于视觉的策略抓取成功率平均提升 17.68%。
  ko: 'Loco-manipulation policy learning for quadrupedal manipulators is an important yet challenging problem that requires
    whole-body coordination. A common learning-based paradigm is hierarchical: a base policy is trained for locomotion and
    paired with an arm controller, on top of which a higher-level policy generates base and manipulator commands. Such a base
    policy tracks only its own motion command ...'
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
- loco_manipulation
- quadrupedal_robot
- hierarchical_policy
- whole_body_coordination
- manipulability
- object_grasping
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-14'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-14). Bibliographic metadata from arXiv API (2612.16279);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: arXiv:2612.16279 Informing the Base Policy with Manipulator State for Coordinated Quadrupedal Loco-Manipulation
  url: https://arxiv.org/abs/2612.16279
  date: '2026-12-10'
  accessed_at: '2026-12-14'
---

## 概述

四足机械臂的运动-操作需要全身协调，而常见的分层范式存在一个结构性缺陷：基础运动策略只跟踪自身的运动命令，对机械臂状态感知有限，从而制约了整体协调能力。作者从两个互补角度解决这一问题：一是设计一个五维的臂到基座消息，包含剩余末端执行器位移、位移幅值以及机械臂可操作度，用以告知基座机械臂还需完成什么以及完成能力如何；二是引入相对于固定参考定义的分级可操作度奖励，惩罚低能力臂构型，使基座有动力利用上述信息。实验表明，被“告知”的基础策略在全身协调上优于现有方法，末端执行器跟踪显著更准，基座命令跟踪也有所改善。在动态物体抓取基准上，仅将 DQ-Net 的基础策略替换为该策略，基于视觉的策略抓取成功率在四个难度等级上平均提升 17.68%。消融实验证实两个组件互补，真实世界实验也验证了方法的有效性。

## 核心内容

### 问题背景

四足机械臂的运动-操作策略学习是一个重要但困难的问题，需要全身协调。常见的学习范式是分层的：先训练一个用于运动的基础策略，与机械臂控制器配对，再在其上叠加一个高层策略来生成基座与机械臂命令。这类基础策略只跟踪自身的运动命令，对机械臂状态的感知有限，因而限制了全身协调能力。

### 方法

作者提出从两个互补角度向基础策略注入机械臂状态：

- **紧凑的五维臂到基座消息**：包含剩余末端执行器位移、该位移的幅值，以及机械臂的可操作度。该消息向基座传达机械臂仍需完成的任务以及其完成能力。
- **分级可操作度奖励**：相对于一个固定参考定义，对低能力的机械臂构型施加惩罚，从而激励基座依据上述信息采取行动。

### 实验设置与关键结果

- **命令跟踪实验**：被注入机械臂状态的基础策略相比现有方法展现出更好的全身协调，末端执行器跟踪精度显著提高，基座命令跟踪也有所改善。
- **动态物体抓取基准**：仅将当前最优方法 DQ-Net 的基础策略替换为所提出的基础策略，基于视觉的策略抓取成功率在四个难度等级上平均提升 17.68%。
- **消融研究**：证实上述两个组件是互补的。
- **真实世界实验**：验证了方法的有效性。

### 结论

向基础运动策略提供机械臂状态信息（五维臂到基座消息与分级可操作度奖励）能够有效改善四足机械臂的全身协调，并在抓取任务中带来显著的性能提升。

## Overview

Loco-manipulation policy learning for quadrupedal manipulators is an important yet challenging problem that requires whole-body coordination. A common learning-based paradigm is hierarchical: a base policy is trained for locomotion and paired with an arm controller, on top of which a higher-level policy generates base and manipulator commands. Such a base policy tracks only its own motion command and has limited awareness of the manipulator state, which limits whole-body coordination. We propose to inform the base policy with the manipulator state from two complementary perspectives: (i) a compact five-dimensional arm-to-base message, comprising the remaining end-effector displacement, its magnitude, and the arm's manipulability, which tells the base what the arm still needs to do and how well it can do it; and (ii) a graded manipulability reward, defined relative to a fixed reference, which penalizes low-capability arm configurations and gives the base an incentive to act on this information. In command-tracking experiments, the informed base policy yields better whole-body coordination than existing methods, with substantially more accurate end-effector tracking and improved base command tracking. On the dynamic object grasping benchmark, replacing only the base policy of the state-of-the-art method DQ-Net with the informed one raises the grasp success rate of the vision-based policy by 17.68%, averaged over four difficulty levels. Ablation studies confirm that the two components are complementary, and real-world experiments validate the effectiveness of our method.

## 参考
- https://arxiv.org/abs/2612.16279
