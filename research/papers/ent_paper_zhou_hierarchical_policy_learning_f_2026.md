---
$id: ent_paper_zhou_hierarchical_policy_learning_f_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'Hierarchical Policy Learning for Dexterous Manipulation: Status and Future'
  zh: 'Hierarchical Policy Learning for Dexterous Manipulation: Status and Future'
  ko: 'Hierarchical Policy Learning for Dexterous Manipulation: Status and Future'
summary:
  en: Modeled on the human hand, multi-fingered dexterous hands can directly reuse the tools and manipulation strategies designed
    for human hands, and are therefore regarded as the key end effector for general-purpose embodied manipulation, whether
    mounted on humanoid robots or on robot arms. In recent years, simulation-based reinforcement learning, learning from demonstration,
    and foundation models ...
  zh: 这是一篇关于多指灵巧手操作的分层策略学习综述，作者为 Yunsong Zhou、Kailin Li、Xiaosong Jia 等人。文章将灵巧操作系统划分为负责任务决策的 System 2、负责运动生成的 System 1 和负责接触执行的
    System 0 三层，梳理各层代表性方法、层间接口及训练数据支撑，并提出能力瓶颈正从上层任务理解下移至底层接触执行、接触数据将成为关键制约资源等观点。
  ko: Modeled on the human hand, multi-fingered dexterous hands can directly reuse the tools and manipulation strategies designed
    for human hands, and are therefore regarded as the key end effector for general-purpose embodied manipulation, whether
    mounted on humanoid robots or on robot arms. In recent years, simulation-based reinforcement learning, learning from demonstration,
    and foundation models ...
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
- dexterous_manipulation
- hierarchical_policy_learning
- survey
- contact_execution
- vision_language_action
- humanoid_robotics
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-21'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-21). Bibliographic metadata from arXiv API (2612.24999);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.24999 Hierarchical Policy Learning for Dexterous Manipulation: Status and Future'
  url: https://arxiv.org/abs/2612.24999
  date: '2026-12-15'
  accessed_at: '2026-12-21'
- id: src_002
  type: website
  title: Project page
  url: https://sage-physicalai.github.io/dexmanip_survey.github.io/
  accessed_at: '2026-12-21'
---

## 概述

多指灵巧手因可直接复用为人类手部设计的工具与操作策略，被视为通用具身操作的关键末端执行器，无论搭载于人形机器人还是机械臂。近年来，基于仿真的强化学习、示教学习以及 VLA 模型、WAM 等基础模型分别推动了灵巧操作的发展，但这些工作作用于系统的不同层级，既有综述很少从系统视角加以审视。本文据此将灵巧操作系统分为 System 2（任务决策）、System 1（运动生成）与 System 0（接触执行）三层，回顾各层代表性方法与相邻层之间的接口，并考察任务标注、运动轨迹与接触数据如何支撑各层训练。在此基础上，作者提出三点看法：系统应按职责与反馈回路结构分层，System 1 与 System 0 由交互反馈回路区分，System 2 与 System 1 由职责区分；灵巧操作的能力瓶颈正从上层任务理解下移至最底层的接触执行；接触数据将成为制约进一步进展的关键资源。最后，文章讨论了可复用接触执行层的构建及相应的数据与评测基础设施。

## 核心内容

### 研究背景与动机

多指灵巧手以人手为原型设计，能够直接复用为人类手部设计的工具和操作策略，因此被认为是通用具身操作的关键末端执行器，可安装于人形机器人或机械臂上。近年来，基于仿真的强化学习、示教学习，以及 vision-language-action（VLA）模型和 world action models（WAMs）等基础模型，各自推动了灵巧操作的发展。然而，这些工作作用于系统的不同层级，现有综述很少从系统视角对它们进行统一考察，本文即针对这一空白展开。

### 分层框架

本文将一个灵巧操作系统划分为三个层级：

- **System 2**：负责任务决策；
- **System 1**：负责运动生成；
- **System 0**：负责接触执行。

文章回顾了每一层的代表性方法，以及连接相邻层的接口，并进一步考察任务标注、运动轨迹和接触数据如何分别为各层的训练提供支撑。

### 三点核心观点

在分层梳理的基础上，作者提出以下三点看法：

- 灵巧操作系统应按职责与反馈回路结构进行分层：System 1 与 System 0 之间由交互反馈回路区分，System 2 与 System 1 之间由职责区分；
- 灵巧操作的能力瓶颈正在下移，从上层（System 2）的任务理解转向最底层（System 0）的接触执行；
- 接触数据将成为制约进一步进展的关键资源。

### 未来方向

文章最后讨论了可复用接触执行层的构建，以及与之配套的数据和评测基础设施，旨在为后续研究提供参考。

## Overview

Modeled on the human hand, multi-fingered dexterous hands can directly reuse the tools and manipulation strategies designed for human hands, and are therefore regarded as the key end effector for general-purpose embodied manipulation, whether mounted on humanoid robots or on robot arms. In recent years, simulation-based reinforcement learning, learning from demonstration, and foundation models such as vision-language-action (VLA) models and world action models (WAMs) have each driven the development of dexterous manipulation; however, these works act on different levels of the system, and existing surveys have rarely examined them from a system perspective. This survey divides a dexterous manipulation system into System~2 for task decision-making, System~1 for motion generation, and System~0 for contact execution. We review representative methods at each layer and the interfaces linking adjacent layers, then examine how task annotations, motion trajectories and contact data support training at each layer. On this basis, we put forward three views: a dexterous manipulation system should be layered by responsibility and feedback-loop structure, with System~1 and System~0 separated by the interaction-feedback loop and System~2 and System~1 separated by responsibility; the capability bottleneck of dexterous manipulation is moving down from task understanding at the upper layers to contact execution at the lowest layer; and contact data will become the key resource constraining further progress. Finally, we discuss the construction of a reusable contact-execution layer and the corresponding data and evaluation infrastructure, with the aim of informing future research.

## 参考
- https://arxiv.org/abs/2612.24999
- https://sage-physicalai.github.io/dexmanip_survey.github.io/
