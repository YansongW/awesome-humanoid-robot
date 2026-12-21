---
$id: ent_paper_bleser_taetz_towards_continually_adaptable_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: Towards Continually Adaptable and Physically Grounded Motion Agents for Extended Reality
  zh: Towards Continually Adaptable and Physically Grounded Motion Agents for Extended Reality
  ko: Towards Continually Adaptable and Physically Grounded Motion Agents for Extended Reality
summary:
  en: Embodied agents in extended reality (XR) should be able to understand and generate movement, respond to complex requests,
    and acquire new skills from demonstrations. We propose (1) a modular target architecture connecting multimodal capture,
    an XR application with a reasoning-enabled motion-language AI core, and embodied output, and (2) a demonstration-based
    personalization workflow for extending ...
  zh: 本文由 Gabriele Bleser-Taetz 等人提出面向扩展现实（XR）的具身运动智能体模块化目标架构，将多模态采集、具备推理能力的运动-语言 AI 核心与具身输出相连接，并给出基于示教的个性化工作流以扩展新运动技能。该 AI
    核心基于 Motion-Agent，结合推理模型与运动-语言模型实现运动到文本及文本到运动的转换；初步离线实现通过 SMPL-X 模型连接运动学采集与文本输入、HumanML3D 预训练的 Motion-Agent 及 Unity 应用。在六项普拉提动作上的个性化实验暴露出专家训练前的瓶颈：Motion-Agent
    的离散运动表示无法保留动作特有的运动学细节。
  ko: Embodied agents in extended reality (XR) should be able to understand and generate movement, respond to complex requests,
    and acquire new skills from demonstrations. We propose (1) a modular target architecture connecting multimodal capture,
    an XR application with a reasoning-enabled motion-language AI core, and embodied output, and (2) a demonstration-based
    personalization workflow for extending ...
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
- motion_language_model
- extended_reality
- embodied_agent
- motion_retargeting
- humanoid_robot
- continual_learning
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-21'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-21). Bibliographic metadata from arXiv API (2612.24210);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: arXiv:2612.24210 Towards Continually Adaptable and Physically Grounded Motion Agents for Extended Reality
  url: https://arxiv.org/abs/2612.24210
  date: '2026-12-15'
  accessed_at: '2026-12-21'
---

## 概述

论文针对 XR 中具身智能体应能理解与生成运动、响应复杂请求并从示教中习得新技能的需求，提出两部分内容：一是连接多模态采集、带推理能力的运动-语言 AI 核心的 XR 应用与具身输出的模块化目标架构；二是基于示教的个性化工作流，用于为 AI 核心扩展新运动技能。AI 核心以 Motion-Agent 为基础，将推理模型与运动-语言模型结合，支持运动到文本和文本到运动。初步离线实现把运动学采集与文本输入经由 SMPL-X 模型接入 HumanML3D 预训练的 Motion-Agent 和 Unity 应用，可支持训练数据中已涵盖的一般运动类别。作者将个性化工作流应用于六项录制的普拉提动作（作为数据集发布），发现专家训练前存在瓶颈：Motion-Agent 的离散运动表示未能保留动作特有的运动学细节。此外，作者在仿真人形上对录制示教进行了探索性的重定向与基于物理的执行测试，作为迈向物理具身的第一步，该方向同样与人形机器人相关；既有基准结果单独支持持续学习组件，而端到端技能习得仍未解决。

## 核心内容

### 问题背景
扩展现实（XR）中的具身智能体需要具备理解与生成运动、响应复杂请求以及从示教中获取新技能的能力。作者据此提出模块化目标架构与基于示教的个性化工作流，并指出端到端技能习得仍是开放问题。

### 目标架构与 AI 核心
- 架构由三部分连接而成：多模态采集、带推理能力的运动-语言 AI 核心的 XR 应用、具身输出。
- AI 核心基于 Motion-Agent，将推理模型与运动-语言模型结合，实现运动到文本（motion-to-text）与文本到运动（text-to-motion）。
- 个性化工作流基于示教，用于为 AI 核心扩展新的运动技能。

### 初步离线实现
- 将运动学采集与文本输入连接至 HumanML3D 预训练的 Motion-Agent，并通过 SMPL-X 模型接入 Unity 应用。
- 该实现支持训练数据中所表示的一般运动类别。

### 个性化实验与瓶颈
- 将个性化工作流应用于六项录制的普拉提（Pilates）动作，相关数据作为数据集发布。
- 在专家训练之前暴露出瓶颈：Motion-Agent 的离散运动表示无法保留动作特有的运动学细节。

### 物理具身探索
- 在仿真人形上对录制示教进行了探索性的重定向与基于物理的执行测试，作为迈向物理具身的第一步，该工作同样与人形机器人相关。

### 结论与开放问题
- 既有基准结果单独支持持续学习组件。
- 端到端技能习得仍未完成，这些发现促使进一步研究连续运动表示并补全从示教到部署的学习闭环。

## Overview

Embodied agents in extended reality (XR) should be able to understand and generate movement, respond to complex requests, and acquire new skills from demonstrations. We propose (1) a modular target architecture connecting multimodal capture, an XR application with a reasoning-enabled motion-language AI core, and embodied output, and (2) a demonstration-based personalization workflow for extending the AI core with new motion skills. Building on Motion-Agent, the AI core combines a reasoning model with a motion-language model for motion-to-text and text-to-motion. An initial offline implementation connects kinematic capture and text input to a HumanML3D-pretrained Motion-Agent and a Unity application through the SMPL-X model, supporting general motion classes represented in the training data. Applying the personalization workflow to six recorded Pilates exercises (released as a dataset) exposed a bottleneck before expert training: Motion-Agent's discrete motion representation failed to preserve exercise-specific kinematic details. Exploratory retargeting and physics-based execution tests with recorded demonstrations on a simulated humanoid provide a first step toward physical embodiment, also relevant for humanoid robots. Previous benchmark results support the continual-learning component separately, while end-to-end skill acquisition remains open. These findings motivate investigating continuous motion representations and completing the demonstration-to-deployment learning loop.

## 参考
- https://arxiv.org/abs/2612.24210
