---
$id: ent_paper_li_latent_safety_filtering_for_hu_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: Latent Safety Filtering for Humanoid Locomotion Using Hamilton-Jacobi Reachability
  zh: Latent Safety Filtering for Humanoid Locomotion Using Hamilton-Jacobi Reachability
  ko: Latent Safety Filtering for Humanoid Locomotion Using Hamilton-Jacobi Reachability
summary:
  en: Safe locomotion remains a challenge for humanoid robots navigating environments with obstacles. Although learning-based
    locomotion controllers enable effective velocity tracking, they do not necessarily ensure navigation safety. This project
    develops a learning-based safety filtering framework to reduce collisions while maintaining the velocity-tracking capabilities
    of a nominal locomotion ...
  zh: 该工作提出一种基于学习的 latent 安全过滤框架，用于降低人形机器人在有障碍环境中的碰撞风险，同时保留标称运动控制器的速度跟踪能力。过滤器以视觉观测、LiDAR 点云和标称速度指令为输入，输出安全速度指令，其理论基础为 Hamilton-Jacobi
    可达性，并采用 actor-critic 算法训练：actor 估计最安全策略，critic 评估该策略在不同状态下的安全性。作者对比了基于视觉、基于 LiDAR 和融合多模态的安全过滤器，并在 Unitree G1 人形机器人上完成部署验证。
  ko: Safe locomotion remains a challenge for humanoid robots navigating environments with obstacles. Although learning-based
    locomotion controllers enable effective velocity tracking, they do not necessarily ensure navigation safety. This project
    develops a learning-based safety filtering framework to reduce collisions while maintaining the velocity-tracking capabilities
    of a nominal locomotion ...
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
- humanoid_locomotion
- safety_filtering
- hamilton_jacobi_reachability
- multimodal_sensing
- actor_critic
- sim_to_real
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-11-30'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-11-30). Bibliographic metadata from arXiv API (2611.36684);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: arXiv:2611.36684 Latent Safety Filtering for Humanoid Locomotion Using Hamilton-Jacobi Reachability
  url: https://arxiv.org/abs/2611.36684
  date: '2026-11-26'
  accessed_at: '2026-11-30'
---

## 概述

人形机器人在障碍环境中的安全行走仍具挑战性：基于学习的运动控制器虽能有效跟踪速度指令，却无法保证导航安全。为此，作者构建了一个学习型安全过滤框架，将视觉观测、LiDAR 点云与标称速度指令映射为安全速度指令，从而在保留原控制器速度跟踪能力的前提下减少碰撞。该过滤器建立在 Hamilton-Jacobi 可达性之上，并用 actor-critic 算法训练，其中 actor 负责估计最安全策略，critic 负责评估该策略在各状态下的安全性。实验比较了视觉、LiDAR 与多模态三类安全过滤器，结果显示多模态融合在导航成功率、碰撞率和最小障碍距离上表现最佳。作者还利用物理演示采集的轨迹对过滤器进行微调，并在 Unitree G1 人形机器人上部署了该框架。

## 核心内容

### 问题背景

人形机器人在含障碍环境中导航时，安全行走仍是难题。基于学习的运动控制器能够较好地跟踪速度指令，但并不必然保证导航安全，碰撞风险依然存在。本工作旨在不牺牲标称控制器速度跟踪能力的前提下，通过安全过滤降低碰撞。

### 方法

- 提出一个基于学习的安全过滤框架，输入为视觉观测、LiDAR 点云以及标称速度指令，输出为安全速度指令。
- 过滤器的理论基础是 Hamilton-Jacobi 可达性分析。
- 采用 actor-critic 算法训练：actor 估计最安全策略，critic 估计该策略在不同状态下的安全性。

### 实验设置

- 对比三类安全过滤器：基于视觉、基于 LiDAR、以及多模态（LiDAR-Vision）融合版本。
- 使用物理演示采集的轨迹对过滤器进行微调。
- 在 Unitree G1 人形机器人上部署该框架。

### 关键结果

- 三类安全过滤器均提升了导航安全性。
- LiDAR-Vision 安全过滤器取得最高的导航成功率、最低的碰撞率以及最大的最小障碍距离，说明融合互补的传感模态对安全导航有益。

### 结论

结果显示了基于学习的安全过滤与多模态感知在提升人形机器人运动安全性方面的潜力。

## Overview

Safe locomotion remains a challenge for humanoid robots navigating environments with obstacles. Although learning-based locomotion controllers enable effective velocity tracking, they do not necessarily ensure navigation safety. This project develops a learning-based safety filtering framework to reduce collisions while maintaining the velocity-tracking capabilities of a nominal locomotion controller. The proposed safety filter maps visual observations and LiDAR point clouds and nominal velocity commands to safe ones. The filter is based on Hamilton-Jacobi reachability and is trained using actor-critic algorithms. The actor estimates the safest policy and the critic estimates the safety of that policy at different states. We evaluate vision-based, LiDAR-based, and multimodal safety filters, and the results demonstrate that they improve navigation safety. The LiDAR-Vision safety filters achieve the highest navigation success rate, the lowest collision rate, and the largest minimum obstacle distance, highlighting the benefits of combining complementary sensing modalities for safe navigation. We further deploy the framework on a Unitree G1 humanoid after fine-tuning the filters using trajectories collected from physical demonstrations. These findings show the potential of learning-based safety filtering and multimodal sensing for safer humanoid locomotion.

## 参考
- https://arxiv.org/abs/2611.36684
