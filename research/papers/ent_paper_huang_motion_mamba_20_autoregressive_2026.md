---
$id: ent_paper_huang_motion_mamba_20_autoregressive_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'Motion Mamba 2.0: Autoregressive Diffusion Mamba for Long-Horizon Humanoid Control'
  zh: 'Motion Mamba 2.0: Autoregressive Diffusion Mamba for Long-Horizon Humanoid Control'
  ko: 'Motion Mamba 2.0: Autoregressive Diffusion Mamba for Long-Horizon Humanoid Control'
summary:
  en: Long-horizon, real-time controllable motion generation is essential for interactive animation and humanoid robotics,
    where an agent must respond to changing instructions and spatial goals while moving. Existing autoregressive diffusion
    methods generate motion incrementally, but bounded attention caches limit access to distant history, while repeated denoising
    introduces substantial inference ...
  zh: Motion Mamba 2.0 是一种基于 Mamba 的根-身体扩散架构，由 Yue Huang、Tianshan Zhang、Zeyu Zhang 等作者提出，用于长时程、实时可控的人形机器人动作生成。其核心是融合局部注意力、可恢复循环状态与持久内容记忆（PCM），并配套
    CUDA Graph 重放、融合内核等执行优化方案。在 retargeted HiPHI 上实现最长 39.52 s 的精确终端控制，RTX 4090 上中位完整窗口延迟从 1685.35 ms 降至 276.14 ms，中位配对加速
    6.138$\times$。
  ko: Long-horizon, real-time controllable motion generation is essential for interactive animation and humanoid robotics,
    where an agent must respond to changing instructions and spatial goals while moving. Existing autoregressive diffusion
    methods generate motion incrementally, but bounded attention caches limit access to distant history, while repeated denoising
    introduces substantial inference ...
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
- humanoid_control
- motion_generation
- mamba
- diffusion_model
- long_horizon
- real_time_inference
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-11-30'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-11-30). Bibliographic metadata from arXiv API (2611.29897);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2611.29897 Motion Mamba 2.0: Autoregressive Diffusion Mamba for Long-Horizon Humanoid Control'
  url: https://arxiv.org/abs/2611.29897
  date: '2026-11-23'
  accessed_at: '2026-11-30'
- id: src_002
  type: website
  title: Project page
  url: https://github.com/AIGeeksGroup/MotionMamba2.0
  accessed_at: '2026-11-30'
- id: src_003
  type: website
  title: Project page
  url: https://aigeeksgroup.github.io/MotionMamba2.0
  accessed_at: '2026-11-30'
---

## 概述

长时程、实时可控的动作生成对交互式动画与人形机器人至关重要，智能体需在运动中响应不断变化的指令与空间目标。现有自回归扩散方法逐段生成动作，但受限的注意力缓存难以访问久远历史，反复去噪也带来显著推理开销。为此，作者提出 Motion Mamba 2.0，一种基于 Mamba 的根-身体扩散架构，整合局部注意力、可恢复循环状态与持久内容记忆（PCM）；PCM 将 Mamba 循环状态中压缩的动作历史连同状态变化与文本条件特征转化为动态更新的内容槽，供局部注意力访问。为提升推理效率，作者设计了与该架构匹配的执行方案，结合 CUDA Graph 重放、融合内核与执行流简化，同时保留规范的历史更新。实验在 retargeted HiPHI 上验证了最长 39.52 s 的精确终端控制，并在 BONES Seed 与 retargeted HumanML3D 的短时程对比中保持较强的空间控制与文本-动作匹配能力；在 Unitree G1 上的真实世界评测展示了顺序文本引导的动作组合、富有表现力的动作以及键盘鼠标交互式行走。

## 核心内容

### 问题背景
长时程、实时可控的动作生成是交互式动画与人形机器人的关键需求：智能体在移动过程中必须持续响应变化的指令与空间目标。现有自回归扩散方法虽能增量生成动作，但存在两方面瓶颈：其一，有界注意力缓存限制了对久远历史的访问；其二，反复去噪带来可观的推理开销。

### 方法
作者提出 Motion Mamba 2.0，一种基于 Mamba 的根-身体扩散架构，主要包含三个组件：
- **局部注意力**：负责局部范围内的动作建模。
- **可恢复循环状态**：利用 Mamba 循环状态保存并恢复历史信息。
- **持久内容记忆（PCM）**：将 Mamba 循环状态中压缩的动作历史，连同状态变化与文本条件特征，转换为动态更新的内容槽，供局部注意力访问。

为支持高效推理，作者进一步设计了与该架构匹配的执行方案，结合 CUDA Graph 重放、融合内核与执行流简化，同时保留规范的历史更新流程。

### 实验设置与关键结果
- **长时程控制**：在 retargeted HiPHI 上评测，实现对最长 39.52 s  rollout 的精确终端控制。
- **短时程对比**：在 BONES Seed 与 retargeted HumanML3D 上，模型保持较强的空间控制与文本-动作匹配能力。
- **推理效率**：在 RTX 4090 上，优化后的执行将中位完整窗口延迟从 1685.35 ms 降至 276.14 ms，中位配对加速达 6.138$\times$，且在测试 rollout 中输出与已提交状态完全一致。
- **真实世界评测**：在 Unitree G1 上开展广泛评测，展示了顺序文本引导的动作组合、富有表现力的动作，以及通过键盘与鼠标控制的交互式行走。

### 结论
Motion Mamba 2.0 通过 Mamba 循环状态与持久内容记忆的结合，缓解了自回归扩散方法在长时程历史访问上的限制，并通过配套执行优化显著降低推理延迟，在仿真基准与 Unitree G1 实机上均验证了长时程可控动作生成与实时交互能力。

## Overview

Long-horizon, real-time controllable motion generation is essential for interactive animation and humanoid robotics, where an agent must respond to changing instructions and spatial goals while moving. Existing autoregressive diffusion methods generate motion incrementally, but bounded attention caches limit access to distant history, while repeated denoising introduces substantial inference overhead. We present Motion Mamba 2.0, a Mamba-based root-body diffusion architecture that integrates local attention, resumable recurrent states, and persistent content memory (PCM) for long-horizon controllable motion generation. PCM transforms compressed motion history from Mamba recurrent states, together with state changes and text-conditioned features, into dynamically updated content slots accessible to local attention. To enable efficient inference, we further develop an execution scheme tailored to this architecture, combining CUDA Graph replay, fused kernels, and execution-flow simplification while preserving the canonical history update. Evaluations on retargeted HiPHI demonstrate accurate terminal control over rollouts of up to 39.52 s, while short-horizon comparisons on BONES Seed and retargeted HumanML3D show that the model also retains strong spatial control and text-motion matching. On an RTX 4090, the optimized execution reduces median complete-window latency from 1685.35 to 276.14 ms, achieving a median paired speedup of 6.138$\times$ while preserving identical outputs and committed states in the tested rollouts. Moreover, we conduct extensive real-world evaluation on the Unitree G1, demonstrating sequential text-guided action composition, expressive motion, and interactive locomotion through keyboard and mouse control.

## 参考
- https://arxiv.org/abs/2611.29897
- https://github.com/AIGeeksGroup/MotionMamba2.0
- https://aigeeksgroup.github.io/MotionMamba2.0
