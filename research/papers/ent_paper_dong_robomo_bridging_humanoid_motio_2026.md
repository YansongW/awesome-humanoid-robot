---
$id: ent_paper_dong_robomo_bridging_humanoid_motio_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'RoboMo: Bridging Humanoid Motion Generation and Whole-Body Dynamics via a Motion-Tracker-Guided Differentiable World
    Model'
  zh: 'RoboMo: Bridging Humanoid Motion Generation and Whole-Body Dynamics via a Motion-Tracker-Guided Differentiable World
    Model'
  ko: 'RoboMo: Bridging Humanoid Motion Generation and Whole-Body Dynamics via a Motion-Tracker-Guided Differentiable World
    Model'
summary:
  en: Humanoid robots have made significant progress in motion control and whole-body motion tracking. However, existing systems
    predominantly rely on preplanned trajectories or teleoperation. Enabling autonomous and stable whole-body motion control
    from high-level task instructions remains a key challenge. This paper presents RoboMo, a condition-driven framework for
    whole-body motion generation and ...
  zh: RoboMo 是一个条件驱动的全身运动生成与控制框架，由 Chenhui Dong、Zhipeng Wang 等作者提出。它通过模态特定表示提取文本语义与音乐分层时序特征，引导潜空间条件扩散模型生成运动序列，并借助运动跟踪策略引导的可微机器人世界模型将跟踪误差反传，使生成运动分布趋向动力学可行区域。实验表明该方法可生成多样、长时程的全身运动，并提升生成运动的物理可执行性。
  ko: Humanoid robots have made significant progress in motion control and whole-body motion tracking. However, existing systems
    predominantly rely on preplanned trajectories or teleoperation. Enabling autonomous and stable whole-body motion control
    from high-level task instructions remains a key challenge. This paper presents RoboMo, a condition-driven framework for
    whole-body motion generation and ...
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
- humanoid_motion_generation
- whole_body_control
- diffusion_model
- differentiable_world_model
- motion_tracking
- long_horizon_generation
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-07'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-07). Bibliographic metadata from arXiv API (2612.06159);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.06159 RoboMo: Bridging Humanoid Motion Generation and Whole-Body Dynamics via a Motion-Tracker-Guided
    Differentiable World Model'
  url: https://arxiv.org/abs/2612.06159
  date: '2026-12-03'
  accessed_at: '2026-12-07'
---

## 概述

现有的人形机器人运动控制与全身运动跟踪系统多依赖预规划轨迹或遥操作，难以从高层任务指令实现自主稳定的全身运动控制。RoboMo 以条件驱动方式应对这一挑战：分别用模态特定表示从文本中提取语义信息、从音乐中提取分层时序特征，并以此引导潜空间条件扩散模型对高斯噪声去噪，生成潜运动序列。为支持长时程生成，框架引入运动掩码机制，将条件运动生成与运动预测统一起来，并在此基础上通过语义分解把长文本指令拆为局部语义片段、逐段生成运动，再用上下文条件运动预测衔接相邻片段。由于运动学上的合理性并不能保证物理执行的稳定，作者构建了由运动跟踪策略引导的可微机器人世界模型，对生成运动进行动力学 rollout，并将跟踪误差经可微模型反传，引导生成运动分布趋向动力学可行区域。文本驱动运动生成与音乐驱动舞蹈生成的实验验证了方法的多样性与长时程能力，仿真与真实世界结果进一步显示物理反馈优化改善了生成运动的可执行性。

## 核心内容

### 问题背景
人形机器人在运动控制与全身运动跟踪方面已取得显著进展，但现有系统主要依赖预规划轨迹或遥操作。如何从高层任务指令出发，实现自主且稳定的全身运动控制，仍是一个关键挑战。

### 方法
RoboMo 是一个条件驱动的全身运动生成与控制框架，核心设计包括：

- **模态特定表示**：从文本中提取语义信息，从音乐中提取分层时序特征，分别作为条件信号。
- **潜空间条件扩散模型**：以上述表示引导，对高斯噪声去噪，生成潜运动序列。
- **运动掩码机制**：统一条件运动生成与运动预测，以支持长时程生成。
- **语义分解与衔接**：将长文本指令拆分为局部语义片段并生成对应运动段；相邻片段之间由上下文条件运动预测生成平滑过渡。
- **可微机器人世界模型**：仅靠运动学合理性不足以保证稳定物理执行，因此构建由运动跟踪策略引导的可微世界模型，对生成运动执行动力学 rollout；将得到的跟踪误差通过可微模型反传，引导生成运动分布趋向动力学可行区域。

### 实验设置
实验涵盖两类任务：文本驱动的运动生成与音乐驱动的舞蹈生成；并辅以仿真与真实世界实验评估物理可执行性。

### 关键结果
- 在文本驱动运动生成与音乐驱动舞蹈生成任务上，RoboMo 能够生成多样、长时程的全身运动。
- 仿真与真实世界结果表明，所提出的运动跟踪策略引导的物理反馈优化提升了生成运动的物理可执行性。

### 结论
RoboMo 将条件扩散式运动生成与基于可微世界模型的物理反馈优化相结合，为人形机器人从高层指令到稳定全身运动执行提供了一条可行路径。项目网站：https://Robo-Mo.github.io。

## Overview

Humanoid robots have made significant progress in motion control and whole-body motion tracking. However, existing systems predominantly rely on preplanned trajectories or teleoperation. Enabling autonomous and stable whole-body motion control from high-level task instructions remains a key challenge. This paper presents RoboMo, a condition-driven framework for whole-body motion generation and control. RoboMo employs modality-specific representations to extract semantic information from text and hierarchical temporal features from music. These representations guide a latent-space conditional diffusion model to denoise Gaussian noise and generate latent motion sequences. To support long-horizon generation, a motion masking mechanism unifies conditional motion generation and motion prediction. Building on this mechanism, semantic decomposition breaks long textual instructions into local semantic segments and generates corresponding motion segments, while context-conditioned motion prediction generates smooth transitions between consecutive segments. However, kinematic plausibility alone does not guarantee stable physical execution. To address this issue, we construct a differentiable robot world model guided by a motion tracking policy to perform dynamical rollouts of generated motions. The resulting tracking errors are backpropagated through the differentiable model to guide the generated motion distribution toward dynamically feasible regions. Extensive experiments on text-driven motion generation and music-driven dance generation demonstrate that RoboMo generates diverse, long-horizon whole-body motions. Simulation and real-world results further show that the proposed motion-tracking-policy-guided physical feedback optimization improves the physical executability of generated motions. Project website:https://Robo-Mo.github.io.

## 参考
- https://arxiv.org/abs/2612.06159
