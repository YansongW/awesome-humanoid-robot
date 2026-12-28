---
$id: ent_paper_ding_beyond_incremental_trajectory_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'Beyond Incremental Trajectory: Diffusion Policy for Visual Navigation Centered on Absolute Trajectory Representations'
  zh: 'Beyond Incremental Trajectory: Diffusion Policy for Visual Navigation Centered on Absolute Trajectory Representations'
  ko: 'Beyond Incremental Trajectory: Diffusion Policy for Visual Navigation Centered on Absolute Trajectory Representations'
summary:
  en: Visual navigation seeks continuous closed-loop generation of safe, coherent, executable trajectories from onboard visual
    observations. Diffusion-based navigation policies commonly generate sequences of motion increments, causing inference
    errors to accumulate and impair executability and geometric quality of generated trajectories. We propose ArcDP, an absolute-representation-centered
    diffusion ...
  zh: ArcDP 是一种以绝对轨迹表示为中心的视觉导航扩散策略，由 Yuan Ding、Bingxu Zhu 等人提出，旨在解决增量式轨迹表示带来的推理误差累积问题。该方法在训练与生成过程中保留轨迹点的全局几何关联，并引入 Ordered
    Trajectory Bridge（OTB）提供粗粒度几何先验。在 Scene-N1 的 PointGoal 任务上，ArcDP 取得 77.7% 的成功率（SR）与 74.5% 的 SPL，并在 Unitree Go2 与 G1 平台上完成室内外实机验证。
  ko: Visual navigation seeks continuous closed-loop generation of safe, coherent, executable trajectories from onboard visual
    observations. Diffusion-based navigation policies commonly generate sequences of motion increments, causing inference
    errors to accumulate and impair executability and geometric quality of generated trajectories. We propose ArcDP, an absolute-representation-centered
    diffusion ...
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
- visual_navigation
- diffusion_policy
- trajectory_generation
- absolute_trajectory_representation
- humanoid_robot
- quadruped_robot
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-28'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-28). Bibliographic metadata from arXiv API (2612.36216);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.36216 Beyond Incremental Trajectory: Diffusion Policy for Visual Navigation Centered on Absolute Trajectory
    Representations'
  url: https://arxiv.org/abs/2612.36216
  date: '2026-12-22'
  accessed_at: '2026-12-28'
---

## 概述

视觉导航需要根据机载视觉观测持续闭环地生成安全、连贯且可执行的轨迹。现有基于扩散的导航策略通常生成运动增量序列，导致推理误差逐步累积，损害轨迹的可执行性与几何质量。为此，作者提出 ArcDP，一种以绝对轨迹表示为中心的扩散策略，在训练和生成阶段保持轨迹点的全局几何相关性，从而消除增量表示引入的误差累积，使训练、推理与执行围绕同一轨迹对象展开。方法上，作者依据导航条件构建 Ordered Trajectory Bridge（OTB），将粗粒度几何先验引入候选初始化与训练，并通过几何重采样与归一化组织多源训练样本，使模型在统一问题空间内学习几何特征并生成多样化候选轨迹；随后由执行适配模块进行局部几何精修，输出符合机器人尺寸与运动约束的可行轨迹。实验方面，ArcDP 在 Scene-N1 的 PointGoal 任务中于所对比的先进方法里取得最高的整体成功率与 SPL，在 NoGoal 探索任务中的探索面积与回合时长也保持领先，并在 Unitree Go2 与 G1 上完成了室内外实机部署验证。

## 核心内容

### 问题背景
视觉导航的目标是从机载视觉观测出发，连续、闭环地生成安全、连贯且可执行的轨迹。当前主流的扩散式导航策略多以运动增量序列作为生成对象，这会使推理误差在序列中不断累积，进而削弱生成轨迹的可执行性与几何质量。

### 方法
- **绝对轨迹表示**：ArcDP 以绝对轨迹表示为中心，在训练与生成过程中保留轨迹点之间的全局几何相关性，消除增量表示带来的误差累积，使训练、推理与执行围绕同一轨迹对象进行。
- **Ordered Trajectory Bridge（OTB）**：依据导航条件构建，将粗粒度几何先验引入候选初始化与训练过程，用于引导轨迹生成。
- **多源训练样本组织**：通过几何重采样与归一化整理多源训练样本，使模型能够在统一的问题空间内学习几何特征，并生成多样化的候选轨迹。
- **执行适配模块**：对候选轨迹进行局部几何精修，输出面向机器人尺寸与运动约束的可行轨迹。

### 实验设置与关键结果
- 在 Scene-N1 的 PointGoal 任务中，ArcDP 在所对比的先进方法里取得最高的整体成功率（SR: 77.7%）与按路径长度加权的成功率（SPL: 74.5%）。
- 在 NoGoal 探索任务中，其探索面积与回合时长同样保持在领先水平。
- 在 Unitree Go2 与 G1 平台上开展的室内与室外实机实验，进一步验证了完整系统在四足与仿人机器人平台上的部署可行性。

### 结论
ArcDP 通过以绝对轨迹表示为中心的扩散策略，避免了增量式表示导致的误差累积，并结合 OTB 几何先验、多源样本组织与执行适配模块，在仿真基准与真实机器人平台上均展现出良好的导航性能与部署可行性。

## Overview

Visual navigation seeks continuous closed-loop generation of safe, coherent, executable trajectories from onboard visual observations. Diffusion-based navigation policies commonly generate sequences of motion increments, causing inference errors to accumulate and impair executability and geometric quality of generated trajectories. We propose ArcDP, an absolute-representation-centered diffusion policy for visual navigation. While preserving the global geometric correlations of trajectory points during training and generation, it eliminates the error accumulation introduced by incremental representation, enabling training, inference, and execution to operate around the same trajectory object. To guide trajectory generation, we construct a novel Ordered Trajectory Bridge (OTB) according to navigation conditions, introducing coarse-grained geometric priors into candidate initialization and training. Multi-source training samples are organized by geometric resampling and normalization, enabling the model to learn the geometric characteristics within a unified problem space, and generate diverse candidate trajectories. An execution adaptation module is then designed to perform local geometric refinement, providing a feasible track intended for robot dimensions and motion constraints. On the PointGoal task in Scene-N1, ArcDP ranks highest in overall success rate (SR: 77.7%) and success weighted by path length (SPL: 74.5%) among the state-of-the-art methods compared. In the NoGoal exploration task, its exploration area and episode duration also remain at a leading level. Indoor and outdoor real-world experiments conducted on the Unitree Go2 and G1 further verify the deployment feasibility of the complete system on quadruped and humanoid robot platforms.

## 参考
- https://arxiv.org/abs/2612.36216
