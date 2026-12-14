---
$id: ent_paper_chen_oneexo_from_one_demonstration_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'OneExo: From One Demonstration to Generalizable Humanoid Loco-Manipulation with Exocentric Imagination'
  zh: 'OneExo: From One Demonstration to Generalizable Humanoid Loco-Manipulation with Exocentric Imagination'
  ko: 'OneExo: From One Demonstration to Generalizable Humanoid Loco-Manipulation with Exocentric Imagination'
summary:
  en: Achieving generalizable humanoid loco-manipulation across diverse workspaces remains constrained by the scarcity of
    high-quality robot interaction data and limited onboard observations. Existing methods, often relying on costly real-world
    data collection and predominantly egocentric observations, struggle to acquire data efficiently and fail to handle body-aware
    spatial reasoning. This paper ...
  zh: OneExo 是一个面向人形机器人全身移动操作（loco-manipulation）的 real-to-sim-to-real 框架，由 Xuhang Chen、Yinghao Li、Zhizhao Liang、Yuanxiao Liu、Tianyu
    Li、Dan Niu、Yi-Lin Wei、Wei-Shi Zheng 提出。它仅需每个任务一条真实世界的纯操作演示，即可借助共享数字孪生完成可扩展的全身轨迹合成与以身体为锚点的外视角（exocentric）表征学习。在四个任务上，该框架合成了超过
    3,200 条演示；仅用这些合成数据微调的 GR00T-N1.7 可零样本迁移到实体 Unitree G1 人形机器人，相比用有限真实数据训练的策略提升 17.5%。
  ko: Achieving generalizable humanoid loco-manipulation across diverse workspaces remains constrained by the scarcity of
    high-quality robot interaction data and limited onboard observations. Existing methods, often relying on costly real-world
    data collection and predominantly egocentric observations, struggle to acquire data efficiently and fail to handle body-aware
    spatial reasoning. This paper ...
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
- real_to_sim_to_real
- digital_twin
- 3d_gaussian_splatting
- exocentric_representation
- vision_language_action
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-14'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-14). Bibliographic metadata from arXiv API (2612.10940);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.10940 OneExo: From One Demonstration to Generalizable Humanoid Loco-Manipulation with Exocentric Imagination'
  url: https://arxiv.org/abs/2612.10940
  date: '2026-12-07'
  accessed_at: '2026-12-14'
---

## 概述

人形机器人在多样化工作空间中的泛化移动操作受限于高质量交互数据稀缺与机载观测能力有限，现有方法多依赖昂贵的真实数据采集且以自我中心（egocentric）视角为主，难以高效获取数据并处理身体感知的空间推理。OneExo 通过共享数字孪生构建 real-to-sim-to-real 流程，将 3D Gaussian Splatting 与物理仿真结合，提出 Coarse-Fine Loco-Manipulation Synthesis 以高效生成全局移动轨迹并密集增广以物体为中心的交互，同时用闭环全身跟踪与视觉约束保持执行保真度与任务可观测性。为增强自我中心感知的全身空间上下文，作者引入 Body-Anchored Cross-View Alignment（BACA），将渲染的全身姿态作为视觉查询来聚合与身体相关的场景特征，并在数字孪生提供的特权外视角监督下，使模型在部署时仅依赖机载观测与本体感知即可“想象”外视角的机器人—场景表征。实验覆盖四个任务、合成逾 3,200 条演示，仅用该合成数据集微调的 GR00T-N1.7 零样本迁移至实体 Unitree G1，较有限真实数据训练的策略提升 17.5%，且将 BACA 集成进 VLA 策略在仿真与真实评测中均稳定提升平均任务成功率。

## 核心内容

### 问题背景
- 人形机器人要在多样工作空间中实现可泛化的移动操作，面临两大瓶颈：高质量机器人交互数据稀缺，以及机载观测能力有限。
- 现有方法通常依赖成本高昂的真实世界数据采集，且观测以自我中心视角为主，既难以高效获取数据，也难以处理需要身体感知的空间推理。

### 方法
- **整体框架**：OneExo 是 real-to-sim-to-real 框架，通过一个共享数字孪生实现可扩展的人形机器人全身轨迹合成与以身体为锚点的外视角表征学习；每个任务仅需一条真实世界的纯操作演示。
- **数字孪生构建**：将 3D Gaussian Splatting 与物理仿真相结合。
- **Coarse-Fine Loco-Manipulation Synthesis**：高效生成全局移动轨迹，同时密集增广以物体为中心的交互；通过闭环全身跟踪与视觉约束保持执行保真度与任务可观测性。
- **Body-Anchored Cross-View Alignment（BACA）**：为自我中心感知补充全身空间上下文，将渲染的全身姿态嵌入为视觉查询，用于聚合与身体相关的场景特征。
- **监督与部署**：训练时由数字孪生提供特权外视角监督，使模型学会“想象”外视角的机器人—场景表征；部署时仅依赖机载观测与本体感知。

### 实验设置与关键结果
- 在四个任务上，OneExo 合成了超过 3,200 条演示。
- 仅在该合成数据集上微调的 GR00T-N1.7 可零样本迁移到实体 Unitree G1 人形机器人，相比用有限真实世界数据训练的策略提升 17.5%。
- 将 BACA 集成到 VLA 策略中，在仿真与真实世界评测中均持续提升平均任务成功率。

### 结论
OneExo 表明，借助共享数字孪生与单条真实演示，可以规模化合成全身移动操作数据，并通过外视角想象式表征学习弥补机载自我中心观测的不足，从而支持人形机器人策略向实体平台的零样本迁移。

## Overview

Achieving generalizable humanoid loco-manipulation across diverse workspaces remains constrained by the scarcity of high-quality robot interaction data and limited onboard observations. Existing methods, often relying on costly real-world data collection and predominantly egocentric observations, struggle to acquire data efficiently and fail to handle body-aware spatial reasoning. This paper proposes OneExo, a real-to-sim-to-real framework that enables scalable humanoid whole-body trajectory synthesis and body-anchored exocentric representation learning through a shared digital twin, using only a single real-world manipulation-only demonstration per task. By integrating 3D Gaussian Splatting with physics simulation, OneExo allows Coarse-Fine Loco-Manipulation Synthesis to efficiently generate global locomotion trajectories while densely augmenting object-centric interactions, with closed-loop whole-body tracking and visual constraints preserving execution fidelity and task observability. To enhance egocentric perception with whole-body spatial context, we introduce Body-Anchored Cross-View Alignment that embeds rendered whole-body poses as visual queries to aggregate body-relevant scene features. Guided by privileged exocentric supervision from the digital twin, the model learns to imagine exocentric robot-scene representations while relying solely on onboard observations and proprioception at deployment. Across four tasks, OneExo synthesizes over 3,200 demonstrations. Fine-tuned solely on this synthetic dataset, GR00T-N1.7 transfers zero-shot to physical Unitree G1 humanoids, outperforming policies trained on limited real-world data by 17.5%. Moreover, integrating BACA into VLA policies consistently boosts average task success across both simulation and real-world evaluations.

## 参考
- https://arxiv.org/abs/2612.10940
