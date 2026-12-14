---
$id: ent_paper_zuo_humanoid_world_a_comprehensive_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'Humanoid World: A Comprehensive Benchmark for Humanoid Loco-Manipulation from Simulation to the Real World'
  zh: 'Humanoid World: A Comprehensive Benchmark for Humanoid Loco-Manipulation from Simulation to the Real World'
  ko: 'Humanoid World: A Comprehensive Benchmark for Humanoid Loco-Manipulation from Simulation to the Real World'
summary:
  en: Humanoid robots need to coordinate locomotion, posture, and dexterous hand actions in human environments, yet collecting
    demonstrations by teleoperation is costly and hard to scale across embodiments. Simulation is a scalable alternative,
    but existing humanoid benchmarks assemble scenes from modeled assets rather than real deployment spaces, lack visual and
    geometric fidelity, focus on rigid and ...
  zh: Humanoid World 是一个面向全身移动操作与灵巧操作的综合 sim-to-real 基准，由 Kuangji Zuo、Jiaqi Bai 等人提出。该基准用 LiDAR 与 3D Gaussian Splatting 重建了
    50 个真实家居、酒店、餐厅与办公场景，并由编码智能体构建 1K 个经物理验证的资产，覆盖刚体、铰接、可变形、颗粒与液体交互。基准提供 100 个任务（40 个基础交互、20 个灵巧操作、40 个长时程组合任务），支持场景内、跨场景与
    sim-to-real 评估。
  ko: Humanoid robots need to coordinate locomotion, posture, and dexterous hand actions in human environments, yet collecting
    demonstrations by teleoperation is costly and hard to scale across embodiments. Simulation is a scalable alternative,
    but existing humanoid benchmarks assemble scenes from modeled assets rather than real deployment spaces, lack visual and
    geometric fidelity, focus on rigid and ...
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
- humanoid_robotics
- loco_manipulation
- sim_to_real
- dexterous_manipulation
- benchmark
- gaussian_splatting
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-14'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-14). Bibliographic metadata from arXiv API (2612.11498);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.11498 Humanoid World: A Comprehensive Benchmark for Humanoid Loco-Manipulation from Simulation to the
    Real World'
  url: https://arxiv.org/abs/2612.11498
  date: '2026-12-07'
  accessed_at: '2026-12-14'
- id: src_002
  type: website
  title: Project page
  url: https://humanoidworld.github.io/
  accessed_at: '2026-12-14'
---

## 概述

人形机器人需要在人类环境中协调移动、姿态与灵巧手动作，但遥操作采集示范成本高且难以跨本体扩展；现有仿真基准多由建模资产拼装场景，缺乏视觉与几何保真度，且很少支持跨本体或跨场景评估。为此，作者提出 Humanoid World，从真实部署空间重建 50 个场景，并由编码智能体生成 1K 个经物理验证的资产与示范，覆盖多种交互类型。基准包含 100 个任务，面向多款人形机器人，并支持场景内、跨场景与 sim-to-real 三类评估。实验显示，代表性模仿学习策略、vision-language-action 模型与世界动作模型在长时程执行和灵巧操作上表现吃力，在未见场景中成功率有限。在真实 Unitree G1 上，仿真训练的策略可零样本迁移至基础交互任务，而长时程组合任务需要少量真实示范微调才能部署。

## 核心内容

### 问题背景
人形机器人要在人类环境中完成作业，必须同时协调移动、姿态与灵巧手动作。通过遥操作采集示范代价高昂，且难以在不同本体之间扩展。仿真被视为可扩展的替代方案，但现有的人形机器人基准存在以下不足：
- 场景由建模资产拼装而成，而非来自真实部署空间；
- 视觉与几何保真度不足；
- 主要关注刚体与铰接物体；
- 很少支持跨本体或跨场景评估。

### 方法
作者提出 Humanoid World，一个面向全身移动操作与灵巧操作的综合 sim-to-real 基准，主要构建方式包括：
- **场景重建**：使用 LiDAR 与 3D Gaussian Splatting 从真实家居、酒店、餐厅与办公环境重建 50 个场景。
- **资产生成**：由编码智能体构建 1K 个经物理验证的资产，覆盖刚体、铰接、可变形、颗粒与液体五类交互。
- **示范生成**：编码智能体在这些场景中生成示范，对每个阶段进行物理验证，并在任务与本体之间复用已验证的技能。

### 任务与评估设置
基准共提供 100 个任务，面向多款人形机器人：
- 40 个基础交互任务；
- 20 个灵巧操作任务；
- 40 个长时程组合任务。

评估支持三种设定：场景内评估、跨场景评估与 sim-to-real 评估。

### 关键结果
- 在 Humanoid World 上，代表性的模仿学习策略、vision-language-action 模型与世界动作模型在长时程执行与灵巧操作方面均表现吃力，在未见场景中的成功率有限。
- 在真实 Unitree G1 上，仿真中训练的策略可零样本迁移到基础交互任务；而长时程组合任务需要基于真实示范进行少量样本微调后才能部署。

### 结论
Humanoid World 通过真实场景重建、物理验证资产与示范生成，为人形机器人全身移动操作与灵巧操作提供了从仿真到真实世界的综合评估平台，并揭示了当前策略在长时程任务、灵巧操作与未见场景泛化方面的明显短板。

## Overview

Humanoid robots need to coordinate locomotion, posture, and dexterous hand actions in human environments, yet collecting demonstrations by teleoperation is costly and hard to scale across embodiments. Simulation is a scalable alternative, but existing humanoid benchmarks assemble scenes from modeled assets rather than real deployment spaces, lack visual and geometric fidelity, focus on rigid and articulated objects, and rarely support cross-embodiment or cross-scene evaluation. To address these challenges, we propose Humanoid World, a comprehensive sim-to-real benchmark for whole-body loco-manipulation and dexterous manipulation. Specifically, we reconstruct 50 scenes from real-world homes, hotels, restaurants, and offices with LiDAR and 3D Gaussian Splatting, and a coding agent builds 1K physically validated assets spanning rigid, articulated, deformable, granular, and liquid interactions. A coding agent also generates demonstrations in these scenes, physically verifying each stage and reusing validated skills across tasks and embodiments. The benchmark provides 100 tasks for multiple humanoids, including 40 foundational interaction, 20 dexterous manipulation, and 40 long-horizon compositional tasks, and supports within-scene, cross-scene, and sim-to-real evaluation. On Humanoid World, representative imitation-learning policies, vision-language-action models, and world action models struggle with long-horizon execution and dexterous manipulation and achieve limited success in unseen scenes. On the real Unitree G1, policies trained in simulation transfer zero-shot to foundational interaction tasks, whereas long-horizon compositional tasks require few-shot fine-tuning on real demonstrations for deployment.

## 参考
- https://arxiv.org/abs/2612.11498
- https://humanoidworld.github.io/
