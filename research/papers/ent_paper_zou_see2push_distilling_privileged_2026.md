---
$id: ent_paper_zou_see2push_distilling_privileged_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'See2Push: Distilling Privileged Policies into Point-Cloud Policies for Non-Prehensile Loco-Manipulation'
  zh: 'See2Push: Distilling Privileged Policies into Point-Cloud Policies for Non-Prehensile Loco-Manipulation'
  ko: 'See2Push: Distilling Privileged Policies into Point-Cloud Policies for Non-Prehensile Loco-Manipulation'
summary:
  en: Goal-directed object rearrangement through non-prehensile loco-manipulation requires learning effective contact interactions
    across objects with diverse geometries. While existing state-based policies have demonstrated promising performance in
    this task, they require reliable object state estimation during deployment. To address these challenges, we present See2Push,
    a framework for learning ...
  zh: See2Push 是一个面向四足移动操作机器人的非抓取式移动操作（loco-manipulation）框架，由 Minghao Zou、Xun Tu 与 Karthik Desingh 提出，旨在仅依靠机载深度相机点云观测完成目标导向的物体重排。该方法先用基于性能采样的接触重置策略训练特权教师策略，再将其蒸馏为以自我中心点云为输入的学生策略，并同时用教师预测动作与潜在物体表征进行监督。仿真中在
    Boston Dynamics Spot 加装机械臂的平台上对十种不同几何物体（刚性、轮式、铰接旋转类）进行评估，结果显示接触重置策略提升了教师训练的样本效率，而引入潜在物体表征监督使学生在 5 cm 位置与 $5^\circ$ 偏航容差下的平均成功率较仅动作蒸馏提升
    13.5%。
  ko: Goal-directed object rearrangement through non-prehensile loco-manipulation requires learning effective contact interactions
    across objects with diverse geometries. While existing state-based policies have demonstrated promising performance in
    this task, they require reliable object state estimation during deployment. To address these challenges, we present See2Push,
    a framework for learning ...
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
- non_preprehensile_manipulation
- point_cloud_policy
- policy_distillation
- quadruped_robot
- reinforcement_learning
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-21'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-21). Bibliographic metadata from arXiv API (2612.23528);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.23528 See2Push: Distilling Privileged Policies into Point-Cloud Policies for Non-Prehensile Loco-Manipulation'
  url: https://arxiv.org/abs/2612.23528
  date: '2026-12-15'
  accessed_at: '2026-12-21'
- id: src_002
  type: website
  title: Project page
  url: https://rpm-lab-umn.github.io/see2push/
  accessed_at: '2026-12-21'
---

## 概述

非抓取式移动操作要求机器人在物体几何形状各异的情况下学会有效的接触交互，而现有基于状态的策略在部署时依赖可靠的物体状态估计，这成为实际应用的瓶颈。See2Push 针对这一问题，提出用机载传感获取的点云直接学习策略：先通过强化学习训练特权教师策略，其接触重置策略将近距离重置与广域重置相结合，并依据性能进行采样以提升样本效率；随后把教师策略蒸馏为以机载相机深度观测为输入的自我中心点云学生策略。学生策略同时接受教师预测动作与潜在物体表征两路监督。作者在仿真中搭建了配备机械臂的 Boston Dynamics Spot，并在十种几何各异的物体上进行评估，涵盖刚性、轮式与铰接旋转三类。结果表明，接触重置策略在三类物体上均比其他探索基线更高效，而潜在物体表征监督相比仅动作蒸馏将平均成功率提高了 13.5%。

## 核心内容

### 问题背景

通过非抓取式移动操作实现目标导向的物体重排，需要机器人针对几何形状多样的物体学习有效的接触交互。已有的基于状态的策略在该任务上表现可观，但在部署阶段依赖可靠的物体状态估计，这限制了其在真实场景中的可用性。See2Push 的目标是让四足移动操作机器人仅凭机载传感（深度相机点云）学习此类策略。

### 方法

- **特权教师策略训练**：使用强化学习训练教师策略，采用接触重置策略（contact-reset strategy），将近距离重置（proximal resets）与广域重置（broad resets）结合，并通过基于性能的采样（performance-based sampling）提升样本效率。
- **学生策略蒸馏**：将教师策略蒸馏为以自我中心（egocentric）点云为输入的学生策略，输入来自机载相机的深度观测。
- **双重监督**：学生策略同时接受教师预测动作与教师潜在物体表征（latent object representation）的监督。

### 实验设置

- 平台：仿真中的 Boston Dynamics Spot，配备机械臂。
- 物体：十种几何形状各异的物体，覆盖刚性（rigid）、轮式（wheeled）与铰接旋转（articulated swivel）三类。
- 评估容差：位置容差 5 cm，偏航容差 $5^\circ$。

### 关键结果

- 与其它探索基线相比，所提出的接触重置策略在全部三类物体上均提升了教师训练阶段的样本效率。
- 在位置与偏航容差分别为 5 cm 和 $5^\circ$ 的条件下，引入教师潜在物体表征监督使学生策略的成功率相比仅动作蒸馏（action-only distillation）平均提升 13.5%（跨物体类别平均）。

### 结论

See2Push 表明，借助接触重置策略提升教师训练效率、再通过动作与潜在物体表征双重监督蒸馏出点云学生策略，可使四足移动操作机器人仅依靠机载深度观测完成非抓取式物体重排任务。

## Overview

Goal-directed object rearrangement through non-prehensile loco-manipulation requires learning effective contact interactions across objects with diverse geometries. While existing state-based policies have demonstrated promising performance in this task, they require reliable object state estimation during deployment. To address these challenges, we present See2Push, a framework for learning point cloud-based non-prehensile loco-manipulation policies for a quadrupedal mobile manipulator using onboard sensing. We first train a privileged teacher policy through reinforcement learning using a contact-reset strategy that combines proximal and broad resets through performance-based sampling to improve sample efficiency. We then distill the teacher policy into an egocentric, point cloud-based student policy operating on depth observations from onboard cameras. The student receives supervision from both the teacher's predicted actions and latent object representation. We evaluate See2Push in simulation using a Boston Dynamics Spot equipped with an arm across ten objects with distinct geometries, spanning rigid, wheeled, and articulated swivel categories. Our simulation results demonstrate that the proposed contact-reset strategy improves sample efficiency during teacher training across all three object categories compared with other exploration baselines. Furthermore, incorporating supervision from the teacher's latent object representation improves the student's success rate by 13.5% over action-only distillation, averaged across object categories under position and yaw tolerances of 5 cm and $5^\circ$, respectively.

## 参考
- https://arxiv.org/abs/2612.23528
- https://rpm-lab-umn.github.io/see2push/
