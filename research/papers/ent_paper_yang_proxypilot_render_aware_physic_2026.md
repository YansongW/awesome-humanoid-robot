---
$id: ent_paper_yang_proxypilot_render_aware_physic_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'ProxyPilot: Render-Aware Physical Adversarial Patches for Robot Policies'
  zh: 'ProxyPilot: Render-Aware Physical Adversarial Patches for Robot Policies'
  ko: 'ProxyPilot: Render-Aware Physical Adversarial Patches for Robot Policies'
summary:
  en: Visual adversarial patches optimized through digital image overlays can lose effectiveness during physical robot execution,
    as they overlook perspective projection, spatial-frequency attenuation from image resampling, and dynamic occlusions in
    uncalibrated environments. We present ProxyPilot, a render-aware physical patch approach against vision-language-action
    (VLA) models and world action ...
  zh: ProxyPilot 是一种面向视觉-语言-动作（VLA）模型与世界动作模型（WAMs）的渲染感知物理对抗补丁方法，由 Chence Yang、Yuhao Lei 等人提出。其核心是通过场景条件化的可微观测模型优化共享纹理，在策略预处理之前显式建模投影、重采样、光度变化与可见性，从而弥补数字叠加补丁在物理执行中失效的问题。方法还引入
    Balanced Patch Optimization 以联合攻击异构策略，并在 Unitree G1 人形机器人上通过打印补丁实验验证了真实世界任务干扰效果。
  ko: Visual adversarial patches optimized through digital image overlays can lose effectiveness during physical robot execution,
    as they overlook perspective projection, spatial-frequency attenuation from image resampling, and dynamic occlusions in
    uncalibrated environments. We present ProxyPilot, a render-aware physical patch approach against vision-language-action
    (VLA) models and world action ...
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
- adversarial_patch
- vision_language_action
- world_action_model
- physical_robot_execution
- humanoid_robot
- render_aware_optimization
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-14'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-14). Bibliographic metadata from arXiv API (2612.12375);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.12375 ProxyPilot: Render-Aware Physical Adversarial Patches for Robot Policies'
  url: https://arxiv.org/abs/2612.12375
  date: '2026-12-08'
  accessed_at: '2026-12-14'
---

## 概述

视觉对抗补丁若仅通过数字图像叠加优化，在物理机器人执行中往往失效，原因是忽略了透视投影、图像重采样带来的空间频率衰减以及未标定环境中的动态遮挡。ProxyPilot 针对这一问题，提出以场景条件化的可微观测模型为核心，在策略预处理之前对投影、重采样、光度变化和可见性进行建模，并据此优化一块共享纹理。一个智能体协调专用工具从多视角观测构建该代理模型，同时利用已知长度的参考物确定物理打印尺寸；优化过程中通过对变换取期望来暴露补丁的外观变化。为同时攻击异构策略，作者提出 Balanced Patch Optimization，用历史单源参考归一化攻击进度并优先处理当前落后的来源。匹配的仿真实验表明渲染感知训练可恢复原生渲染下损失的攻击有效性，闭环评估在 $π_{0.5}$ 与 FastWAM 上展示了单源与联合攻击效果，打印补丁在 Unitree G1 人形机器人上的试验则为真实世界物理任务干扰提供了证据。

## 核心内容

### 问题背景
通过数字图像叠加优化的视觉对抗补丁，在物理机器人执行阶段可能失去有效性。摘要指出其原因是这类方法忽略了三个因素：透视投影、图像重采样引起的空间频率衰减，以及未标定环境中的动态遮挡。ProxyPilot 的目标是攻击视觉-语言-动作（VLA）模型与世界动作模型（WAMs）。

### 方法
- **渲染感知的共享纹理优化**：核心设计是通过场景条件化的可微观测模型优化一块共享纹理，在策略预处理之前考虑投影、重采样、光度变化与可见性。
- **代理模型构建**：由一个智能体协调专用工具，从多视角观测构建该代理模型；物理打印尺寸由已知长度的参考物确定。
- **外观变化鲁棒性**：优化时对变换取期望（Expectation over transformations），使补丁暴露于外观变化之下。
- **联合攻击异构策略**：提出 Balanced Patch Optimization，利用历史单源参考对攻击进度进行归一化，并优先处理当前落后的来源。

### 实验设置与关键结果
- 匹配的仿真实验显示，渲染感知训练能够恢复在原生渲染下损失的攻击有效性。
- 在 $π_{0.5}$ 与 FastWAM 上的闭环评估表明，单源攻击与联合攻击在仿真中均有效。
- 在 Unitree G1 人形机器人上进行的打印补丁试验，为真实世界物理任务干扰提供了证据。

### 结论
ProxyPilot 通过将投影、重采样、光度与可见性纳入优化前的可微观测模型，并结合 Balanced Patch Optimization 处理异构策略的联合攻击，在仿真与 Unitree G1 实机打印补丁试验中均展现出攻击有效性。

## Overview

Visual adversarial patches optimized through digital image overlays can lose effectiveness during physical robot execution, as they overlook perspective projection, spatial-frequency attenuation from image resampling, and dynamic occlusions in uncalibrated environments. We present ProxyPilot, a render-aware physical patch approach against vision-language-action (VLA) models and world action models (WAMs). Its central design is to optimize a shared texture through a scene-conditioned differentiable observation model, accounting for projection, resampling, photometric variation, and visibility before policy preprocessing. An agent coordinates specialized tools to construct this proxy from multi-view observations, while a known-length reference determines physical printing dimensions. Expectation over transformations exposes the patch to appearance variations during optimization. To jointly attack heterogeneous policies, we introduce Balanced Patch Optimization, which normalizes attack progress using historical single-source references and prioritizes the currently lagging source. Matched simulation experiments show that render-aware training recovers attack effectiveness lost under native rendering. Closed-loop evaluations on $π_{0.5}$ and FastWAM demonstrate single-source and joint attack effectiveness in simulation, while printed-patch trials on a Unitree G1 humanoid robot provide evidence of real-world physical task disruption.

## 参考
- https://arxiv.org/abs/2612.12375
